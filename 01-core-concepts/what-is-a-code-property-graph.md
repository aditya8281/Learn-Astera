# What Is a Code Property Graph (CPG)?

## The Big Idea

Imagine you have a large codebase with thousands of files. How do you understand how everything connects? A **Code Property Graph** is a single, unified data structure that combines three traditional code analysis views into one graph:

1. **Abstract Syntax Tree (AST)** — the structure of the code (what is nested inside what)
2. **Control Flow Graph (CFG)** — how execution flows (which code runs after which)
3. **Data Flow Graph (DFG)** — how data moves (where variables are defined and used)

A CPG merges these into one graph where:
- **Nodes** represent code elements: files, functions, classes, variables, imports, etc.
- **Edges** represent relationships: calls, contains, references, imports, inherits, etc.

## How AST, CFG, and DFG Merge into a CPG

The power of a CPG comes from combining these three views. Each view captures a different aspect of what code does:

```mermaid
flowchart TB
    subgraph AST2["AST: Structure"]
        A1["fn main()"]
        A2["let x = 5"]
        A3["if x > 0"]
        A4["println!(x)"]
        A1 --> A2
        A1 --> A3
        A3 --> A4
    end

    subgraph CFG2["CFG: Control Flow"]
        C1["Entry"] --> C2["x = 5"]
        C2 --> C3{"x > 0?"}
        C3 --> |"true"| C4["println!(x)"]
        C3 --> |"false"| C5["Exit"]
        C4 --> C5
    end

    subgraph DFG2["DFG: Data Flow"]
        D1["x defined: 5"] --> D2{"x > 0?"}
        D2 --> |"uses x"| D3["println!(x)"]
    end

    AST2 -- "structure" --> CPG2["🔗 Code Property Graph"]
    CFG2 -- "flow" --> CPG2
    DFG2 -- "data" --> CPG2

    style AST2 fill:#3498db,color:#fff,stroke:#2980b9,stroke-width:2px
    style CFG2 fill:#e67e22,color:#fff,stroke:#d35400,stroke-width:2px
    style DFG2 fill:#2ecc71,color:#fff,stroke:#27ae60,stroke-width:2px
    style CPG2 fill:#9b59b6,color:#fff,stroke:#8e44ad,stroke-width:3px
```

The CPG lets you ask questions that span all three views simultaneously — something none of the individual views can do alone.

## Why a CPG?

| Traditional Approach | CPG Approach |
|----------------------|--------------|
| Parse code into AST | Put AST nodes in graph |
| Analyze control flow separately | Add control flow edges |
| Analyze data flow separately | Add data flow edges |
| Cross-reference manually | Query the combined graph |
| Results are siloed | One query can traverse all relationships |

The power: you can ask questions that span all three views. For example:
- "Show me all functions called by this function, and what data flows into them."
- "Find all code affected by changing this variable."
- "What is the shortest path from this function to a security-sensitive API?"

## Astera's CPG Model

Astera's CPG is simpler than academic CPGs but covers the essential relationships:

### Node Types (What Exists)

| Node Kind | What It Represents | Example |
|-----------|-------------------|---------|
| `File` | A source file | `src/main.rs` |
| `Module` | A namespace/package | `mod parser` |
| `Function` | A function definition | `fn parse()` |
| `Class` | A class/struct | `struct Database` |
| `Method` | A method inside a class | `impl Database { fn query() }` |
| `Interface` | An interface/trait | `trait Plugin` |
| `Enum` | An enumeration | `enum NodeKind` |
| `Variable` | A variable declaration | `let count = 0` |
| `Import` | An import statement | `use crate::core::Node` |

### Edge Types (How They Connect)

| Edge Kind | What It Means | Example |
|-----------|---------------|---------|
| `Contains` | Parent → child nesting | File → Function |
| `Calls` | Function → function call | `main()` → `parse()` |
| `References` | Symbol → definition | Variable use → Variable definition |
| `Imports` | File → imported module | `main.rs` → `parser.rs` |
| `Inherits` | Class → parent class | `Dog` → `Animal` |
| `Implements` | Class → interface | `MyPlugin` → `Plugin` |

### The CPG Graph Structure

Here's how all these node and edge types come together in a single graph:

```mermaid
graph TB
    subgraph FILES["File Layer"]
        F1["📄 File: main.rs"]
        F2["📄 File: parser.rs"]
        F3["📄 File: utils.rs"]
    end

    subgraph CODE["Code Element Layer"]
        FN1["⚙️ Function: main"]
        FN2["⚙️ Function: parse"]
        FN3["⚙️ Function: process"]
        FN4["⚙️ Function: extract"]
        CL1["🏗️ Class: Database"]
        MD1["🔧 Method: query"]
        V1["📦 Variable: config"]
        I1["📥 Import: parser::parse"]
    end

    subgraph IMPL["Implementation Layer"]
        TR1["🔌 Interface: Plugin"]
        EN1["🏷️ Enum: LogLevel"]
    end

    F1 -- "contains" --> FN1
    F1 -- "contains" --> FN2
    F1 -- "contains" --> FN3
    F1 -- "contains" --> V1
    F1 -- "contains" --> I1
    F2 -- "contains" --> FN4
    FN1 -- "calls" --> FN2
    FN1 -- "calls" --> FN3
    FN2 -- "calls" --> FN4
    FN1 -- "uses" --> V1
    I1 -- "references" --> FN2
    CL1 -- "contains" --> MD1
    CL1 -- "implements" --> TR1
    FN2 -- "references" --> EN1

    style FILES fill:#d4edda,stroke:#28a745,stroke-width:2px
    style CODE fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style IMPL fill:#d1ecf1,stroke:#17a2b8,stroke-width:2px
    style F1 fill:#28a745,color:#fff
    style F2 fill:#28a745,color:#fff
    style F3 fill:#28a745,color:#fff
    style FN1 fill:#f39c12,color:#fff
    style FN2 fill:#f39c12,color:#fff
    style FN3 fill:#f39c12,color:#fff
    style FN4 fill:#f39c12,color:#fff
    style CL1 fill:#e74c3c,color:#fff
    style MD1 fill:#e74c3c,color:#fff
    style V1 fill:#9b59b6,color:#fff
    style I1 fill:#3498db,color:#fff
```

Notice how every relationship is a single edge type, and you can traverse from any node to any other node by following edges. This is what makes the CPG so powerful for queries.

## Real Example: Before and After

Let's see exactly what the CPG looks like for a concrete code snippet.

### Source Code

```rust
// src/main.rs
use crate::parser::parse;

fn main() {
    let ast = parse("code");
    process(ast);
}

fn process(data: &str) {
    println!("{}", data);
}
```

### The CPG (After Indexing)

```mermaid
graph TB
    subgraph NODES["CPG Nodes"]
        N1["📄 File: src/main.rs"]
        N2["⚙️ Function: main"]
        N3["⚙️ Function: process"]
        N4["⚙️ Function: parse (external)"]
        N5["📥 Import: crate::parser::parse"]
        N6["📦 Variable: ast"]
        N7["📦 Variable: data"]
    end

    subgraph EDGES["CPG Edges"]
        E1["contains"]
        E2["calls"]
        E3["uses"]
        E4["references"]
        E5["contains"]
    end

    N1 -- E1 --> N2
    N1 -- E1 --> N3
    N1 -- E5 --> N5
    N2 -- E2 --> N4
    N2 -- E2 --> N3
    N2 -- E3 --> N6
    N3 -- E5 --> N7
    N5 -- E4 --> N4

    style N1 fill:#28a745,color:#fff
    style N2 fill:#f39c12,color:#fff
    style N3 fill:#f39c12,color:#fff
    style N4 fill:#f39c12,color:#fff
    style N5 fill:#3498db,color:#fff
    style N6 fill:#9b59b6,color:#fff
    style N7 fill:#9b59b6,color:#fff
```

### What You Can Query From This Graph

| Query | Traversal |
|-------|-----------|
| "What does `main()` call?" | Follow outgoing `calls` edges from Function: main |
| "Who calls `process()`?" | Follow incoming `calls` edges to Function: process |
| "What files import `parse`?" | Follow incoming `references` edges from Import nodes |
| "What variables does `main` use?" | Follow outgoing `uses` edges from Function: main |
| "What's in `src/main.rs`?" | Follow outgoing `contains` edges from File: main.rs |

### Before/After Comparison

Without a CPG, you'd need to:
1. Open `src/main.rs` and read it manually
2. Search for `parse` across the codebase to find its definition
3. Search for all callers of `process` with grep
4. Manually build a mental model of the relationships

With a CPG, one query traverses all these relationships in milliseconds:
```rust
// Find all functions affected by changing process()
let impact = bfs_from("process", edge_kind: Calls, direction: Incoming);
// Returns: [main, test_main, api_handler, ...]
```

## How Astera Builds the CPG

The indexing pipeline:

```mermaid
flowchart TD
    S["📄 Source Code"]
    D["🔍 [1] Discovery<br/>Find all source files"]
    P["🌳 [2] Parsing<br/>Tree-sitter → CST per file"]
    E["⛏️ [3] Extraction<br/>Walk CST → nodes & edges"]
    R["🔗 [4] Resolution<br/>Connect references to definitions"]
    M["📊 [5] Metrics<br/>Complexity, coupling, importance"]
    B["🚨 [6] Broken Refs<br/>Detect unresolved references"]
    ST["💾 [7] Storage<br/>Save to SQLite + FTS5"]
    DB["🗄️ Queryable Database"]

    S --> D
    D --> P
    P --> E
    E --> R
    R --> M
    M --> B
    B --> ST
    ST --> DB

    style S fill:#3498db,color:#fff
    style D fill:#2ecc71,color:#fff
    style P fill:#9b59b6,color:#fff
    style E fill:#e67e22,color:#fff
    style R fill:#e74c3c,color:#fff
    style M fill:#f1c40f,color:#333
    style B fill:#e74c3c,color:#fff
    style ST fill:#95a5a6,color:#fff
    style DB fill:#2ecc71,color:#fff
```

Each step is handled by a different Astera crate:

| Stage | Crate | What It Does |
|-------|-------|-------------|
| **Discovery** | `astera-discovery` | Filesystem walk, gitignore support, language classification |
| **Parsing** | `astera-parser` | Tree-sitter integration, CST generation, symbol extraction |
| **Extraction** | `astera-parser` | Walk CST, create nodes and edges for each language |
| **Resolution** | `astera-resolver` | Connect variable uses to definitions, resolve imports |
| **Metrics** | `astera-metrics` | Cyclomatic complexity, coupling scores, importance ranking |
| **Broken Refs** | `astera-resolver` | Find edges that point to non-existent nodes |
| **Storage** | `astera-storage` | SQLite + FTS5 for fast queries and full-text search |

### Stage Details

**Stage 1 — Discovery:** Walks the filesystem starting from the project root. Respects `.gitignore`. Classifies each file by extension (`.rs` → Rust, `.py` → Python, etc.). Skips binary files, vendored directories, and build artifacts.

**Stage 2 — Parsing:** For each discovered file, creates a Tree-sitter parser with the appropriate language grammar. Produces a Concrete Syntax Tree. Tree-sitter's error tolerance means even files with syntax errors produce a (partial) tree.

**Stage 3 — Extraction:** The most complex step. Each language has its own extractor that knows how to walk the CST. Extracts function definitions, class definitions, variable declarations, imports, and function calls. Creates the initial set of nodes and edges.

**Stage 4 — Resolution:** The "connecting" step. When a variable is used in one function and defined in another, resolution creates a `References` edge between them. When a file imports a module, resolution traces the import to the actual file and creates a proper `Imports` edge.

**Stage 5 — Metrics:** Computes graph-wide properties. Cyclomatic complexity (how many paths through each function). Coupling (how tightly connected modules are). Importance (how central a node is — high in-degree + high out-degree = critical).

**Stage 6 — Broken Refs:** Identifies edges that point to nodes that don't exist. These represent broken references — imports that point to deleted files, calls to functions that were removed, etc.

**Stage 7 — Storage:** Saves everything to SQLite. Uses FTS5 (Full-Text Search) for name-based queries. The database is the query interface — the API and CLI both read from it.

## Why This Matters

With a CPG, you can answer questions like:
- "What functions does this function call?" (call graph)
- "What code would break if I change this function?" (impact analysis)
- "Are there circular dependencies?" (cycle detection)
- "What is the complexity of this module?" (metrics)
- "Which functions are never called?" (dead code detection)
- "What's the shortest path between these two functions?" (pathfinding)

These questions power Astera's web UI, API, and CLI queries. Without a CPG, each question would require a separate tool. With a CPG, one graph answers them all.

## The Three Views: What Each Captures

| View | Captures | Example Insight |
|------|----------|----------------|
| **AST** | Nesting, hierarchy, structure | `main()` contains `let ast = parse(...)` |
| **CFG** | Execution order, branching | If `x > 0` then go to A, else go to B |
| **DFG** | Variable definitions and uses | `x` is defined at line 3, used at lines 5 and 7 |
| **CPG** | All of the above, combined | "The variable `x` flows from line 3 through the if-branch to the function call at line 7" |

The CPG's power is **composability** — you can mix and match these views in a single query. Want to find all variables that flow into a function call through an error-handling branch? The CPG can express that as a single graph traversal.

## Key Terms

| Term | Meaning |
|------|---------|
| **Code Property Graph** | Unified graph combining AST, control flow, and data flow |
| **Node** | An element in the graph (file, function, variable, etc.) |
| **Edge** | A relationship between nodes (calls, contains, imports, etc.) |
| **AST** | Abstract Syntax Tree — the structural representation of code |
| **CFG** | Control Flow Graph — how execution flows through code |
| **DFG** | Data Flow Graph — how data moves through variables |
| **Call graph** | Graph of which functions call which |
| **Dependency graph** | Graph of which files/modules depend on which |
| **Containment** | Parent-child relationship in the code structure |
| **Resolution** | The process of connecting references to their definitions |
| **Metrics** | Computed properties like complexity, coupling, importance |
| **Broken reference** | An edge pointing to a non-existent node (e.g., deleted function) |
