# LQ/RLM Lucene Layer Spec v1 — Architecture
Version: v1 (Jan 2026)  
Style: API-first library + CLI wrapper (single-process, one index per directory)

This document defines the concrete module/component architecture down to class-level design for implementing the LQ/RLM layer on top of Lucene.

---

## 0. Target stack (latest as of Jan 2026)

- **Apache Lucene**: 10.3.2 (latest listed on Lucene site).  
- **Gradle**: 9.3.0 (current release Jan 2026).  
- **Java**: JDK 25 (latest LTS GA Sep 16, 2025).  
- **REPL**: JLine 3.x (stable), or JLine 4.x if you want Java 11+ only; v1 uses JDK 25 so both are fine.

References: Lucene downloads page; Gradle releases; OpenJDK JDK 25 GA. citeturn0search0turn0search9turn1search1

---

## 1. High-level architecture

### 1.1 Core idea
- LQ is a **typed AST** representing safe, structured queries.
- The system implements a **compiler pipeline**:
  1) JSON → AST  
  2) Validate  
  3) Normalize + Canonicalize  
  4) Compile → Lucene Query  
  5) Execute agg  
  6) Persist/lookup via Handle Store (SQLite)

### 1.2 Modules (Gradle multi-project)
```
lq/
  settings.gradle.kts
  build.gradle.kts
  lq-ast/
  lq-validate/
  lq-normalize/
  lq-compile/
  lq-exec/
  lq-index/
  lq-handle/
  lq-cli/
  lq-test-fixtures/
```

Dependency direction (no cycles):
```
lq-ast
  ↑
lq-validate   lq-normalize
     ↑            ↑
      \          /
       lq-compile
            ↑
          lq-exec
            ↑
        lq-handle
            ↑
          lq-cli
  (lq-index feeds lucene index used by exec/handle)
```

---

## 2. Runtime flows

### 2.1 Indexing flow (Markdown → Lucene)
1) CLI calls `IndexService.add(paths)`
2) Markdown files parsed into `DocInput`
3) `IndexWriter` writes fields, commits
4) Commit metadata recorded (commitId) and stored in SQLite for audit

### 2.2 Query/Handle flow (JSON → handleId)
1) CLI `handle.create` reads JSON query
2) `AstCodec.decode()` → `QueryExpr`
3) `QueryValidator.validate(expr)`
4) `QueryNormalizer.normalize(expr)` → `normalized`
5) `Canonicalizer.canonical(normalized)` → `canonical`
6) `IndexCtxFactory.openAtLatestCommit()` → `IndexCtx(commitId, analyzerId, searcher)`
7) `HandleId = Hasher.hash(canonical, commitId, analyzerId)`
8) Store in SQLite (immutable)
9) Optionally run `Count` and `TopK` preview

### 2.3 Execution flow (handleId → result)
1) CLI command provides handleId
2) `HandleRepository.get(handleId)` provides canonical/commitId/analyzerId
3) Re-open `IndexSearcher` at commitId
4) Reconstruct normalized AST if stored (or reparse canonical if you ever add that)
5) Compile to Lucene Query and execute

---

## 3. Key components and class design

Packages are suggestions (keep strict boundaries).

### 3.1 lq-ast (data model + JSON codec)
**Purpose:** Typed AST and safe JSON deserialization/serialization.

- `sealed interface QueryExpr`
  - `All`, `None`, `TermEq`, `Phrase`, `RangeMillis`, `Exists`, `And`, `Or`, `Not`, `Diff`
- `sealed interface AggExpr<T>`
  - `Count`, `TopK`
- `sealed interface SortSpec`
  - `ScoreDesc`, `FieldAsc`, `FieldDesc`
- `AstCodec` (Jackson ObjectMapper + polymorphic config)
  - `QueryExpr decodeQuery(String json)`
  - `AggExpr<?> decodeAgg(String json)`

Notes:
- Accept `Diff` on input; normalize it away.

### 3.2 lq-validate (safety gate)
**Purpose:** Reject invalid/unsafe queries deterministically.

- `FieldRegistry`
  - `FieldDef get(String name)`
  - `boolean allowOp(String field, Op op)`
- `Limits`
  - `maxDepth`, `maxBooleanClauses`, `maxPhraseSlop`, `maxTextLength`, `maxTopK`
- `QueryValidator`
  - `ValidationResult validate(QueryExpr q, FieldRegistry fr, Limits lim)`

### 3.3 lq-normalize (normal form + canonical string)
**Purpose:** Deterministic normalization + canonical string for hashing/equality.

- `QueryNormalizer`
  - `QueryExpr normalize(QueryExpr q)`
  - implements De Morgan to force NNF
- `Canonicalizer`
  - `String canonical(QueryExpr normalized)`

### 3.4 lq-compile (AST → Lucene Query)
**Purpose:** Pure compiler from normalized AST to Lucene Query.

- `QueryCompiler`
  - `Query compile(QueryExpr normalized, IndexCtx ctx)`
  - `PhraseCompiler` helper:
    - `List<String> analyzeTokens(Analyzer a, String field, String text)`

### 3.5 lq-exec (Agg execution)
**Purpose:** Execute `Count` and `TopK` against `IndexSearcher`.

- `AggExecutor`
  - `long count(QueryExpr normalized, IndexCtx ctx)`
  - `List<DocRef> topK(QueryExpr normalized, IndexCtx ctx, TopKSpec spec)`
- `DocRef`
  - `String docId`
  - `Float score`
  - `Map<String,Object> stored`

### 3.6 lq-index (Markdown ingestion + index lifecycle)
**Purpose:** One index per directory; deterministic incremental indexing.

- `MarkdownIngestor`
  - parse `.md` into fields:
    - `doc_id` (stable), `path`, `title`, `body`, `mtime_millis`
- `DocIdStrategy`
  - v1: `SHA-256(path + "\n" + fileSize + "\n" + mtime)` or content hash if you prefer stronger identity
- `IndexService`
  - `init(indexDir)`
  - `add(paths)`
  - `commit()`
  - `status()`
- `IndexCtxFactory`
  - `IndexCtx openLatest(indexDir)`
  - `IndexCtx openAtCommit(indexDir, commitId)`

Field mapping (suggested):
- `doc_id`: `StringField` (indexed) + `StoredField`
- `path`: `StringField` + `StoredField`
- `title`: `TextField` + `StoredField`
- `body`: `TextField`
- `mtime_millis`: `LongPoint` + `StoredField` (and optionally `NumericDocValuesField` if later needed)

Analyzer:
- fixed, server-chosen (e.g., StandardAnalyzer) for text fields; keyword fields not analyzed.

### 3.7 lq-handle (SQLite persistence + API)
**Purpose:** Immutable handles, strong replay.

- `HandleId` (value type)
- `HandleRecord`
  - `handleId`, `canonical`, `commitId`, `analyzerId`, `createdAt`, `normalizedJson?`, `provenance?`
- `HandleRepository` (SQLite)
  - `put(HandleRecord)`
  - `get(HandleId)`
  - `list(filters)`
- `HandleService`
  - `HandleId create(QueryExpr q, IndexCtx ctx, PreviewSpec preview?)`
  - `long count(HandleId id)`
  - `List<DocRef> topK(HandleId id, TopKSpec spec)`
  - `Explain explain(HandleId id)`

SQLite schema (minimal):
```sql
create table if not exists handles (
  handle_id      text primary key,
  canonical      text not null,
  commit_id      text not null,
  analyzer_id    text not null,
  normalized_json text,
  created_at     integer not null,
  provenance     text
);

create index if not exists idx_handles_created_at on handles(created_at);
```

### 3.8 lq-cli (REPL + one-shot; JSON tool mode)
**Purpose:** Human REPL and LLM tool calls via deterministic JSON IO.

- `CliMain`
  - parses args: `--json`, `--index-dir`, `--db`, etc.
- `CommandRouter`
  - maps commands to services (API-first)
- REPL:
  - `ReplLoop` uses JLine for line editing/history.
- JSON tool mode:
  - **stdout**: only JSON responses
  - **stderr**: logs

Commands (separate endpoints, not a single eval):
- `index.init`, `index.add`, `index.commit`, `index.status`
- `handle.create`, `handle.count`, `handle.topk`, `handle.explain`, `handle.list`
- (optional) `search.count`, `search.topk` without creating a handle

Tool protocol example:
Request:
```json
{ "v": 1, "cmd": "handle.create", "query": { ...QueryExpr... }, "preview": { "count": true, "topk": 5 } }
```
Response:
```json
{ "ok": true, "handleId": "...", "commitId": "...", "canonical": "...", "preview": { "count": 123, "topk": [ ... ] } }
```

---

## 4. Single-process operational model

- v1 assumes:
  - one CLI process at a time
  - one index directory at a time
  - SQLite in the same directory (or specified path)
- Index and handle store are local resources; no daemon required.

---

## 5. Future integration note (not in v1)
You will call this CLI from a local model (llama.cpp) as a tool. v1 only needs the **stable JSON protocol** and deterministic behavior; the LLM runner glue comes later.
