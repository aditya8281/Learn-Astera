# How Astera Works: End to End

## The Big Picture

When you run `astera index`, Astera transforms your raw source files into a queryable database through 7 distinct stages. Each stage consumes the output of the previous one, creating a clean data pipeline.

```mermaid
flowchart TD
    A["🖥️ You: astera index"] --> B["📁 Discovery\nScan filesystem"]
    B -->|"1,247 files found"| C["🌳 Parsing\nTree-sitter CST"]
    C -->|"1,247 syntax trees"| D["🔍 Symbol Extraction\nWalk CSTs"]
    D -->|"8,432 nodes extracted"| E["🔗 Edge Construction\nRelationships"]
    E -->|"12,891 edges built"| F["🎯 Reference Resolution\nMatch identifiers"]
    F -->|"6,234 refs resolved"| G["💾 Storage\nSQLite + FTS5"]
    G -->|"47 broken refs detected"| H["✅ Done!\nQueryable in <10ms"]

    style A fill:#4CAF50,color:#fff
    style H fill:#2196F3,color:#fff
    style G fill:#FF9800,color:#fff
```

### Timing Estimates (1,000 LOC project)

| Stage | Time | % of Total |
|-------|------|------------|
| Discovery | ~5ms | <1% |
| Parsing | ~80ms | 40% |
| Symbol Extraction | ~30ms | 15% |
| Edge Construction | ~20ms | 10% |
| Reference Resolution | ~40ms | 20% |
| Storage (write) | ~15ms | 7% |
| FTS5 Index Build | ~10ms | 5% |
| **Total** | **~200ms** | **100%** |

For larger projects (100K LOC), expect ~2–4 seconds total. Parsing scales linearly; resolution scales with the square of reference count in worst case.

## Full Request Flow: `astera index`

Here's the complete journey from CLI invocation to indexed database, showing every layer of the system:

```mermaid
sequenceDiagram
    participant User
    participant CLI as CLI (clap)
    participant Disc as Discovery
    participant DiscUtil as ignore crate
    participant Parser as Parser (tree-sitter)
    participant Resolver as Resolver
    participant Metrics as Metrics
    participant Storage as Storage (rusqlite)
    participant DB as SQLite DB

    User->>CLI: astera index
    CLI->>CLI: Parse args, load WorkspaceConfig
    CLI->>Disc: discover_files("/path/to/repo")
    Disc->>DiscUtil: Walk directory tree
    DiscUtil-->>Disc: 1,247 source file paths
    Disc-->>CLI: Vec<File> with metadata

    CLI->>Parser: parse_files(files)
    Note over Parser: Parallel via rayon thread pool

    loop Each file (batched, 8 threads)
        Parser->>Parser: Select grammar for language
        Parser->>Parser: tree_sitter::Parser::parse()
        Parser->>Parser: Walk CST, extract symbols
    end

    Parser-->>CLI: (Vec<Node>, Vec<Edge>)

    CLI->>Resolver: resolve_references(nodes, edges)
    Resolver->>Resolver: Build definition map (name→id)
    Resolver->>Resolver: Match references to definitions
    Resolver->>Resolver: Detect broken references
    Resolver-->>CLI: (resolved_edges, broken_refs)

    CLI->>Metrics: compute_metrics(nodes, edges)
    Metrics->>Metrics: Cyclomatic complexity
    Metrics->>Metrics: Coupling (fan-in/fan-out)
    Metrics->>Metrics: Tarjan SCC
    Metrics-->>CLI: Vec<Metric>

    CLI->>Storage: save_to_db(files, nodes, edges, metrics, broken_refs)
    Storage->>DB: BEGIN TRANSACTION
    Storage->>DB: INSERT INTO files (1,247 rows)
    Storage->>DB: INSERT INTO nodes (8,432 rows)
    Storage->>DB: INSERT INTO edges (12,891 rows)
    Storage->>DB: INSERT INTO metrics
    Storage->>DB: INSERT INTO broken_refs (47 rows)
    Storage->>DB: COMMIT
    Storage->>DB: FTS5 triggers auto-populate index
    Storage-->>CLI: Index complete

    CLI-->>User: ✅ Indexed 1,247 files → .astera/index.db (2.3 MB)
```

## Step 1: Discovery

**What happens**: Astera walks the filesystem, finds all source files using the same `ignore` crate that powers ripgrep.

**How**: Respects `.gitignore`, `.ignore`, and `.asteraignore`. Skips binary files, images, and non-source extensions.

```mermaid
graph TD
    Root["📂 /home/user/project"] --> Src["📂 src/"]
    Root --> NM["📂 node_modules/"]
    Root --> Tgt["📂 target/"]
    Root --> Git["📂 .git/"]

    Src --> Main["✅ main.rs (Rust)"]
    Src --> Parser["✅ parser.ts (TypeScript)"]
    Src --> Utils["✅ utils.py (Python)"]

    NM["❌ Skipped (.gitignored)"]
    Tgt["❌ Skipped (.gitignored)"]
    Git["❌ Skipped (.gitignored)"]

    style Main fill:#4CAF50,color:#fff
    style Parser fill:#2196F3,color:#fff
    style Utils fill:#FFC107,color:#000
    style NM fill:#f44336,color:#fff
    style Tgt fill:#f44336,color:#fff
    style Git fill:#f44336,color:#fff
```

**What's counted as "source code"** — extensions mapped to languages:

| Extension | Language | Tree-sitter Grammar |
|-----------|----------|-------------------|
| `.rs` | Rust | `tree_sitter_rust` |
| `.ts`, `.tsx` | TypeScript | `tree_sitter_typescript` |
| `.js`, `.jsx` | JavaScript | `tree_sitter_javascript` |
| `.py` | Python | `tree_sitter_python` |
| `.go` | Go | `tree_sitter_go` |
| `.c`, `.h` | C | `tree_sitter_c` |
| `.cpp`, `.hpp` | C++ | `tree_sitter_cpp` |
| `.java` | Java | `tree_sitter_java` |

**Implementation detail**:
```rust
// astera-discovery/src/lib.rs (simplified)
pub fn discover(root: &Path) -> anyhow::Result<Vec<DiscoveredFile>> {
    let walker = ignore::WalkBuilder::new(root)
        .hidden(true)          // skip hidden dirs
        .git_ignore(true)      // respect .gitignore
        .build();

    for entry in walker.filter_map(|e| e.ok()) {
        let path = entry.path();
        if let Some(lang) = classify_language(path) {
            files.push(DiscoveredFile { path, language: lang });
        }
    }
    Ok(files)
}
```

**Trade-offs**:
- ✅ Fast — uses parallel directory traversal
- ✅ Respects existing ignore rules — no surprises
- ⚠️ If your `.gitignore` is wrong, you might miss or include wrong files
- ⚠️ Follows symlinks only by default; can be configured

## Step 2: Parsing

**What happens**: Each file is parsed into a Concrete Syntax Tree (CST) using tree-sitter. Tree-sitter is error-tolerant — it always produces a tree, even with syntax errors.

**The process**:
1. Select the correct tree-sitter grammar for the file's language
2. Create a `tree_sitter::Parser` instance
3. Parse the source code into a CST
4. If parsing fails, tree-sitter still produces a partial tree (error nodes inserted)

**Example — TypeScript file**:
```typescript
// Input: src/calculator.ts
export function add(a: number, b: number): number {
    return a + b;
}

export function multiply(a: number, b: number): number {
    let result = 0;
    for (let i = 0; i < b; i++) {
        result = add(result, a);
    }
    return result;
}
```

Tree-sitter produces:
```mermaid
graph TD
    SF["source_file"] --> FD1["function_declaration: add"]
    SF --> FD2["function_declaration: multiply"]

    FD1 --> P1["parameters: a, b"]
    FD1 --> RT1["return_type: number"]
    FD1 --> B1["block"]
    B1 --> RS1["return_statement: a + b"]

    FD2 --> P2["parameters: a, b"]
    FD2 --> RT2["return_type: number"]
    FD2 --> B2["block"]
    B2 --> VL["variable_declaration: result"]
    B2 --> FL["for_statement"]
    FL --> BODY["block"]
    BODY --> ASG["assignment: result = add(result, a)"]
    B2 --> RS2["return_statement: result"]

    style SF fill:#9C27B0,color:#fff
    style FD1 fill:#2196F3,color:#fff
    style FD2 fill:#2196F3,color:#fff
```

**Why tree-sitter**:
- **Error-tolerant**: Works with broken/incomplete code — no panics, no crashes
- **Fast**: Millions of lines per second; for a 1,000 LOC file, parsing takes <1ms
- **Incremental**: Re-parsing an edited file only re-parses changed regions (future optimization)
- **8 languages**: One grammar per language, all with the same API

**Each language grammar** is a separate crate:
```rust
// Selecting the grammar based on language
match file.language {
    "rust"       => tree_sitter_rust::language(),
    "typescript" => tree_sitter_typescript::language(),
    "python"     => tree_sitter_python::language(),
    "go"         => tree_sitter_go::language(),
    // ... etc.
}
```

**Error-tolerant parsing example**:
```rust
// This has a syntax error (missing closing paren)
fn broken( {
    return 42;
}

// Tree-sitter still produces:
// source_file
// └── function_item (ERROR node for broken syntax)
//     └── block
//         └── return_statement: 42
```

## Step 3: Symbol Extraction

**What happens**: Astera walks each syntax tree and extracts "symbols" — the meaningful constructs in your code.

**What counts as a symbol**:

| Symbol Kind | Examples | NodeKind |
|-------------|----------|----------|
| Function | `fn main()`, `def process()`, `function init()` | `Function` |
| Class/Struct | `struct Database`, `class Service` | `Class` |
| Method | `impl Database { fn query() }` | `Method` |
| Variable | `let config = ...`, `const MAX = ...` | `Variable` |
| Import | `use std::io`, `import os` | `Import` |
| Interface | `interface Config { ... }` | `Interface` |
| Enum | `enum Status { ... }` | `Enum` |
| Module | `mod utils`, `module.exports` | `Module` |

**What does NOT count**:
- Comments, whitespace, operators, literals — these are in the CST but we skip them

**Example — Rust file**:
```rust
use std::collections::HashMap;   // → Node(Import, "std::collections::HashMap")

pub struct Database {             // → Node(Class, "Database")
    connections: Vec<Connection>, // → Node(Field, "connections")
    pool_size: usize,            // → Node(Field, "pool_size")
}

impl Database {
    pub fn new(size: usize) -> Self {      // → Node(Method, "new")
        Database {
            connections: Vec::new(),
            pool_size: size,
        }
    }

    pub fn query(&self, sql: &str) -> Result<Vec<Row>> { // → Node(Method, "query")
        let mut results = Vec::new();   // → Node(Variable, "results")
        // ... execute query ...
        Ok(results)
    }
}

pub fn connect(url: &str) -> Database {  // → Node(Function, "connect")
    Database::new(10)
}
```

**Extracted nodes**:
```
Node { kind: Import,    name: "std::collections::HashMap", file_id: 1, line: 1  }
Node { kind: Class,     name: "Database",                  file_id: 1, line: 4  }
Node { kind: Field,     name: "connections",               file_id: 1, line: 5  }
Node { kind: Field,     name: "pool_size",                 file_id: 1, line: 6  }
Node { kind: Method,    name: "new",                       file_id: 1, line: 10 }
Node { kind: Method,    name: "query",                     file_id: 1, line: 16 }
Node { kind: Variable,  name: "results",                   file_id: 1, line: 17 }
Node { kind: Function,  name: "connect",                   file_id: 1, line: 22 }
```

## Step 4: Edge Construction

**What happens**: Astera connects nodes with typed edges based on structural and semantic relationships found in the syntax tree.

**Edge types**:

| Edge | How It's Created | Example |
|------|------------------|---------|
| `Contains` | Parent-child in the syntax tree | File → Function, Function → Variable |
| `Calls` | Function call expression found | `main()` → `parse()` |
| `References` | Identifier usage (variable, type, etc.) | variable use → variable definition |
| `Imports` | Import/use statement | file → imported module |
| `DependsOn` | File-level dependency | file → file it imports |
| `Implements` | Class implements interface | `Service` → `IService` |
| `Extends` | Class extends another class | `SQLiteDB` → `Database` |

**Example**:
```rust
fn main() {
    let parser = Parser::new();      // References: main → Parser, main → Parser::new
    let ast = parser.parse(code);    // Calls: main → parse
    process(ast);                    // Calls: main → process
}

fn parse(input: &str) -> Ast { /* ... */ }
fn process(data: Ast) { /* ... */ }
```

**Edges created**:
```
Edge { source: main,      target: Parser,      kind: References }
Edge { source: main,      target: new,         kind: Calls }
Edge { source: main,      target: parse,       kind: Calls }
Edge { source: main,      target: process,     kind: Calls }
Edge { source: main,      target: parser_var,  kind: References }
Edge { source: main,      target: code,        kind: References }
Edge { source: main,      target: ast,         kind: References }
```

**Call resolution across files**:
```python
# file_a.py
from file_b import process_data
result = process_data(raw_input)   # Calls edge: file_a → file_b.process_data

# file_b.py
def process_data(data):            # Definition in file_b
    return transform(data)
```

Astera creates:
- `Contains` edge: file_b → process_data
- `Imports` edge: file_a → file_b
- `Calls` edge: file_a → process_data (resolved in Step 5)

## Step 5: Reference Resolution

**What happens**: Astera figures out what each identifier actually refers to by matching references to their definitions.

**The problem**: After extraction, you have nodes like `Variable("x")` and call sites like `x + 1`. But *which* `x`?

**Resolution steps**:
1. **Build definition map**: Scan all nodes, create `name → node_id` mappings
2. **Walk references**: For each identifier in call sites / variable uses
3. **Match by name + scope**: Find the best matching definition
4. **Create `References` edge**: Link reference → definition
5. **Detect broken refs**: If no definition found, record as broken reference

**Example**:
```rust
let x = 5;           // Definition: Variable("x") at line 1
let y = x + 1;       // Reference to x → resolved to line 1
println!("{}", y);   // Reference to y → resolved to line 2
```

**Challenges Astera handles**:

| Challenge | Example | Astera's Approach |
|-----------|---------|-------------------|
| Scope | `x` in function A vs function B | Heuristic scope resolution |
| Imports | `parse()` imported from another file | Follow import edges |
| Methods | `self.query()` | Resolve `self` to owning class |
| Dynamic dispatch | `plugin.run()` | Record as unresolved (best effort) |
| Aliases | `use std::io as io` | Track alias → original mapping |

**Astera's approach**: Heuristic, not perfect. Works well for ~90% of references. Full type-resolution would be NP-hard for dynamic languages — Astera trades completeness for speed.

```rust
// Before resolution:
// Edge { source: main, target: "println", kind: Calls }

// After resolution:
// Edge { source: main, target: println_builtin_id, kind: Calls }
// — OR if println is from a custom module:
// Edge { source: main, target: custom_println_id, kind: Calls }
```

**Broken references** — when resolution fails:
```
BrokenRef { kind: UnresolvedCall, name: "undefined_func", file: "main.rs", line: 42 }
BrokenRef { kind: UnresolvedImport, name: "nonexistent_module", file: "app.py", line: 3 }
```

These show up in the BrokenRefs panel in the web UI and via `astera query broken-refs`.

## Step 6: Storage

**What happens**: Everything is saved to a SQLite database with FTS5 full-text search support.

**The database** (`.astera/index.db`):

| Table | Rows (example) | Description |
|-------|----------------|-------------|
| `files` | 1,247 | One row per source file |
| `nodes` | 8,432 | One row per symbol |
| `edges` | 12,891 | One row per relationship |
| `broken_refs` | 47 | Unresolved references |
| `metrics` | 8,432 | Complexity/coupling scores |

**Why SQLite**: Zero config, single file, fast queries, portable (copy `index.db` to another machine), supports FTS5 for full-text search.

**Storage implementation**:
```rust
// Batch insert (fast — single transaction)
let tx = conn.transaction()?;
tx.execute_batch("
    INSERT INTO files (relative_path, language, hash, line_count, size)
    VALUES ('src/main.rs', 'rust', 'a1b2c3...', 42, 1024);
    -- ... 1,246 more rows ...
")?;
tx.commit()?;
```

**Query examples**:
```sql
-- "What does main() call?"
SELECT target_id FROM edges
WHERE source_id = (SELECT id FROM nodes WHERE name = 'main')
AND kind = 'Calls';
-- Returns: [parse_id, process_id]

-- "Find all functions with complexity > 10"
SELECT n.name, n.file_id, m.cyclomatic_complexity
FROM nodes n
JOIN metrics m ON n.id = m.node_id
WHERE n.kind = 'Function'
AND m.cyclomatic_complexity > 10;

-- "Full-text search for 'database'"
SELECT * FROM nodes_fts WHERE name MATCH 'database*';
```

## Step 7: Querying

**What happens**: You ask questions, Astera answers from the pre-built database. Queries are fast because all the heavy computation happened during indexing.

**Via CLI**:
```bash
astera query symbols                         # List all symbols
astera query symbols --kind Function         # Only functions
astera query search "parse"                  # Search for symbols named "parse"
astera query edges --from main --kind Calls  # What main() calls
astera query broken-refs                     # Unresolved references
astera stats                                 # Summary statistics
```

**Via REST API**:
```bash
# Get all functions
curl http://localhost:3000/api/symbols?kind=Function

# Get call graph for a function
curl http://localhost:3000/api/graph/subtree/123

# Get broken references
curl http://localhost:3000/api/broken-refs?kind=UnresolvedCall

# Search symbols
curl http://localhost:3000/api/search?q=database

# Get metrics for a file
curl http://localhost:3000/api/metrics?file_id=5
```

**Via Web UI**: Open `http://localhost:3000` in your browser:
- Interactive 2D graph — click nodes to explore
- Sidebar panels for symbols, files, metrics, broken refs
- Command palette (Ctrl+K) for quick search
- Impact analysis panel

**Via WebSocket** (live updates during `astera watch`):
```javascript
// Frontend connects to WebSocket
const ws = new WebSocket('ws://localhost:3000/ws');
ws.onmessage = (event) => {
    const { type, data } = JSON.parse(event.data);
    // type: "file_changed", "reindex_complete", etc.
    // data: { file: "src/main.rs", changes: [...] }
};
```

## Performance

| Metric | Target | Typical (1K LOC) | Typical (100K LOC) |
|--------|--------|-------------------|---------------------|
| Index speed | >100K LOC/sec | 200K LOC/sec | 150K LOC/sec |
| Memory usage | <2GB for 1M LOC | 15MB | 500MB |
| Query latency | <50ms | <5ms | <10ms |
| Storage size | <5× source size | 2× source | 3× source |
| Index time | — | ~200ms | ~2–4s |

**Why it's fast**:
- **Parallel parsing**: Rayon thread pool parses files simultaneously
- **SQLite batching**: Single transaction for all inserts
- **FTS5 triggers**: Full-text index auto-maintained on insert
- **In-memory during index**: No disk I/O until final commit

## Key Terms

| Term | Meaning |
|------|---------|
| **Discovery** | Finding source files on disk via filesystem walk |
| **Parsing** | Converting source code to a Concrete Syntax Tree (CST) |
| **Extraction** | Walking the CST to pull out symbols (nodes) and relationships (edges) |
| **Resolution** | Matching identifier references to their definitions |
| **Storage** | Persisting everything to SQLite with FTS5 |
| **Querying** | Asking questions about the indexed code via CLI, API, or UI |
| **Incremental** | Updating only changed parts (future feature) |
| **Full re-index** | Re-analyzing everything from scratch |
| **Broken reference** | An identifier that couldn't be resolved to any definition |
| **Code Property Graph** | The combined graph of symbols, relationships, and metrics |
