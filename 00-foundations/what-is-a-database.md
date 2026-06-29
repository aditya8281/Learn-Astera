# What Is a Database? (SQLite Specifically)

## The Problem

Programs need to store data that persists after the program closes. Variables in memory disappear when the program ends. You need somewhere on disk.

This is like the difference between thinking of a number (it's in your head, but gone when you forget) versus writing it in a notebook (it persists, you can look it up later).

## Types of Databases

| Type | Examples | How it works | Trade-offs |
|------|----------|-------------|------------|
| **File** | `.txt`, `.json` | Read/write raw files | Simple but slow for large data, no query language |
| **Client-Server** | PostgreSQL, MySQL | Separate server process, network connections | Powerful but requires setup, running, and maintenance |
| **Embedded** | SQLite | Library inside your program, no server | Zero setup, portable, but limited for massive scale |

### When to Use Which

- **File (JSON/TOML)**: Config files, small data that rarely changes. Astera uses `Cargo.toml` for this.
- **Client-Server (PostgreSQL)**: Web applications with thousands of concurrent users. Not what Astera needs.
- **Embedded (SQLite)**: Single-user tools that need fast, reliable queries on local data. Perfect for Astera.

## What Is SQLite?

SQLite is a database engine that lives inside your program. There is no separate server process. The entire database is one file on disk. The database engine is compiled directly into the binary — it's just a library your program calls.

```mermaid
graph TB
    subgraph "Your Computer"
        subgraph "Astera Binary"
            APP["Astera Application\n(analyzes your code)"]
            SQLIB["SQLite Library\n(compiled into the binary)"]
            APP <-->|"calls functions\nlike db.execute()"| SQLIB
        end

        DB[("💾 index.db\nSingle file on disk\nContains all tables")]
        SQLIB <-->|"reads/writes\nvia file I/O"| DB
    end

    style APP fill:#e8f5e9,stroke:#4caf50,color:#000
    style SQLIB fill:#fff3e0,stroke:#ff9800,color:#000
    style DB fill:#e3f2fd,stroke:#2196f3,color:#000
```

The key insight: there's no "database server" running in the background. When Astera wants to save a symbol, it calls a function *inside its own process* that writes directly to `index.db`. When Astera exits, the database file just sits on disk, waiting for the next run.

### Why SQLite for Astera?

1. **Zero setup** — no server to install, configure, or start
2. **Single file** — the entire index is `.astera/index.db`
3. **Portable** — copy the file to another machine, it just works
4. **Fast enough** — handles millions of rows efficiently
5. **Reliable** — battle-tested (used in every smartphone, browser, OS)

## SQL: The Query Language

SQL (Structured Query Language) is how you talk to a database:

```sql
-- Create a table (define structure)
CREATE TABLE nodes (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    kind TEXT NOT NULL
);

-- Insert data
INSERT INTO nodes (name, kind) VALUES ('main', 'Function');
INSERT INTO nodes (name, kind) VALUES ('Parser', 'Class');

-- Query data
SELECT * FROM nodes WHERE kind = 'Function';
-- Returns: { id: 1, name: 'main', kind: 'Function' }

-- Count rows
SELECT COUNT(*) FROM nodes;
-- Returns: 2
```

### A Concrete Example: Querying Astera's Database

Imagine you've indexed a project and want to find all functions. In Astera, the Rust code that does this looks like:

```rust
// Simplified from astera-storage
let rows = conn.prepare(
    "SELECT id, name FROM nodes WHERE kind = 'Function'"
)?.query_map([], |row| {
    Ok((
        row.get::<_, i64>(0)?,   // id
        row.get::<_, String>(1)?, // name
    ))
})?;

for row in rows {
    let (id, name) = row?;
    println!("Function #{}: {}", id, name);
}
// Output:
// Function #1: main
// Function #3: parse
// Function #7: add
```

Or from the command line:

```bash
# Find all broken references in your code
astera query search "broken_ref"

# Export all symbols to JSON
astera export -o graph.json
```

Behind the scenes, both of these translate to SQL queries against the same database.

## Astera's Tables

Astera's database has these tables:

```mermaid
erDiagram
    files ||--o{ nodes : "contains"
    files ||--o{ broken_refs : "has"
    nodes ||--o{ edges : "source of"
    nodes ||--o{ edges : "target of"
    nodes ||--o{ broken_refs : "referenced by"
    files ||--o{ metric_history : "tracked in"

    files {
        INTEGER id PK
        TEXT path "relative file path"
        TEXT language "rust, python, etc."
        INTEGER size_bytes
    }

    nodes {
        INTEGER id PK
        INTEGER file_id FK "→ files.id"
        TEXT name "symbol name"
        TEXT kind "Function, Class, etc."
        TEXT doc_comment "documentation"
        INTEGER start_line
        INTEGER end_line
    }

    edges {
        INTEGER id PK
        INTEGER source_id FK "→ nodes.id"
        INTEGER target_id FK "→ nodes.id"
        TEXT kind "calls, imports, contains"
    }

    broken_refs {
        INTEGER id PK
        INTEGER node_id FK "→ nodes.id"
        INTEGER file_id FK "→ files.id"
        TEXT ref_name "unresolved reference"
    }

    metric_history {
        INTEGER id PK
        INTEGER file_id FK "→ files.id"
        TEXT metric_name "complexity, coupling"
        REAL value
        TEXT recorded_at
    }
```

### What Each Table Stores

- **`files`** — Every source file that was indexed (one row per file)
- **`nodes`** — Every symbol: functions, classes, variables, constants (one row per symbol, linked to its file)
- **`edges`** — Relationships between symbols: "A calls B", "C imports D" (each edge links two nodes)
- **`broken_refs`** — References that couldn't be resolved (like `use old_module::removed_fn`)
- **`metric_history`** — Metric values over time for trend analysis

### Why Not Just Use JSON Files?

You could store data in JSON. Here's why SQLite is better:

| Operation | JSON File | SQLite |
|-----------|-----------|--------|
| Find all functions | Read entire file, parse, filter | Indexed query: milliseconds |
| Add one symbol | Read entire file, modify, write entire file | Append one row |
| Concurrent reads | File locking issues | WAL mode allows concurrent reads |
| 100K symbols | Slow, memory-heavy | Fast, streamed |

Think of it like a library:
- **JSON file** = a single notebook with every book listed. To find all mystery novels, you flip through every page.
- **SQLite** = a card catalog with indexes. You look up "mystery" in the genre index, and it tells you exactly which shelf to check.

## FTS5: Full-Text Search

SQLite has an extension called FTS5 for full-text search:

```sql
-- Create a search index
CREATE VIRTUAL TABLE nodes_fts USING fts5(name, doc_comment);

-- Search (finds "parse" in any name or comment)
SELECT * FROM nodes_fts WHERE nodes_fts MATCH 'parse';

-- More advanced: find "config" near "database"
SELECT * FROM nodes_fts WHERE nodes_fts MATCH 'config database';

-- With relevance ranking
SELECT *, rank FROM nodes_fts
WHERE nodes_fts MATCH 'parse'
ORDER BY rank;
```

FTS5 uses BM25 ranking — it returns results ordered by relevance, not just by whether the word appears. Astera falls back to simple `LIKE` search if FTS5 isn't available.

### How FTS5 Works Under the Hood

FTS5 builds an **inverted index** — a data structure that maps every word to the documents containing it. Instead of scanning every row to find matches, it does a direct lookup:

| Word | Appears in |
|------|-----------|
| `parse` | nodes 3, 7, 15, 42 |
| `config` | nodes 12, 31 |
| `file` | nodes 1, 5, 8, 12, 42 |

When you search for `"parse"`, FTS5 jumps straight to nodes 3, 7, 15, 42 — no scanning needed. This makes search on millions of symbols nearly instant.

## WAL Mode: Concurrent Access

SQLite's default journal mode locks the database during writes. WAL (Write-Ahead Logging) mode changes this:

```mermaid
flowchart LR
    subgraph "Default Mode"
        R1["Read"] -->|"ok"| DB1[("DB")]
        W1["Write"] -->|"locks DB"| DB1
        R2["Read"] -->|"must wait ⏳"| DB1
    end

    subgraph "WAL Mode"
        R3["Read"] -->|"ok"| DB2[("WAL")]
        W2["Write"] -->|"appends to WAL"| DB2
        R3b["Read"] -->|"ok, reads snapshot 📸"| DB2
    end
```

In WAL mode, writes go to a separate log file. Readers see a consistent snapshot from before the write started. This means:
- **Readers don't block writers**
- **Writers don't block readers**
- Both can happen simultaneously

This matters for Astera because `astera watch` re-indexes files (writing) while the web UI queries the database (reading) — they need to coexist without errors.

## Key Terms

| Term | Meaning |
|------|---------|
| **Database** | Organized storage for structured data |
| **SQLite** | Embedded database engine (no server needed) |
| **SQL** | Structured Query Language — how you query databases |
| **Table** | A collection of rows with the same columns (like a spreadsheet) |
| **Row** | One record in a table (like one row in a spreadsheet) |
| **Column** | One field in a record (like one column in a spreadsheet) |
| **Index** | A data structure that speeds up queries (like a book's index) |
| **FTS5** | SQLite's full-text search extension |
| **Inverted index** | Maps words → documents (the data structure FTS5 uses) |
| **WAL** | Write-Ahead Logging — allows concurrent reads during writes |
| **Schema** | The structure of your tables (what columns exist, what types) |
| **BM25** | A ranking algorithm that measures how relevant a document is to a query |
