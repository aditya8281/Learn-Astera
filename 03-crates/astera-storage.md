# astera-storage: The Memory

## What It Does

**astera-storage** saves and retrieves data from SQLite. It's the "filing cabinet" — everything gets stored here so you can find it later.

Think of it like a library's card catalog. The library has thousands of books (source files), each with many characters and plot points (symbols and relationships). The card catalog (SQLite database) lets you quickly find "all books by this author" or "all characters who interact with Hamlet" without reading every book from scratch.

## The Database

The database lives at `.astera/index.db` — a single SQLite file:

```
.astera/
├── index.db    ← SQLite database (all your data)
└── config.toml ← Your project settings
```

## Entity-Relationship Diagram

```mermaid
erDiagram
    FILES {
        INTEGER id PK
        TEXT repo_root
        TEXT relative_path UK
        TEXT language
        TEXT hash
        INTEGER size
        INTEGER line_count
        TEXT indexed_at
        TEXT last_modified
    }

    NODES {
        INTEGER id PK
        TEXT kind
        TEXT name
        INTEGER file_id FK
        INTEGER start_line
        INTEGER start_col
        INTEGER end_line
        INTEGER end_col
        TEXT doc_comment
        TEXT properties
    }

    EDGES {
        INTEGER id PK
        INTEGER source_node_id FK
        INTEGER target_node_id FK
        TEXT kind
        TEXT properties
        INTEGER file_id FK
    }

    BROKEN_REFS {
        INTEGER id PK
        INTEGER source_node_id FK
        TEXT ref_name
        INTEGER file_id FK
        INTEGER line
        TEXT kind
        TEXT target_name
    }

    NODES_FTS {
        INTEGER rowid FK
        TEXT name
        TEXT doc_comment
        TEXT properties
    }

    SNAPSHOTS {
        INTEGER id PK
        TEXT timestamp
        TEXT commit_hash
        INTEGER total_files
        INTEGER total_nodes
        INTEGER total_edges
        REAL avg_complexity
        INTEGER max_complexity
        INTEGER circular_deps
    }

    METRIC_HISTORY {
        INTEGER id PK
        INTEGER snapshot_id FK
        TEXT metric_name
        REAL metric_value
    }

    FILES ||--o{ NODES : "file_id"
    FILES ||--o{ EDGES : "file_id (optional)"
    FILES ||--o{ BROKEN_REFS : "file_id"
    NODES ||--o{ EDGES : "source_node_id"
    NODES ||--o{ EDGES : "target_node_id"
    NODES ||--o{ BROKEN_REFS : "source_node_id"
    NODES ||--o| NODES_FTS : "auto-sync via triggers"
    SNAPSHOTS ||--o{ METRIC_HISTORY : "snapshot_id"
```

**Key relationships**:
- A `files` row owns many `nodes` (one file contains many symbols)
- A `nodes` row connects to other `nodes` via `edges` (symbol A calls symbol B)
- `broken_refs` point to a `nodes` row that couldn't resolve its reference
- `nodes_fts` is a virtual table that mirrors `nodes` for full-text search (auto-maintained by triggers)
- `snapshots` track repository evolution over time, with `metric_history` storing trend data

## Tables

### files

Stores information about every source file:

```sql
CREATE TABLE files (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    repo_root TEXT NOT NULL,
    relative_path TEXT NOT NULL UNIQUE,
    language TEXT NOT NULL,
    hash TEXT NOT NULL,              -- SHA-256 for change detection
    size INTEGER NOT NULL,
    line_count INTEGER NOT NULL,
    indexed_at TEXT NOT NULL DEFAULT (datetime('now')),
    last_modified TEXT NOT NULL
);
```

The `hash` field is critical for incremental re-indexing. Before re-parsing a file, Astera checks if its SHA-256 hash has changed. If not, the file is skipped — this makes `astera watch` fast because unchanged files aren't re-parsed.

### nodes

Stores every symbol found in the code:

```sql
CREATE TABLE nodes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    kind TEXT NOT NULL,              -- "Function", "Class", etc.
    name TEXT NOT NULL,              -- "main", "Database", etc.
    file_id INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
    start_line INTEGER NOT NULL,
    start_col INTEGER NOT NULL,
    end_line INTEGER NOT NULL,
    end_col INTEGER NOT NULL,
    doc_comment TEXT,
    properties TEXT NOT NULL DEFAULT '{}'
);
```

**Indexes for fast queries**:
```sql
CREATE INDEX idx_nodes_kind ON nodes(kind);
CREATE INDEX idx_nodes_name ON nodes(name);
CREATE INDEX idx_nodes_file ON nodes(file_id);
```

### edges

Stores relationships between symbols:

```sql
CREATE TABLE edges (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source_node_id INTEGER NOT NULL REFERENCES nodes(id) ON DELETE CASCADE,
    target_node_id INTEGER NOT NULL REFERENCES nodes(id) ON DELETE CASCADE,
    kind TEXT NOT NULL,
    properties TEXT NOT NULL DEFAULT '{}',
    file_id INTEGER REFERENCES files(id) ON DELETE SET NULL
);
```

**Indexes for fast traversal**:
```sql
CREATE INDEX idx_edges_source ON edges(source_node_id);
CREATE INDEX idx_edges_target ON edges(target_node_id);
CREATE INDEX idx_edges_kind ON edges(kind);
CREATE INDEX idx_edges_unique ON edges(source_node_id, target_node_id, kind);
```

The unique index on `(source, target, kind)` prevents duplicate edges — if `main()` calls `parse()`, you don't want two `Calls` edges for the same call site.

### broken_refs

Stores references that couldn't be resolved:

```sql
CREATE TABLE broken_refs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source_node_id INTEGER NOT NULL REFERENCES nodes(id) ON DELETE CASCADE,
    ref_name TEXT NOT NULL,
    file_id INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
    line INTEGER NOT NULL,
    kind TEXT NOT NULL,              -- "UnresolvedCall", "DeadImport", "UnresolvedRef"
    target_name TEXT
);
```

### snapshots

Tracks repository state over time for evolution analysis:

```sql
CREATE TABLE snapshots (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL DEFAULT (datetime('now')),
    commit_hash TEXT,
    total_files INTEGER NOT NULL,
    total_nodes INTEGER NOT NULL,
    total_edges INTEGER NOT NULL,
    avg_complexity REAL NOT NULL DEFAULT 0.0,
    max_complexity INTEGER NOT NULL DEFAULT 0,
    circular_deps INTEGER NOT NULL DEFAULT 0
);
```

### nodes_fts

Full-text search index (auto-maintained by triggers):

```sql
CREATE VIRTUAL TABLE nodes_fts USING fts5(
    name, doc_comment, properties,
    content='nodes',
    content_rowid='id'
);
```

## The Insert Pipeline

When Astera indexes a repository, data flows into the database in a specific order:

```mermaid
flowchart TD
    START["🚀 Begin Index"]
    TX["BEGIN TRANSACTION"]
    FILES["📁 Batch Insert Files<br/><i>INSERT INTO files<br/>for each discovered file</i>"]
    CHANGE{"🔄 File Changed?<br/><i>Compare SHA-256 hash</i>"}
    SKIP["⏭️ Skip File<br/><i>Hash matches — no changes</i>"]
    PARSE["🌲 Parse Source<br/><i>tree-sitter → nodes + edges</i>"]
    NODES["📦 Batch Insert Nodes<br/><i>INSERT INTO nodes<br/>for each symbol</i>"]
    EDGES["🔗 Batch Insert Edges<br/><i>INSERT INTO edges<br/>for each relationship</i>"]
    BROKEN["❌ Insert Broken Refs<br/><i>INSERT INTO broken_refs<br/>for unresolved references</i>"]
    COMMIT["✅ COMMIT TRANSACTION"]
    FTS["🔍 FTS5 Triggers Fire<br/><i>Auto-sync nodes → nodes_fts</i>"]
    DONE["📊 Index Complete"]

    START --> TX --> FILES --> CHANGE
    CHANGE -->|"changed or new"| PARSE --> NODES --> EDGES --> BROKEN --> COMMIT --> FTS --> DONE
    CHANGE -->|"unchanged"| SKIP --> FILES
```

**Why batch insert?** Inserting 10,000 rows one at a time takes ~10 seconds. Batch inserting them inside a single transaction takes ~0.1 seconds. That's a 100x speedup from transaction batching alone.

**Why this order?** Files must be inserted first because nodes reference `files(id)`. Nodes must be inserted before edges because edges reference `nodes(id)`. This foreign key dependency enforces the insertion order.

## The Query Pipeline

When the API receives a request, it queries the database:

```mermaid
flowchart TD
    REQUEST["🌐 API Request<br/><i>GET /api/symbols?kind=Function</i>"]
    SQL["📝 Build SQL Query<br/><i>SELECT * FROM nodes<br/>WHERE kind = 'Function'</i>"]
    INDEX{"📊 Index Available?<br/><i>Is there an index on the<br/>column being filtered?</i>"}
    INDEX_SCAN["⚡ Index Lookup<br/><i>B-tree traversal: O(log n)</i>"]
    FULL_SCAN["🔍 Full Table Scan<br/><i>Read every row: O(n)</i>"]
    FTS{"🔎 Full-Text Search?<br/><i>Query contains MATCH?</i>"}
    FTS_SEARCH["📚 FTS5 Search<br/><i>BM25 ranking: O(log n)</i>"]
    RESULTS["📋 Results<br/><i>Vec of Node/Edge structs</i>"]
    SERIALIZE["📦 Serialize to JSON<br/><i>serde_json::to_string()</i>"]
    RESPONSE["✅ HTTP Response<br/><i>{ data: [...], meta: {...} }</i>"]

    REQUEST --> SQL --> INDEX
    INDEX -->|"yes"| INDEX_SCAN --> RESULTS
    INDEX -->|"no"| FULL_SCAN --> RESULTS
    FTS -->|"yes"| FTS_SEARCH --> RESULTS
    FTS -->|"no"| SQL
    RESULTS --> SERIALIZE --> RESPONSE
```

## FTS5: Full-Text Search

SQLite's FTS5 extension enables fast text search with BM25 ranking:

```sql
-- Find all symbols with "parse" in their name or doc comment
SELECT * FROM nodes_fts WHERE nodes_fts MATCH 'parse';

-- Search with prefix matching
SELECT * FROM nodes_fts WHERE nodes_fts MATCH 'par*';

-- Search with phrase matching
SELECT * FROM nodes_fts WHERE nodes_fts MATCH '"error handling"';

-- Results ranked by relevance (BM25)
-- "parse_file" ranks higher than "parser_helper" if you searched "parse"
```

FTS5 is maintained automatically via triggers — when you insert a node, it's automatically added to the search index:

```sql
CREATE TRIGGER nodes_ai AFTER INSERT ON nodes BEGIN
    INSERT INTO nodes_fts(rowid, name, doc_comment, properties)
    VALUES (new.id, new.name, new.doc_comment, new.properties);
END;

CREATE TRIGGER nodes_ad AFTER DELETE ON nodes BEGIN
    INSERT INTO nodes_fts(nodes_fts, rowid, name, doc_comment, properties)
    VALUES ('delete', old.id, old.name, old.doc_comment, old.properties);
END;
```

If FTS5 isn't available (some SQLite builds lack it), Astera gracefully falls back to LIKE search.

## WAL Mode: Concurrent Reads

Astera enables WAL (Write-Ahead Logging) mode for performance:

```rust
conn.execute_batch("PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL;")?;
```

**Why WAL?** In the default journal mode, a write locks the entire database — readers block until the write completes. In WAL mode:

| Operation | Default Mode | WAL Mode |
|-----------|-------------|----------|
| Read during write | ❌ Blocked | ✅ Concurrent |
| Write throughput | Normal | ~2x faster |
| Crash recovery | Full replay | Partial replay |

This matters because `astera watch` re-indexes files in the background while the API serves requests to the frontend. With WAL, the frontend never stalls.

## Graph Cache

For performance, `Database` maintains an in-memory cache of graph data that changes rarely:

```rust
struct GraphCache {
    all_nodes: Vec<Node>,
    all_edges: Vec<Edge>,
}

pub struct Database {
    conn: Connection,
    graph_cache: RefCell<Option<GraphCache>>,
    generation: Cell<u64>,
}
```

When the cache is populated, graph queries skip the database entirely. When data changes (re-index), the cache is invalidated and rebuilt on the next request. The `generation` counter tracks which version of the cache is current.

## Batch Insert Performance

| Approach | 10k Nodes | 100k Nodes | 1M Nodes |
|----------|-----------|------------|----------|
| Individual INSERTs | ~10s | ~100s | ~1000s |
| Batch in transaction | ~0.1s | ~0.5s | ~3s |
| Speedup | 100x | 200x | 300x |

The speedup comes from:
1. **Transaction overhead**: Opening/closing a transaction for each row is expensive
2. **Index maintenance**: SQLite updates indexes after each INSERT; batching defers this
3. **Disk I/O**: Fewer fsync() calls with batched writes

## Why SQLite?

| Alternative | Why SQLite is Better |
|------------|---------------------|
| **PostgreSQL** | Requires separate server, installation, configuration. Too heavy for local-first analysis. |
| **MySQL** | Same as PostgreSQL — server-based databases add operational complexity |
| **JSON files** | Slow queries (O(n) scan), no indexing, no full-text search, no concurrent reads |
| **In-memory** | Data lost when program exits. Astera needs persistence across sessions. |

SQLite gives you:
- **Zero setup**: No server to install, configure, or manage
- **Single file**: Entire database is one portable `.db` file
- **Fast queries**: B-tree indexes make lookups O(log n)
- **Full-text search**: FTS5 with BM25 ranking
- **Concurrent reads**: WAL mode allows simultaneous readers during writes
- **ACID transactions**: Consistent data even on crashes
- **Cross-platform**: Works on Linux, macOS, Windows without changes

## Key Operations

### Inserting Data

```rust
// Insert a file
db.insert_file(&File {
    relative_path: "src/main.rs".into(),
    language: "rust".into(),
    hash: "abc123".into(),
    // ...
})?;

// Insert nodes (batch — much faster than one-at-a-time)
db.insert_nodes(&[node1, node2, node3])?;

// Insert edges (batch)
db.insert_edges(&[edge1, edge2, edge3])?;
```

### Querying Data

```rust
// Find all functions
let functions = db.query_nodes_by_kind(NodeKind::Function)?;

// Find what main() calls (outgoing Calls edges)
let callees = db.query_outgoing_edges(main_id, EdgeKind::Calls)?;

// Full-text search
let results = db.search_nodes("parse")?;

// Find broken refs
let broken = db.query_broken_refs(None)?;

// Get all nodes for graph visualization
let (nodes, edges) = db.get_all_graph_data()?;
```

### Updating

```rust
// Clear old data before re-index
db.clear_all()?;
// Then insert fresh data
```

## Key Terms

| Term | Meaning |
|------|---------|
| **SQLite** | Embedded database engine (no server needed, one file) |
| **Table** | Collection of rows with the same columns |
| **Row** | One record in a table |
| **Column** | One field in a record |
| **Primary key** | Unique identifier for each row (auto-incrementing integer) |
| **Foreign key** | Reference to another table's primary key (enforces referential integrity) |
| **Index** | B-tree data structure that speeds up queries from O(n) to O(log n) |
| **FTS5** | Full-text search extension for SQLite (BM25 ranking) |
| **WAL** | Write-Ahead Logging — allows concurrent reads during writes |
| **Trigger** | SQL code that runs automatically on INSERT/UPDATE/DELETE |
| **Batch insert** | Insert many rows at once inside a transaction |
| **Cascade delete** | Deleting a row automatically deletes all rows that reference it |
| **Graph cache** | In-memory cache of graph data to avoid repeated DB queries |
