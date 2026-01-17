# LQ/RLM Lucene Layer Spec v1 — Delivery Plan (Epics + BDD)
Version: v1 (Jan 2026)  
Goal: Ship **Index + Query + Handles + CLI** (API-first) with deterministic behavior and strong replay.

---

## 0. Definition of Done (v1)
A build is “done” when:
1) A directory of markdown files can be indexed into Lucene locally.
2) A JSON QueryExpr can be validated, normalized (NNF via De Morgan), canonicalized, compiled, and executed.
3) A query can be stored as an immutable handle in SQLite with **commitId included in hash**.
4) CLI supports:
   - interactive REPL (human)
   - one-shot commands (tool calls)
   - strict JSON mode outputs for tool calls
5) Automated tests cover:
   - normalization idempotence
   - canonical stability
   - compilation correctness
   - end-to-end create handle → count/topk → explain

---

## 1. Sequencing and dependencies
Recommended order (minimize rework):
1) `lq-ast` (types + codec)
2) `lq-validate` (limits + field registry)
3) `lq-normalize` (NNF + canonical)
4) `lq-compile` (Lucene query mapping)
5) `lq-index` (markdown ingestion + index commit)
6) `lq-exec` (Count + TopK)
7) `lq-handle` (SQLite handles + strong replay)
8) `lq-cli` (REPL + JSON tool mode)
9) E2E test fixtures + packaging

---

## 2. Epics → User Stories → Tasks → Acceptance Criteria (BDD)

### Epic A — AST + JSON Codec (lq-ast)
**User Story A1:** As a client, I can submit a JSON QueryExpr and get a typed AST or a structured error.
- Tasks
  - Define sealed AST for QueryExpr and AggExpr.
  - Implement Jackson polymorphic decoding by `"op"` tags.
  - Reject unknown fields and unknown `"op"` values.
  - Add round-trip tests (JSON → AST → JSON).
- Acceptance Criteria
  - Parsing a valid QueryExpr JSON returns the correct AST type and values.
  - Invalid `"op"` returns `VALIDATION_ERROR` with precise path and message.
  - Unknown fields are rejected (no silent acceptance).
- BDD Scenarios
  - **Given** a JSON with `"op":"term_eq"` and valid fields  
    **When** I decode it  
    **Then** I get a `TermEq(field,term)` AST node.
  - **Given** a JSON with `"op":"term_eq"` and an extra field `"hack":"x"`  
    **When** I decode it  
    **Then** I receive an error listing the unknown field.

**User Story A2:** As a client, I can submit an AggExpr JSON (Count/TopK) and decode it deterministically.
- Tasks
  - Implement AggExpr decoding and validation of required fields (`k`, `sort`).
  - Add tests for default sort (`score_desc`).
- Acceptance Criteria
  - `Count` and `TopK` decode successfully.
  - Missing required fields produce structured errors.
- BDD
  - **Given** a `topk` request without `k`  
    **When** decoded  
    **Then** error indicates missing `k`.

---

### Epic B — Validation (lq-validate)
**User Story B1:** As the system, I reject unsafe queries (depth/clauses/text) before compilation.
- Tasks
  - Define `Limits` with defaults and config overrides.
  - Implement depth counting and clause counting.
  - Cap `Phrase.text` length and `slop`.
  - Cap `TopK.k`.
- Acceptance Criteria
  - Queries exceeding limits fail with error codes and actionable messages.
  - Validation does not mutate the AST.
- BDD
  - **Given** a query tree deeper than `maxDepth`  
    **When** validated  
    **Then** validation fails with `MAX_DEPTH_EXCEEDED`.
  - **Given** `TopK.k` greater than `maxTopK`  
    **When** validated  
    **Then** validation fails with `MAX_TOPK_EXCEEDED`.

**User Story B2:** As the system, I enforce a FieldRegistry allowlist to prevent arbitrary field access.
- Tasks
  - Implement FieldRegistry (static config file or code).
  - Validate field existence and allowed operators per field.
- Acceptance Criteria
  - Unknown fields fail validation.
  - Disallowed operator on a field fails validation.
- BDD
  - **Given** a `TermEq` query against field `"__private"` not in registry  
    **When** validated  
    **Then** error `UNKNOWN_FIELD`.

---

### Epic C — Normalization + Canonicalization (lq-normalize)
**User Story C1:** As the system, I normalize queries to a deterministic canonical form.
- Tasks
  - Desugar `Diff(a,b)` → `And(a, Not(b))`.
  - Flatten `And`/`Or`.
  - Remove identities/annihilators.
  - Deduplicate children.
  - Sort children by canonical key.
  - Ensure idempotence `N(N(q))=N(q)`.
- Acceptance Criteria
  - Equivalent queries produce identical canonical strings.
  - Normalization is deterministic across runs.
- BDD
  - **Given** `And([q, All])`  
    **When** normalized  
    **Then** result is `q`.
  - **Given** `Or([q, q])`  
    **When** normalized  
    **Then** result is `q` (single child).

**User Story C2:** As the system, I push negation down using De Morgan so `Not` only applies to leaves/constants (NNF).
- Tasks
  - Implement De Morgan rules:
    - `Not(And(qs)) -> Or(Not(qi))`
    - `Not(Or(qs)) -> And(Not(qi))`
  - Implement constant negation:
    - `Not(All)=None`, `Not(None)=All`
  - Implement double negation elimination.
- Acceptance Criteria
  - After normalization, `Not` never wraps `And` or `Or`.
  - Canonical strings reflect NNF consistently.
- BDD
  - **Given** `Not(And([A,B]))`  
    **When** normalized  
    **Then** result is `Or([Not(A), Not(B)])` (and sorted).
  - **Given** `Not(Not(X))`  
    **When** normalized  
    **Then** result is `X`.

**User Story C3:** As the system, I produce a canonical string suitable for hashing and caching.
- Tasks
  - Implement canonical printer with escaping.
  - Unit test ordering, escaping, and stability.
- Acceptance Criteria
  - Same normalized AST yields same string exactly.
- BDD
  - **Given** two queries differing only in And child order  
    **When** canonicalized  
    **Then** canonical strings are identical.

---

### Epic D — Lucene Compilation (lq-compile)
**User Story D1:** As the system, I compile normalized QueryExpr into Lucene Query without using QueryParser.
- Tasks
  - Implement compiler mapping for each v1 node.
  - Implement phrase compilation using fixed analyzer.
  - Implement Not compilation as `MatchAll MUST`, `q MUST_NOT`.
- Acceptance Criteria
  - Compilation produces correct Lucene Query types per operator.
  - No usage of Lucene query parser.
- BDD
  - **Given** `TermEq("status","open")`  
    **When** compiled  
    **Then** query is a `TermQuery` on field `status` term `open`.
  - **Given** `Not(TermEq(...))` in NNF  
    **When** compiled  
    **Then** query is a `BooleanQuery` with `MatchAllDocsQuery` MUST and leaf MUST_NOT.

**User Story D2:** As the system, RangeMillis compiles using long points.
- Tasks
  - Implement `LongPoint.newRangeQuery` mapping.
  - Validate field mapping compatibility (defensive assertions).
- Acceptance Criteria
  - Open-ended bounds handled by `Long.MIN_VALUE/Long.MAX_VALUE` substitution.
- BDD
  - **Given** `RangeMillis("mtime", lo=1000, hi=null)`  
    **When** compiled  
    **Then** Lucene range upper bound equals `Long.MAX_VALUE`.

---

### Epic E — Execution (lq-exec)
**User Story E1:** As the system, I can execute Count reliably and efficiently.
- Tasks
  - Implement `IndexSearcher.count(query)` path.
  - Integration test on sample corpus.
- Acceptance Criteria
  - Count matches expected hits.
- BDD
  - **Given** an index with 3 docs matching query  
    **When** I execute `Count`  
    **Then** result equals 3.

**User Story E2:** As the system, I can execute TopK with score sort or field sort.
- Tasks
  - Implement `search(query,k)` and `search(query,k,Sort)`.
  - Fetch stable `doc_id` from stored field.
  - Enforce stored-field allowlist.
- Acceptance Criteria
  - Returned docs include stable `doc_id` and requested stored fields only.
- BDD
  - **Given** `TopK(k=5, sort=field_desc("mtime"))`  
    **When** executed  
    **Then** results are ordered descending by `mtime`.
  - **Given** requested stored field not allowlisted  
    **When** executed  
    **Then** the request fails with `DISALLOWED_FIELD`.

---

### Epic F — Markdown Indexing (lq-index)
**User Story F1:** As a user, I can index a directory of markdown files into Lucene.
- Tasks
  - Implement markdown ingestion (title + body extraction).
  - Implement stable `doc_id` strategy.
  - Implement incremental indexing (skip unchanged).
  - Commit and expose commitId.
- Acceptance Criteria
  - Index contains one doc per markdown file.
  - Re-indexing unchanged corpus does not rewrite docs unnecessarily.
- BDD
  - **Given** a directory with 10 markdown files  
    **When** I run `index.add` and `index.commit`  
    **Then** `index.status` shows 10 docs indexed.
  - **Given** I run indexing twice with no changes  
    **When** I commit the second time  
    **Then** the number of updated docs is 0.

---

### Epic G — Handle Store (lq-handle, SQLite)
**User Story G1:** As the system, I create immutable handles with strong replay (hash includes commitId).
- Tasks
  - Implement SQLite schema migrations (v1).
  - Implement `HandleRepository.put/get/list`.
  - Implement `HandleService.create` (validate→normalize→canonical→hash→persist).
- Acceptance Criteria
  - Same canonical query at same commit yields same handleId.
  - Same canonical query at different commit yields different handleId.
- BDD
  - **Given** canonical query `Q` and commit `C1`  
    **When** I create a handle  
    **Then** handleId = `hash(Q,C1)`.
  - **Given** the same canonical query `Q` and commit `C2`  
    **When** I create a handle  
    **Then** handleId != previous handleId.

**User Story G2:** As the system, I can execute handle.count and handle.topk reproducibly.
- Tasks
  - Re-open IndexSearcher at stored commitId.
  - Compile and execute against that snapshot.
  - Return deterministic JSON results.
- Acceptance Criteria
  - explain(handleId) returns canonical + commitId + analyzerId.
- BDD
  - **Given** an existing handle  
    **When** I call `handle.explain`  
    **Then** I receive canonical string and commitId exactly as stored.

---

### Epic H — CLI (lq-cli)
**User Story H1:** As a user, I can use an interactive REPL to index and query.
- Tasks
  - Implement REPL loop (JLine), history, help.
  - Implement commands mapping to services.
  - Implement pretty output (tables).
- Acceptance Criteria
  - REPL supports `index.*` and `handle.*` commands.
- BDD
  - **Given** I start the REPL  
    **When** I type `help`  
    **Then** I see all supported commands and JSON examples.

**User Story H2:** As an LLM tool, I can run one-shot CLI commands with strict JSON I/O.
- Tasks
  - Implement `--json` mode that writes only JSON to stdout.
  - Route logs to stderr.
  - Define stable error schema (code/message/details).
- Acceptance Criteria
  - All commands return machine-parseable JSON (no extra prints).
- BDD
  - **Given** `--json` mode  
    **When** I run `handle.count <id>`  
    **Then** stdout is a single valid JSON object and stderr may contain logs.
  - **Given** an invalid query  
    **When** I run `handle.create`  
    **Then** stdout contains `ok:false` and a structured error with details.

---

## 3. Cross-cutting non-functional requirements (NFRs)
- Determinism: normalization + canonicalization are stable across runs.
- Safety: validator blocks expensive/pathological queries (depth/clauses/k/text).
- Auditability: handles are immutable, store canonical + commitId + analyzerId.
- API-first: all business logic lives in library modules; CLI is thin.

---

## 4. Test strategy
- Unit tests:
  - normalization laws + NNF invariants
  - canonical stability (golden strings)
  - compiler mapping (Query class assertions)
- Integration tests:
  - index small markdown corpus
  - handle.create → count/topk/explain
- Golden fixtures:
  - sample markdown corpus checked into `lq-test-fixtures`
  - expected canonical strings and counts

---

## 5. Packaging and build
- Gradle multi-module build (Kotlin DSL).
- Publish runnable CLI distribution (fat-jar or application plugin).
- Pin Lucene dependency to the latest stable (currently 10.3.2). citeturn0search0
- Use Gradle wrapper (currently 9.3.0). citeturn0search9
- Use JDK 25 LTS. citeturn1search1
