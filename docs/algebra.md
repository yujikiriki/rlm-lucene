# LQ/RLM Lucene Layer Spec v1 — Formal Definition
Version: v1 (Jan 2026)  
Status: Implementation spec (API-first, Lucene-backed, RLM-handle enabled)

This document formally defines **LQ Algebra** (“Lucene Query Algebra”) and the **RLM handle layer** required to run recursive workflows (Lattice/RLM-style) on top of **Apache Lucene (Java)**.

---

## 0. Scope and constraints

### In scope (v1)
- Structured **QueryExpr** algebra (no Lucene query strings).
- Structured **AggExpr**: `Count`, `TopK` only.
- Deterministic **normalization** + **canonical string**.
- Deterministic compilation to Lucene `Query`.
- **Handle store** with **strong replay** semantics (hash includes index commit ID).
- Local **single-process** execution.

### Explicit out of scope (v1)
- `Prefix` queries (postponed).
- Keyword/string `Range` queries (postponed).
- `Or(minShouldMatch > 1)` (postponed; v1 fixes msm=1).
- Facets / Terms / Histogram / Stats (postponed).

---

## 1. Sorts (Types)

### 1.1 Base sorts
- `IndexCtx` — an index/searcher context (see §7).
- `DocSet` — denotation of a `QueryExpr`: set of matched docs at a fixed commit.
- `Field` — field name (string).
- `Term` — keyword token (string).
- `Text` — raw input text (string), analyzed server-side by a fixed analyzer.
- `EpochMillis` — `long` (milliseconds since Unix epoch).
- `K` — positive integer (`int`).

### 1.2 Expression sorts
- `QueryExpr` — denotes a `DocSet`.
- `AggExpr[T]` — denotes an aggregation result of type `T` over a `QueryExpr`.

---

## 2. Abstract Syntax (Signature)

### 2.1 QueryExpr constructors

**Constants**
- `All : QueryExpr`
- `None : QueryExpr`

**Atomic predicates (leaf queries)**
- `TermEq(field: Field, term: Term) : QueryExpr`
- `Phrase(field: Field, text: Text, slop: int = 0) : QueryExpr`
- `RangeMillis(field: Field, lo: EpochMillis?, hi: EpochMillis?, inclLo: bool = true, inclHi: bool = true) : QueryExpr`
- `Exists(field: Field) : QueryExpr`

**Boolean / set operators**
- `And(qs: List[QueryExpr]) : QueryExpr`
- `Or(qs: List[QueryExpr]) : QueryExpr`  
  - v1 semantics: `minShouldMatch ≡ 1` always (no msm parameter in v1 surface).
- `Not(q: QueryExpr) : QueryExpr`

**Derived**
- `Diff(a: QueryExpr, b: QueryExpr) : QueryExpr`  
  - Defined as: `Diff(a,b) ≡ And([a, Not(b)])`

### 2.2 Aggregations (AggExpr)
- `Count(q: QueryExpr) : AggExpr[long]`
- `TopK(q: QueryExpr, k: K, sort: SortSpec = ScoreDesc, fields?: List[Field]) : AggExpr[List[DocRef]]`

Where:
- `SortSpec ::= ScoreDesc | FieldAsc(field) | FieldDesc(field)`
- `DocRef ::= { docId: string, score?: float, stored?: map<string, string|number|bool> }`  
  - `docId` MUST be a stable external ID field (not Lucene internal docID).

---

## 3. Denotational Semantics

Fix a **single index commit** with universe `U` (the set of documents visible at that commit).  
Let `⟦q⟧ ⊆ U` denote the set of docs matched by `q`.

- `⟦All⟧ = U`
- `⟦None⟧ = ∅`
- `⟦And(qs)⟧ = ⋂_{qi ∈ qs} ⟦qi⟧`
- `⟦Or(qs)⟧ = ⋃_{qi ∈ qs} ⟦qi⟧`  (v1 uses msm=1)
- `⟦Not(q)⟧ = U \ ⟦q⟧`
- `⟦Diff(a,b)⟧ = ⟦a⟧ \ ⟦b⟧`

Leaf semantics are induced by Lucene’s indexing/analyzer behavior and field encoding:
- `TermEq`: exact match on keyword field term.
- `Phrase`: analyzed phrase match on text field (using server-chosen analyzer).
- `RangeMillis`: numeric/time range query (epoch millis stored/indexed as `long` point).
- `Exists`: field existence query.

Aggregation semantics:
- `⟦Count(q)⟧ = |⟦q⟧|`
- `⟦TopK(q,k,sort)⟧` returns top `k` docs in `⟦q⟧` ordered by `sort`.

---

## 4. Normalization and Equational Laws

### 4.1 Normal form goals
v1 normalization **must** produce a canonical representative in:
- **A-normal Boolean form**: `And`/`Or` flattened, sorted, deduplicated.
- **Negation Normal Form (NNF)**: `Not` is pushed down using De Morgan so that it applies only to:
  - `All`, `None`, or leaf predicates (`TermEq`, `Phrase`, `RangeMillis`, `Exists`).

### 4.2 Core rewrite laws

**Identity / annihilators**
- `And([]) = All`
- `Or([]) = None`
- `And([q, All]) = q`
- `Or([q, None]) = q`
- `And([q, None]) = None`
- `Or([q, All]) = All`

**Idempotence**
- `And([... q ... q ...]) = And([... q ...])`
- `Or([... q ... q ...]) = Or([... q ...])`

**Associativity & flattening**
- `And([a, And([b,c])]) = And([a,b,c])`
- `Or([a, Or([b,c])]) = Or([a,b,c])`

**Commutativity**
- `And(qs)` order-insensitive → sort children by canonical key.
- `Or(qs)` order-insensitive → sort children by canonical key.

**Negation**
- `Not(Not(q)) = q`
- **De Morgan**
  - `Not(And(qs)) = Or(map(Not, qs))`
  - `Not(Or(qs)) = And(map(Not, qs))`
- Constants under negation:
  - `Not(All) = None`
  - `Not(None) = All`

**Diff**
- `Diff(a,b) = And([a, Not(b)])`

### 4.3 Deterministic normalization procedure `N(q)`

Recommended algorithm (deterministic):
1. **Desugar**
   - Replace `Diff(a,b)` with `And([a, Not(b)])`.
2. **Recursive normalize children**.
3. **Push negations (NNF)**
   - Apply `Not(Not(x)) → x`.
   - Apply De Morgan until `Not` only targets `All/None` or leaves.
   - Apply `Not(All/None)` rules.
4. **Flatten**
   - Flatten nested `And`, nested `Or`.
5. **Apply identity/annihilators**
   - E.g., `And(..., None, ...) → None`.
   - E.g., remove `All` from `And`, remove `None` from `Or`.
6. **Deduplicate**
   - Remove duplicate children in `And` and `Or` (by canonical key).
7. **Sort children**
   - Sort children by canonical string `C(child)` (lexicographic, UTF-8).
8. **Re-apply step 5**
   - After dedupe/sort, handle `And([])`/`Or([])` edge cases.

Normalization must be **idempotent**: `N(N(q)) = N(q)`.

---

## 5. Canonical string form (for hashing and caching)

### 5.1 Canonical string function `C(q)`
Compute:
1. `q' = N(q)`
2. Emit a fully-parenthesized prefix string.

Atoms (with JSON-style escaping inside quotes):
- `ALL`
- `NONE`
- `TE("field","term")`
- `PH("field","text",slop)`
- `RGMS("field",lo,hi,il,ih)`
- `EX("field")`

Operators:
- `NOT(x)`
- `AND[n](c1|c2|...|cn)`
- `OR[n](c1|c2|...|cn)`

Scalar literals for `RangeMillis`:
- `null` or `l:<epochMillis>`

Booleans:
- `il` / `ih` are `1` or `0`.

### 5.2 Example
```
AND[2](EX("summary")|TE("status","open"))
```
Negation-normalized example:
```
AND[2](NOT(TE("tag","draft"))|PH("body","recursive model",0))
```

---

## 6. JSON encoding (tool-call safe)

### 6.1 Envelope
Query:
```json
{ "v": 1, "type": "query", "expr": { ... } }
```

Agg:
```json
{ "v": 1, "type": "agg", "agg": { ... } }
```

### 6.2 QueryExpr nodes
```json
{ "op": "all" }
{ "op": "none" }

{ "op": "term_eq", "field": "status", "term": "open" }
{ "op": "phrase", "field": "body", "text": "serverless delegation", "slop": 0 }

{
  "op": "range_millis",
  "field": "mtime",
  "lo": 1700000000000,
  "hi": null,
  "incl_lo": true,
  "incl_hi": true
}

{ "op": "exists", "field": "summary" }

{ "op": "and", "qs": [ ... ] }
{ "op": "or",  "qs": [ ... ] }
{ "op": "not", "q": { ... } }

{ "op": "diff", "a": { ... }, "b": { ... } }  // accepted; desugared
```

### 6.3 Agg nodes
```json
{ "op": "count", "q": { ...QueryExpr... } }

{
  "op": "topk",
  "q": { ...QueryExpr... },
  "k": 20,
  "sort": { "op": "score_desc" },
  "fields": ["doc_id","title","path"]
}
```

SortSpec:
```json
{ "op": "score_desc" }
{ "op": "field_asc",  "field": "mtime" }
{ "op": "field_desc", "field": "mtime" }
```

---

## 7. Compilation contract (Lucene mapping)

Define:
- `compile(q: QueryExpr, ctx: IndexCtx) -> org.apache.lucene.search.Query`

Constraints (security and determinism):
- No Lucene query parser strings.
- `Phrase.text` must be analyzed using a fixed analyzer chosen by the server (not caller-controlled).
- `RangeMillis` only applies to fields mapped as `long` point fields.

Lucene mapping (v1):
- `All` → `MatchAllDocsQuery`
- `None` → `MatchNoDocsQuery`
- `TermEq(field,term)` → `TermQuery(new Term(field, term))`
- `Phrase(field,text,slop)` → analyze `text` → `PhraseQuery.Builder`
- `RangeMillis(field,lo,hi,...)` → `LongPoint.newRangeQuery(...)`
- `Exists(field)` → `FieldExistsQuery(field)` (Lucene 9+)
- `And(qs)` → `BooleanQuery` MUST clauses
- `Or(qs)` → `BooleanQuery` SHOULD clauses (msm fixed to 1)
- `Not(q)` → `BooleanQuery(MUST MatchAllDocsQuery, MUST_NOT compile(q))`

Compilation is defined over **normalized** queries, but must still work for any valid AST.

---

## 8. Execution contract (AggExpr)

Define:
- `eval(Count(q), ctx) -> long`
- `eval(TopK(q,k,sort,fields), ctx) -> List[DocRef]`

Execution (v1):
- `Count` uses `IndexSearcher.count(compiledQuery)`.
- `TopK` uses `IndexSearcher.search(compiledQuery, k)` or `search(query, k, Sort)`.
- Returned `DocRef.docId` is read from a stored field `doc_id` (stable external ID).

---

## 9. RLM handle layer (state + replay)

### 9.1 Handle identity (strong replay)
A handle is an immutable reference to a normalized query at a specific index commit and analyzer.

Compute:
- `canonical = C(q)`
- `commitId = ctx.commitId`
- `analyzerId = ctx.analyzerId`
- `handleId = SHA-256("lq:v1" + "\n" + analyzerId + "\n" + commitId + "\n" + canonical)`

### 9.2 Handle store record
Persist at minimum:
- `handleId`
- `canonical`
- `normalized_json` (optional)
- `commitId`
- `analyzerId`
- `createdAt`
- `provenance` (optional)
- `lastCount` (optional)
- `previewTopK` (optional)

### 9.3 Handle operations
- `createHandle(queryExpr) -> handleId (+ optional preview)`
- `count(handleId) -> long`
- `topk(handleId,k,sort,fields) -> DocRef[]`
- `explain(handleId) -> {canonical, normalized_json, commitId, analyzerId}`
- `listHandles(...)`

Immutability rule (v1):
- A handle never changes; derivations produce new handles.

---

## 10. Safety invariants (required)
- **Field allowlist** enforced by `FieldRegistry`.
- **Max depth** and **max clause** limits enforced by validator (and aligned with Lucene BooleanQuery max clause count).
- `Phrase.text` length and slop capped.
- `TopK.k` capped (e.g., `k ≤ 200`).
- CLI tool mode emits **only JSON to stdout** (logs to stderr), to keep LLM tool calls stable.
