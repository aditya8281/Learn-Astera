# Data Flow: From Source Code to Queryable Database

## The Pipeline

When you run `astera index`, data flows through 7 stages. Each stage transforms data and passes it to the next, with concrete data types flowing between them.

```mermaid
flowchart LR
    FS["📂 Filesystem<br/><i>raw files on disk</i>"] -->|"Vec<PathBuf>"| DISC["🔍 Discovery<br/><i>filesystem walk</i>"]
    DISC -->|"Vec&lt;File&gt;"| PARSE["🌳 Parser<br/><i>tree-sitter CST</i>"]
    PARSE -->|"Vec&lt;SyntaxTree&gt;"| EXTRACT["📋 Extraction<br/><i>symbol walker</i>"]
    EXTRACT -->|"(Vec&lt;Node&gt;, Vec&lt;Edge&gt;)"| RESOLVE["🎯 Resolver<br/><i>reference matching</i>"]
    RESOLVE -->|"(Vec&lt;Edge&gt;, Vec&lt;BrokenRef&gt;)"| METRICS["📊 Metrics<br/><i>complexity scoring</i>"]
    METRICS -->|"Vec&lt;Metric&gt;"| STORE["💾 Storage<br/><i>SQLite + FTS5</i>"]
    STORE -->|"index.db"| QUERY["❓ Query Engine<br/><i>SQL + REST</i>"]

    style FS fill:#9E9E9E,color:#fff
    style DISC fill:#4CAF50,color:#fff
    style PARSE fill:#2196F3,color:#fff
    style EXTRACT fill:#FF9800,color:#fff
    style RESOLVE fill:#9C27B0,color:#fff
    style METRICS fill:#E91E63,color:#fff
    style STORE fill:#795548,color:#fff
    style QUERY fill:#607D8B,color:#fff
```

### Data Sizes at Each Stage (1,000 LOC project)

| Stage | Input Size | Output Size | Notes |
|-------|-----------|-------------|-------|
| Filesystem → Discovery | ~30 KB source files | ~5 KB metadata | Path strings + hashes |
| Discovery → Parser | ~5 KB file metadata | ~200 KB syntax trees | CST is 6–8× larger than source |
| Parser → Extraction | ~200 KB CST | ~15 KB nodes | Only significant symbols extracted |
| Extraction → Resolver | ~15 KB nodes + edges | ~20 KB resolved edges | Edges gain target_node_ids |
| Resolver → Metrics | ~20 KB graph | ~10 KB metrics | Floats per node |
| Metrics → Storage | ~30 KB combined | ~80 KB SQLite DB | SQLite overhead + FTS5 index |

**Memory during indexing**: Peak memory is ~3–5× the source code size. For a 100K LOC project (~3MB source), expect ~10–15MB peak memory. The graph is held in-memory during indexing and only written to SQLite at the end.

## Stage 1: Filesystem

**Input**: Directory path (e.g., `/home/user/my-project`)
**Output**: List of file paths

**What happens**:
1. Walk the directory tree recursively using parallel traversal
2. Skip directories in `.gitignore`, `.ignore`, `.asteraignore`
3. Skip non-source files (images, binaries, config files)
4. Classify remaining files by extension → language mapping

```mermaid
flowchart TD
    ROOT["📂 /home/user/project"] -->|"walk"| SRC["📂 src/"]
    ROOT -->|"walk"| NM["📂 node_modules/"]
    ROOT -->|"walk"| TGT["📂 target/"]
    ROOT -->|"walk"| GIT["📂 .git/"]
    ROOT -->|"walk"| CFG["📄 config.json"]
    ROOT -->|"walk"| IMG["🖼️ logo.png"]

    SRC -->|"walk"| RS["📄 main.rs"]
    SRC -->|"walk"| TS["📄 parser.ts"]
    SRC -->|"walk"| PY["📄 utils.py"]
    SRC -->|"walk"| MD["📄 README.md"]

    RS -->|"✅ .rs → Rust"| OK1["File { path, lang: Rust }"]
    TS -->|"✅ .ts → TypeScript"| OK2["File { path, lang: TypeScript }"]
    PY -->|"✅ .py → Python"| OK3["File { path, lang: Python }"]
    MD -->|"❌ not source"| SKIP1["Skipped"]
    NM -->|"❌ gitignored"| SKIP2["Skipped"]
    TGT -->|"❌ gitignored"| SKIP3["Skipped"]
    GIT -->|"❌ gitignored"| SKIP4["Skipped"]
    CFG -->|"❌ not source"| SKIP5["Skipped"]
    IMG -->|"❌ not source"| SKIP6["Skipped"]

    style OK1 fill:#4CAF50,color:#fff
    style OK2 fill:#2196F3,color:#fff
    style OK3 fill:#FFC107,color:#000
    style SKIP1 fill:#9E9E9E,color:#fff
    style SKIP2 fill:#f44336,color:#fff
    style SKIP3 fill:#f44336,color:#fff
    style SKIP4 fill:#f44336,color:#fff
    style SKIP5 fill:#f44336,color:#fff
    style SKIP6 fill:#f44336,color:#fff
```

**Extension → Language mapping**:
```
.rs                  → Rust
.ts, .tsx            → TypeScript
.js, .jsx            → JavaScript
.py                  → Python
.go                  → Go
.c, .h               → C
.cpp, .hpp, .cc      → C++
.java                → Java
```

**Error handling**:
- Permission denied on directory → skip with warning, continue walking
- Symlinks → followed by default (configurable)
- Empty directories → no entries added

## Stage 2: Discovery

**Input**: List of file paths
**Output**: List of `File` structs with metadata

**What happens**:
1. Read each file's content
2. Compute SHA-256 hash (for change detection in future incremental indexing)
3. Count lines
4. Determine language from extension
5. Create `File` struct with all metadata

**Example**:
```rust
File {
    id: 1,
    repo_root: "/home/user/my-project",
    relative_path: "src/main.rs",
    language: "rust",
    hash: "a1b2c3d4e5f6...",     // SHA-256 of file content
    size: 1024,                    // bytes
    line_count: 42,
    indexed_at: "2026-06-28T10:00:00",
    last_modified: "2026-06-27T15:30:00",
}
```

**Error handling**:
- File unreadable → skip with warning, log to stderr
- File deleted between discovery and parsing → handled gracefully in Stage 3
- Binary files (detected by null bytes) → skip

## Stage 3: Parsing

**Input**: File content + language
**Output**: Tree-sitter syntax tree

**What happens**:
1. Select the right tree-sitter grammar for the language
2. Parse the source code into a Concrete Syntax Tree (CST)
3. Handle syntax errors gracefully (error-tolerant parsing)

**Example** — Rust source code parsed into a CST:

```mermaid
graph TD
    SF["source_file"] --> USE["use_statement<br/><i>std::collections::HashMap</i>"]
    SF --> FN["function_item<br/><i>main</i>"]
    SF --> IMPL["impl_item<br/><i>Database</i>"]

    FN --> PARAMS["parameters<br/><i>()</i>"]
    FN --> BODY["block"]
    BODY --> LET1["let_declaration<br/><i>parser</i>"]
    BODY --> LET2["let_declaration<br/><i>ast</i>"]
    BODY --> EXPR["expression_statement<br/><i>process(ast)</i>"]

    LET1 --> CALL1["call_expression<br/><i>Parser::new()</i>"]
    LET2 --> CALL2["method_call<br/><i>parser.parse(code)</i>"]
    EXPR --> CALL3["call_expression<br/><i>process(ast)</i>"]

    IMPL --> METHOD["function_item<br/><i>query</i>"]
    METHOD --> MPARAMS["parameters<br/><i>&amp;self, sql</i>"]
    METHOD --> MBODY["block"]
    MBODY --> RESULT["return_statement"]

    style SF fill:#9C27B0,color:#fff
    style FN fill:#2196F3,color:#fff
    style IMPL fill:#2196F3,color:#fff
    style CALL1 fill:#4CAF50,color:#fff
    style CALL2 fill:#4CAF50,color:#fff
    style CALL3 fill:#4CAF50,color:#fff
```

**Input size → Output size**: A 50-line Rust file (~1.5 KB) produces a CST with ~200 nodes (~12 KB). The CST is roughly 6–8× larger than the source because every token, whitespace, and punctuation mark is a tree node.

**Tree-sitter performance**:
| Language | Parse speed | Notes |
|----------|------------|-------|
| Rust | ~500K LOC/sec | Grammar is complex but well-optimized |
| TypeScript | ~300K LOC/sec | TypeScript grammar is the most complex |
| Python | ~400K LOC/sec | Simple grammar, fast |
| Go | ~600K LOC/sec | Simple grammar, fast |

**Error handling**:
- Syntax errors → tree-sitter inserts `ERROR` nodes, parsing continues
- Empty file → produces a minimal `source_file` node
- Unknown language → skip file with warning (shouldn't happen if discovery worked)

## Stage 4: Extraction

**Input**: Syntax tree
**Output**: List of `Node` structs + list of `Edge` structs

**What happens**:
1. Walk the syntax tree using language-specific extraction queries
2. Identify declarations (functions, classes, variables, imports)
3. Create `Node` for each declaration
4. Identify relationships (calls, imports, contains)
5. Create `Edge` for each relationship

**Example**:
```rust
// Nodes extracted from a single file:
Node { id: 1, kind: Function,  name: "main",     file_id: 1, start_line: 5, end_line: 15 }
Node { id: 2, kind: Import,    name: "std::io",   file_id: 1, start_line: 1, end_line: 1 }
Node { id: 3, kind: Class,     name: "Database",  file_id: 1, start_line: 20, end_line: 50 }
Node { id: 4, kind: Method,    name: "query",     file_id: 1, start_line: 30, end_line: 45 }
Node { id: 5, kind: Variable,  name: "pool_size", file_id: 1, start_line: 22, end_line: 22 }

// Edges extracted:
Edge { source: 1, target: 2,  kind: Contains }    // main contains import
Edge { source: 3, target: 4,  kind: Contains }    // Database contains query
Edge { source: 3, target: 5,  kind: Contains }    // Database contains pool_size
Edge { source: 1, target: 6,  kind: Calls }       // main calls parse
Edge { source: 1, target: 7,  kind: Calls }       // main calls process
Edge { source: 4, target: 8,  kind: Calls }       // query calls execute
```

**How extraction works per language**: Tree-sitter has a query language for pattern matching:
```scheme
;; Rust function extraction query
(function_item
  name: (identifier) @name
  parameters: (parameters) @params
  body: (block) @body) @fn

;; TypeScript class extraction query
(class_declaration
  name: (type_identifier) @name
  body: (class_body) @body) @class
```

**Data volume**: From 1,247 files, expect:
- ~8,432 nodes (average 6.8 nodes per file)
- ~12,891 edges (average 10.3 edges per file)
- Peak memory: ~50 MB for the in-memory graph

## Stage 5: Resolution

**Input**: Nodes + Edges
**Output**: Updated edges with resolved references + broken references list

**What happens**:
1. Build definition map: scan all nodes, create `name → node_id` index
2. For each reference edge (unresolved), find matching definition
3. Create `References` edges from reference → definition
4. Detect broken references (unresolved names)

```mermaid
flowchart TD
    INPUT["Input: Nodes + Unresolved Edges"] --> MAP["Build Definition Map<br/><i>name → node_id</i>"]
    MAP --> WALK["Walk Unresolved Edges"]
    WALK --> MATCH{"Name matches<br/>a definition?"}
    MATCH -->|"Yes"| RESOLVE["Create References edge<br/><i>source → definition_node_id</i>"]
    MATCH -->|"No"| BROKEN["Record BrokenRef<br/><i>UnresolvedCall/Import/etc.</i>"]

    RESOLVE --> OUTPUT["Output: Resolved Edges"]
    BROKEN --> OUTPUT

    style INPUT fill:#9C27B0,color:#fff
    style RESOLVE fill:#4CAF50,color:#fff
    style BROKEN fill:#f44336,color:#fff
    style OUTPUT fill:#607D8B,color:#fff
```

**Example — resolution process**:

```rust
// Before resolution:
// Edge { source: main, target: "println!", kind: Calls }
// Edge { source: main, target: "Parser",   kind: References }
// Edge { source: main, target: "code",     kind: References }

// Definition map:
// { "println!" → builtin_id, "Parser" → struct_id, "code" → param_id }

// After resolution:
// Edge { source: main, target: builtin_id,  kind: Calls }
// Edge { source: main, target: struct_id,   kind: References }
// Edge { source: main, target: param_id,    kind: References }
```

**Resolution challenges by language**:

| Language | Challenge | Example | Astera's Approach |
|----------|-----------|---------|-------------------|
| Rust | Path resolution | `std::io::Result` | Follow `use` statements, heuristic matching |
| TypeScript | Module resolution | `import { Config } from './config'` | Follow import paths relative to file |
| Python | Dynamic imports | `importlib.import_module(name)` | Record as unresolved (dynamic) |
| Go | Package resolution | `fmt.Println` | Map package name → import |
| Java | Package resolution | `java.util.List` | Standard library + import matching |
| C/C++ | Macro expansion | `#define MAX_SIZE 1024` | Skip macros (structural only) |

**Error handling**:
- Name not found → `BrokenRef { kind: UnresolvedCall, name, file, line }`
- Multiple candidates → pick closest by scope (heuristic)
- Ambiguous imports → pick most specific match
- Broken references are stored and surfaced in the UI

**Volume**: From 8,432 nodes + 12,891 edges, expect ~6,234 resolved references and ~47 broken references (0.37% failure rate).

## Stage 6: Metrics (Optional)

**Input**: Nodes + Edges
**Output**: Metric values per node

**What happens**:
1. Compute cyclomatic complexity for functions/methods
2. Compute coupling metrics (fan-in, fan-out)
3. Compute importance scores (PageRank-like)
4. Detect cycles using Tarjan's SCC algorithm
5. Store metrics in database

**Metrics computed**:

| Metric | What It Measures | Range | How to Interpret |
|--------|-----------------|-------|------------------|
| Cyclomatic Complexity | Number of independent paths through code | 1–100+ | <10 simple, 10–20 moderate, >20 complex |
| Fan-in | How many other symbols reference this | 0–1000+ | High = widely used (important) |
| Fan-out | How many other symbols this references | 0–1000+ | High = depends on many (coupled) |
| Importance Score | Combined ranking of centrality | 0.0–1.0 | Higher = more important to the codebase |
| In SCC | Whether part of a cycle | bool | true = part of a circular dependency |

**Example**:
```rust
fn process_data(data: Vec<Record>) -> Result<Report> {  // CC = 1
    let mut report = Report::new();
    for record in data {                                    // CC += 1
        if record.is_valid() {                              // CC += 1
            report.add(record);
        } else if record.needs_fix() {                      // CC += 1
            report.add_fixable(record);
        } else {
            report.add_error(record);
        }
    }
    if report.has_errors() {                                // CC += 1
        return Err(report.errors());
    }
    Ok(report)
}
// Final cyclomatic complexity: 5 (moderate)
// Fan-in: 3 (called from 3 other functions)
// Fan-out: 6 (calls 6 other functions)
```

## Stage 7: Storage

**Input**: Files + Nodes + Edges + Metrics + Broken Refs
**Output**: SQLite database with FTS5 index

**What happens**:
1. Open/create `.astera/index.db`
2. Create tables if they don't exist (schema migration)
3. Clear old data (full re-index — future: incremental updates)
4. Batch insert all data in a single transaction
5. FTS5 index auto-populated via SQL triggers

```mermaid
flowchart TD
    DATA["Data: files, nodes,<br/>edges, metrics, broken_refs"] --> TX["BEGIN TRANSACTION"]
    TX --> T1["INSERT INTO files<br/><i>1,247 rows</i>"]
    TX --> T2["INSERT INTO nodes<br/><i>8,432 rows</i>"]
    TX --> T3["INSERT INTO edges<br/><i>12,891 rows</i>"]
    TX --> T4["INSERT INTO metrics<br/><i>8,432 rows</i>"]
    TX --> T5["INSERT INTO broken_refs<br/><i>47 rows</i>"]
    T1 --> COMMIT["COMMIT"]
    T2 --> COMMIT
    T3 --> COMMIT
    T4 --> COMMIT
    T5 --> COMMIT
    COMMIT --> FTS["FTS5 triggers fire<br/><i>Auto-populate search index</i>"]
    FTS --> DB["index.db<br/><i>~80 KB (1K LOC project)</i>"]

    style DATA fill:#FF9800,color:#fff
    style TX fill:#795548,color:#fff
    style COMMIT fill:#4CAF50,color:#fff
    style FTS fill:#2196F3,color:#fff
    style DB fill:#9C27B0,color:#fff
```

**Example SQL**:
```sql
-- Files table
CREATE TABLE files (
    id INTEGER PRIMARY KEY,
    relative_path TEXT NOT NULL,
    language TEXT NOT NULL,
    hash TEXT NOT NULL,
    size INTEGER,
    line_count INTEGER,
    indexed_at TEXT,
    last_modified TEXT
);

-- Nodes table
CREATE TABLE nodes (
    id INTEGER PRIMARY KEY,
    kind TEXT NOT NULL,
    name TEXT NOT NULL,
    file_id INTEGER REFERENCES files(id),
    start_line INTEGER,
    end_line INTEGER,
    metadata TEXT  -- JSON blob for language-specific data
);

-- Edges table
CREATE TABLE edges (
    id INTEGER PRIMARY KEY,
    source_node_id INTEGER REFERENCES nodes(id),
    target_node_id INTEGER REFERENCES nodes(id),
    kind TEXT NOT NULL,
    metadata TEXT
);

-- Broken references table
CREATE TABLE broken_refs (
    id INTEGER PRIMARY KEY,
    kind TEXT NOT NULL,  -- UnresolvedCall, UnresolvedImport, etc.
    name TEXT NOT NULL,
    file_id INTEGER REFERENCES files(id),
    line INTEGER
);

-- Full-text search index (auto-maintained by triggers)
CREATE VIRTUAL TABLE nodes_fts USING fts5(name, content=nodes, content_rowid=id);
```

**Why SQLite**:
- Zero setup — no server, no config, just a file
- Single file — portable (copy `index.db` to another machine)
- Fast queries — B-tree indexes, FTS5 for full-text search
- Reliable — ACID transactions, crash-safe

## Query Flow (After Indexing)

When you query the database, data flows from user input through the API to SQLite and back:

```mermaid
sequenceDiagram
    participant User
    participant API as REST API
    participant SQL as SQL Builder
    participant DB as SQLite
    participant FMT as JSON Formatter

    User->>API: GET /api/search?q=database
    API->>SQL: Build query
    Note over SQL: SELECT n.id, n.name, n.kind<br/>FROM nodes_fts f<br/>JOIN nodes n ON f.rowid = n.id<br/>WHERE nodes_fts MATCH 'database*'<br/>LIMIT 50
    SQL->>DB: Execute query
    DB->>DB: FTS5 index lookup
    DB-->>SQL: 3 matching rows
    SQL-->>API: Vec&lt;Node&gt;
    API->>FMT: Serialize to JSON
    FMT-->>User: { "data": [...] }

    Note over User,DB: Total latency: &lt;10ms
```

**Example queries and their SQL**:

```sql
-- "What does main() call?"
SELECT n.name, n.kind, n.start_line
FROM edges e
JOIN nodes n ON e.target_node_id = n.id
WHERE e.source_node_id = (SELECT id FROM nodes WHERE name = 'main' LIMIT 1)
AND e.kind = 'Calls';
-- Returns: ['parse' (Function, line 12), 'process' (Function, line 25)]

-- "Find all functions with complexity > 10"
SELECT n.name, f.relative_path, m.cyclomatic_complexity
FROM nodes n
JOIN files f ON n.file_id = f.id
JOIN metrics m ON n.id = m.node_id
WHERE n.kind IN ('Function', 'Method')
AND m.cyclomatic_complexity > 10
ORDER BY m.cyclomatic_complexity DESC;
-- Returns: ['process_data' (src/etl.rs, 23), 'validate' (src/rules.rs, 15)]

-- "What files import from std::io?"
SELECT DISTINCT f.relative_path
FROM nodes n
JOIN edges e ON n.id = e.source_node_id
JOIN nodes target ON e.target_node_id = target.id
JOIN files f ON n.file_id = f.id
WHERE e.kind = 'Imports'
AND target.name = 'std::io';
-- Returns: ['src/main.rs', 'src/server.rs', 'src/config.rs']

-- "Find broken references"
SELECT br.name, br.kind, f.relative_path, br.line
FROM broken_refs br
JOIN files f ON br.file_id = f.id
ORDER BY f.relative_path, br.line;
-- Returns: ['undefined_func' (UnresolvedCall, src/main.rs, 42)]
```

**Query performance**:
| Query Type | Latency | Index Used |
|-----------|---------|------------|
| Symbol search (FTS5) | <2ms | nodes_fts |
| Simple lookup by name | <1ms | nodes(name) |
| Edge traversal | <5ms | edges(source_node_id) |
| Complex joins | <10ms | Multiple indexes |
| Metric filtering | <5ms | metrics(node_id) |

## Parallel Processing Pipeline

Astera uses rayon for parallel parsing. Multiple files are parsed simultaneously across all CPU cores:

```mermaid
flowchart LR
    FILES["1,247 source files"] --> POOL["Rayon Thread Pool<br/><i>N cores</i>"]

    POOL --> T1["Thread 1<br/>src/main.rs<br/><i>42 lines → 8 nodes</i>"]
    POOL --> T2["Thread 2<br/>src/parser.ts<br/><i>156 lines → 24 nodes</i>"]
    POOL --> T3["Thread 3<br/>src/utils.py<br/><i>89 lines → 12 nodes</i>"]
    POOL --> T4["Thread 4<br/>src/server.go<br/><i>203 lines → 31 nodes</i>"]
    POOL --> T5["...<br/><i>remaining 1,243 files</i>"]
    POOL --> TN["Thread N<br/><i>last batch</i>"]

    T1 --> COLLECT["Collect all results<br/><i>Vec&lt;(Vec&lt;Node&gt;, Vec&lt;Edge&gt;)&gt;</i>"]
    T2 --> COLLECT
    T3 --> COLLECT
    T4 --> COLLECT
    T5 --> COLLECT
    TN --> COLLECT

    COLLECT --> MERGE["Merge into unified graph<br/><i>Renumber IDs, link edges</i>"]

    style FILES fill:#9E9E9E,color:#fff
    style POOL fill:#FF9800,color:#fff
    style COLLECT fill:#4CAF50,color:#fff
    style MERGE fill:#2196F3,color:#fff
```

**Parallelization strategy**:
- Files are batched and distributed across available cores
- Each thread gets its own tree-sitter `Parser` instance (they're not thread-safe)
- Parsing is the most CPU-intensive stage — parallelization gives near-linear speedup
- Extraction runs on the same thread as parsing (avoids serializing the CST)
- Resolution and storage happen on a single thread (they need the full graph)

**Memory during parallel parsing**:
| Files in flight | Memory per file | Total concurrent memory |
|----------------|----------------|----------------------|
| 8 (8 cores) | ~15 KB CST + ~2 KB nodes | ~136 KB |
| 1,247 files total | Varies by size | ~15 MB peak |

## Error Handling Across the Pipeline

Errors at each stage are handled independently — a failure in one file doesn't crash the entire index:

```mermaid
flowchart TD
    DISC["Discovery"] -->|"File not found (deleted)"| D_ERR["Skip + Warning"]
    DISC -->|"Permission denied"| D_ERR2["Skip + Warning"]
    DISC -->|"Normal"| PARS["Parsing"]

    PARS -->|"Syntax error"| P_WARN["Error node in CST<br/><i>Continue with partial tree</i>"]
    PARS -->|"Empty file"| P_EMPTY["Minimal CST<br/><i>0 symbols extracted</i>"]
    PARS -->|"Normal"| EXTRACT["Extraction"]

    EXTRACT -->|"No symbols found"| E_WARN["0 nodes for this file<br/><i>Normal for config files</i>"]
    EXTRACT -->|"Normal"| RESOLVE["Resolution"]

    RESOLVE -->|"Name not found"| R_BROKEN["BrokenRef recorded<br/><i>Stored for later display</i>"]
    RESOLVE -->|"Ambiguous match"| R_HEURISTIC["Pick best heuristic<br/><i>Log if uncertain</i>"]
    RESOLVE -->|"Normal"| STORE["Storage"]

    STORE -->|"DB write error"| S_FATAL["❌ FATAL: Rollback + abort<br/><i>Data corruption risk</i>"]
    STORE -->|"Normal"| DONE["✅ Index complete"]

    D_ERR --> CONTINUE["Continue indexing<br/><i>Other files still processed</i>"]
    D_ERR2 --> CONTINUE
    P_WARN --> CONTINUE
    P_EMPTY --> CONTINUE
    E_WARN --> CONTINUE
    R_BROKEN --> CONTINUE
    R_HEURISTIC --> CONTINUE

    CONTINUE --> SUMMARY["Summary:<br/>✅ 1,240 files indexed<br/>⚠️ 7 files skipped<br/>⚠️ 47 broken refs"]

    style D_ERR fill:#FFC107,color:#000
    style D_ERR2 fill:#FFC107,color:#000
    style P_WARN fill:#FFC107,color:#000
    style R_BROKEN fill:#FF9800,color:#fff
    style S_FATAL fill:#f44336,color:#fff
    style DONE fill:#4CAF50,color:#fff
    style SUMMARY fill:#2196F3,color:#fff
```

**Error categories**:

| Category | Examples | Behavior | User Impact |
|----------|---------|----------|-------------|
| Skip & warn | File deleted, permission denied | Log warning, skip file | Missing file in index |
| Graceful degradation | Syntax error, empty file | Partial tree, fewer symbols | Some symbols missing |
| Recorded | Broken reference | Stored in broken_refs table | Shows in UI (not fatal) |
| Fatal | Database corruption, disk full | Rollback transaction, abort | Index incomplete |

## Memory/Data Size Estimates by Project Size

| Project Size | Source Files | LOC | Peak Memory | Index DB Size | Parse Time |
|-------------|-------------|-----|------------|---------------|------------|
| Small | ~50 | ~2K | ~5 MB | ~200 KB | ~50ms |
| Medium | ~500 | ~20K | ~30 MB | ~2 MB | ~300ms |
| Large | ~2,000 | ~100K | ~150 MB | ~10 MB | ~2s |
| Very Large | ~10,000 | ~500K | ~800 MB | ~50 MB | ~10s |
| Huge | ~50,000 | ~2M | ~3 GB | ~200 MB | ~40s |

**Scaling characteristics**:
- **Discovery**: O(n) in number of files — fast, I/O-bound
- **Parsing**: O(n) in LOC — CPU-bound, parallelized
- **Extraction**: O(n) in CST size — CPU-bound, parallelized
- **Resolution**: O(n × m) where n = references, m = definitions — worst case O(n²)
- **Storage**: O(n) in total rows — I/O-bound, batched

## Key Terms

| Term | Meaning |
|------|---------|
| **Pipeline** | Series of stages that transform data sequentially |
| **Stage** | One step in the pipeline, with defined input/output types |
| **Transform** | Change data from one form to another (e.g., source → CST → nodes) |
| **Metadata** | Data about data (file size, hash, language, line count) |
| **Batch insert** | Insert many rows at once in a single transaction (10–100× faster) |
| **FTS5 index** | SQLite full-text search extension (auto-maintained via triggers) |
| **Trigger** | SQL code that runs automatically on INSERT/UPDATE/DELETE |
| **Concrete Syntax Tree (CST)** | Full syntax tree including all tokens, whitespace, and punctuation |
| **Abstract Syntax Tree (AST)** | Simplified tree with only significant nodes (Astera extracts this) |
| **Rayon** | Rust library for data parallelism — thread pool for CPU-bound work |
| **Fan-in** | Number of symbols that reference a given symbol |
| **Fan-out** | Number of symbols that a given symbol references |
| **Cyclomatic Complexity** | Number of independent execution paths through a function |
| **Tarjan's SCC** | Algorithm to detect strongly connected components (cycles) in a graph |
| **Broken Reference** | An identifier that couldn't be resolved to any definition |
