# Crate Dependency Graph

## What Is a Dependency?

When one crate uses functions or types from another crate, it "depends on" it. You can't use `astera-parser` without `astera-core` because the parser needs types like `NodeKind`, `EdgeKind`, and `File` that are defined in core.

In Rust, dependencies are declared in `Cargo.toml`:
```toml
[dependencies]
astera-core = { path = "../astera-core" }
```

This means when you `use astera_core::NodeKind` in your crate, Cargo ensures `astera-core` compiles first and links into your binary.

## Astera's Dependency Graph

Here's the complete dependency graph of all 12 crates in the Astera workspace, from foundation to binary:

```mermaid
graph BT
    subgraph Layer5["Layer 5: Binary"]
        AST["📦 astera<br/>(binary entry point)"]
    end

    subgraph Layer4["Layer 4: Delivery"]
        API["📦 astera-api<br/>HTTP + WebSocket"]
        CLI["📦 astera-cli<br/>CLI parsing (clap)"]
        EXP["📦 astera-export<br/>JSON/CSV/DOT export"]
        WATCH["📦 astera-watcher<br/>File watching"]
        PLUG["📦 astera-plugins<br/>Plugin system"]
    end

    subgraph Layer3["Layer 3: Analysis"]
        RES["📦 astera-resolver<br/>Reference resolution"]
        GRAPH["📦 astera-graph<br/>Graph traversal"]
        MET["📦 astera-metrics<br/>Complexity metrics"]
    end

    subgraph Layer2["Layer 2: Infrastructure"]
        PARS["📦 astera-parser<br/>Tree-sitter parsing"]
        STOR["📦 astera-storage<br/>SQLite + FTS5"]
        DISC["📦 astera-discovery<br/>Filesystem walk"]
    end

    subgraph Layer1["Layer 1: Foundation"]
        CORE["📦 astera-core<br/>Shared types"]
    end

    %% Binary depends on delivery layer
    AST --> API
    AST --> CLI
    AST --> EXP
    AST --> WATCH
    AST --> PLUG
    AST --> RES
    AST --> MET

    %% Delivery layer dependencies
    API --> STOR
    API --> CORE
    API --> GRAPH
    CLI --> CORE
    EXP --> STOR
    EXP --> CORE
    WATCH --> STOR
    WATCH --> CORE
    WATCH --> DISC
    PLUG --> CORE

    %% Analysis layer dependencies
    RES --> CORE
    RES --> PARS
    GRAPH --> CORE
    MET --> CORE
    MET --> STOR

    %% Infrastructure layer dependencies
    PARS --> CORE
    PARS --> DISC
    STOR --> CORE
    DISC --> CORE

    style Layer1 fill:#1B5E20,color:#fff
    style Layer2 fill:#0D47A1,color:#fff
    style Layer3 fill:#E65100,color:#fff
    style Layer4 fill:#4A148C,color:#fff
    style Layer5 fill:#B71C1C,color:#fff
    style CORE fill:#81C784,color:#000
    style DISC fill:#64B5F6,color:#000
    style PARS fill:#64B5F6,color:#000
    style STOR fill:#64B5F6,color:#000
    style RES fill:#FFB74D,color:#000
    style GRAPH fill:#FFB74D,color:#000
    style MET fill:#FFB74D,color:#000
    style API fill:#CE93D8,color:#000
    style CLI fill:#CE93D8,color:#000
    style EXP fill:#CE93D8,color:#000
    style WATCH fill:#CE93D8,color:#000
    style PLUG fill:#CE93D8,color:#000
    style AST fill:#EF9A9A,color:#000
```

### Color Legend
| Color | Layer | Purpose |
|-------|-------|---------|
| 🟢 Green | Layer 1: Foundation | Shared types — no dependencies |
| 🔵 Blue | Layer 2: Infrastructure | Basic services (storage, discovery, parsing) |
| 🟠 Orange | Layer 3: Analysis | Business logic (resolution, metrics, graphs) |
| 🟣 Purple | Layer 4: Delivery | User-facing interfaces (API, CLI, export) |
| 🔴 Red | Layer 5: Binary | Ties everything together |

## Layered View (Topological Order)

This shows the strict build order — each layer must compile before the one above it:

```mermaid
graph TD
    subgraph L1["🟢 Layer 1: Foundation"]
        CORE["astera-core"]
    end

    subgraph L2["🔵 Layer 2: Infrastructure"]
        DISC["astera-discovery"]
        STOR["astera-storage"]
        PARS["astera-parser"]
    end

    subgraph L3["🟠 Layer 3: Analysis"]
        RES["astera-resolver"]
        GRAPH["astera-graph"]
        MET["astera-metrics"]
    end

    subgraph L4["🟣 Layer 4: Delivery"]
        API["astera-api"]
        CLI["astera-cli"]
        EXP["astera-export"]
        WATCH["astera-watcher"]
        PLUG["astera-plugins"]
    end

    subgraph L5["🔴 Layer 5: Binary"]
        BIN["astera"]
    end

    CORE --> DISC
    CORE --> STOR
    CORE --> PARS

    DISC --> PARS
    CORE --> RES
    PARS --> RES
    CORE --> GRAPH
    CORE --> MET
    STOR --> MET

    STOR --> API
    CORE --> API
    GRAPH --> API
    CORE --> CLI
    STOR --> EXP
    CORE --> EXP
    STOR --> WATCH
    CORE --> WATCH
    DISC --> WATCH
    CORE --> PLUG
    CORE --> RES
    CORE --> MET

    API --> BIN
    CLI --> BIN
    EXP --> BIN
    WATCH --> BIN
    PLUG --> BIN
    RES --> BIN
    MET --> BIN

    style L1 fill:#E8F5E9,stroke:#1B5E20
    style L2 fill:#E3F2FD,stroke:#0D47A1
    style L3 fill:#FFF3E0,stroke:#E65100
    style L4 fill:#F3E5F5,stroke:#4A148C
    style L5 fill:#FFEBEE,stroke:#B71C1C
```

## Layer 1: Foundation

### astera-core

**Depends on**: Nothing (it's the base)

**Depended on by**: Every other crate (11 dependents)

**What it provides**: Types and configuration that every other crate needs:

```rust
// Core types — used everywhere
pub enum NodeKind {
    Function, Method, Class, Struct, Interface, Enum,
    Variable, Field, Import, Module, Trait, TypeAlias,
}

pub enum EdgeKind {
    Contains, Calls, References, Imports, DependsOn,
    Implements, Extends, Overrides, UsesType,
}

pub struct Node { /* id, kind, name, file_id, span, ... */ }
pub struct Edge { /* source, target, kind, metadata, ... */ }
pub struct File { /* id, path, language, hash, size, ... */ }

// Configuration types
pub struct Config { /* project-level settings */ }
pub struct WorkspaceConfig { /* multi-project workspace */ }
pub struct ArchitectureRule { /* naming constraints */ }
```

**Why separate**: If you change a type definition, only crates that use that type need to recompile. If types were defined inside every crate, everything would recompile when any type changes.

## Layer 2: Infrastructure

### astera-discovery

**Depends on**: astera-core
**Depended on by**: astera-parser, astera-watcher
**What it does**: Walks the filesystem, finds source files, respects `.gitignore`
**Why separate**: File discovery is independent of parsing. You might want to list files without parsing them (e.g., `astera workspace stats`).

### astera-storage

**Depends on**: astera-core
**Depended on by**: astera-api, astera-export, astera-metrics, astera-watcher, astera-resolver (5 dependents — the most depended-on after core)
**What it does**: SQLite database operations — schema creation, CRUD, FTS5, broken_refs table
**Why separate**: Storage is used by many crates. Centralizing it avoids circular dependencies and keeps SQL in one place.

### astera-parser

**Depends on**: astera-core, astera-discovery
**Depended on by**: astera-resolver
**What it does**: Tree-sitter parsing, symbol extraction for all 8 languages
**Why separate**: Parsing is CPU-intensive and language-specific. Isolation means you can test parsers independently and swap tree-sitter versions without affecting storage or resolution.

## Layer 3: Analysis

### astera-resolver

**Depends on**: astera-core, astera-parser
**Depended on by**: astera (binary)
**What it does**: Reference resolution — matches identifiers to definitions, detects broken references
**Why separate**: Resolution depends on parsed output. Keeping it separate means you can improve resolution heuristics without touching the parser.

### astera-graph

**Depends on**: astera-core
**Depended on by**: astera-api
**What it does**: Graph construction, traversal algorithms (BFS/DFS, subtree extraction, shortest path)
**Why separate**: Graph algorithms are pure logic — they don't need storage or parsing. You can test them with mock data.

### astera-metrics

**Depends on**: astera-core, astera-storage
**Depended on by**: astera (binary)
**What it does**: Cyclomatic complexity, coupling (fan-in/fan-out), importance scoring, Tarjan's SCC for cycle detection
**Why separate**: Metrics computation is independent of resolution and graph traversal. Could be swapped with a different metrics engine.

## Layer 4: Delivery

### astera-api

**Depends on**: astera-storage, astera-core, astera-graph
**Depended on by**: astera (binary)
**What it does**: Axum HTTP server with 17 REST endpoints + WebSocket for live updates + embedded frontend serving
**Why separate**: The API is a delivery mechanism. You could have CLI, TUI, or GUI without changing core logic.

### astera-cli

**Depends on**: astera-core (and transitively everything through the binary)
**Depended on by**: astera (binary)
**What it does**: Command-line argument parsing via clap — `astera index`, `astera query`, `astera watch`, etc.
**Why separate**: CLI parsing is a concern separate from business logic.

### astera-export

**Depends on**: astera-storage, astera-core
**Depended on by**: astera (binary)
**What it does**: Export the code graph to JSON, CSV, or DOT (Graphviz) formats
**Why separate**: Export is optional — you might build a system that doesn't need it.

### astera-watcher

**Depends on**: astera-storage, astera-core, astera-discovery
**Depended on by**: astera (binary)
**What it does**: Filesystem watching via the `notify` crate, triggers re-indexing on file changes, deletion detection
**Why separate**: Watching is a long-running process with different lifecycle than one-shot indexing.

### astera-plugins

**Depends on**: astera-core
**Depended on by**: astera (binary)
**What it does**: Plugin system — trait definitions, registry, native/WASM loading, built-in pattern checker
**Why separate**: Plugins are optional and experimental. Keeping them isolated means they can't break core functionality.

## Layer 5: Binary

### astera (the binary)

**Depends on**: Everything (all 11 library crates)
**What it does**: The single entry point — ties all crates together, provides CLI commands, launches the API server
**Why**: The binary is the final product. It imports all crates and wires them together with configuration.

```rust
// crates/astera/src/main.rs (simplified)
fn main() -> anyhow::Result<()> {
    let args = astera_cli::parse_args();      // astera-cli
    let config = astera_core::load_config();  // astera-core

    match args.command {
        Command::Index => {
            let files = astera_discovery::discover(&config.root);  // astera-discovery
            let parsed = astera_parser::parse_files(&files);       // astera-parser
            let resolved = astera_resolver::resolve(&parsed);      // astera-resolver
            let metrics = astera_metrics::compute(&resolved);      // astera-metrics
            astera_storage::save(&resolved, &metrics);             // astera-storage
        }
        Command::Serve => {
            astera_api::start_server(&config);  // astera-api
        }
        Command::Watch => {
            astera_watcher::watch(&config);     // astera-watcher
        }
        Command::Export { format } => {
            astera_export::export(&config, format);  // astera-export
        }
    }
    Ok(())
}
```

## Compilation Impact: What Recompiles When You Change Each Crate?

This is critical for development speed. Changing a low-level crate recompiles everything above it.

```mermaid
graph TD
    subgraph Changed["🔴 Change Made"]
        CORE["astera-core"]
    end

    subgraph Recompiles["🟡 Recompiles (11 crates)"]
        DISC["astera-discovery"]
        STOR["astera-storage"]
        PARS["astera-parser"]
        RES["astera-resolver"]
        GRAPH["astera-graph"]
        MET["astera-metrics"]
        API["astera-api"]
        CLI["astera-cli"]
        EXP["astera-export"]
        WATCH["astera-watcher"]
        PLUG["astera-plugins"]
        BIN["astera binary"]
    end

    CORE -->|"cascade"| DISC
    CORE -->|"cascade"| STOR
    DISC -->|"cascade"| PARS
    STOR -->|"cascade"| MET
    PARS -->|"cascade"| RES
    STOR -->|"cascade"| API
    STOR -->|"cascade"| EXP
    STOR -->|"cascade"| WATCH
    DISC -->|"cascade"| WATCH

    style Changed fill:#f44336,color:#fff
    style Recompiles fill:#FFF9C4,color:#000
```

### Recompilation Impact Table

| If you change... | Recompiles | Time estimate | Notes |
|-------------------|-----------|---------------|-------|
| `astera-core` | **Everything** (11 crates + binary) | 30–60s | ⚠️ Avoid if possible |
| `astera-storage` | storage + API + export + watcher + metrics + binary | 20–40s | High impact — many dependents |
| `astera-discovery` | discovery + parser + watcher + binary | 15–25s | Medium impact |
| `astera-parser` | parser + resolver + binary | 10–20s | Moderate — only resolver depends on it |
| `astera-resolver` | resolver + binary | 5–10s | Low impact — only binary |
| `astera-graph` | graph + API + binary | 5–10s | Low impact |
| `astera-metrics` | metrics + binary | 5–10s | Low impact |
| `astera-api` | api + binary | 3–5s | Minimal — only binary |
| `astera-cli` | cli + binary | 2–5s | Minimal |
| `astera-export` | export + binary | 2–5s | Minimal |
| `astera-watcher` | watcher + binary | 3–5s | Minimal |
| `astera-plugins` | plugins + binary | 2–5s | Minimal |

**Key insight**: Changes to delivery-layer crates (API, CLI, export, watcher, plugins) are cheap — they only recompile themselves + the binary. Changes to core are expensive — they cascade through everything.

## "Which Crate Should I Modify?" Decision Guide

Not sure where a new feature belongs? Follow this flowchart:

```mermaid
flowchart TD
    START["I need to add/fix something"] --> Q1{"Is it a shared type,<br/>enum, or config?"}
    Q1 -->|"Yes"| CORE["→ astera-core"]
    Q1 -->|"No"| Q2{"Is it about finding<br/>files on disk?"}

    Q2 -->|"Yes"| DISC["→ astera-discovery"]
    Q2 -->|"No"| Q3{"Is it about reading/<br/>writing the database?"}

    Q3 -->|"Yes"| STOR["→ astera-storage"]
    Q3 -->|"No"| Q4{"Is it about parsing<br/>source code?"}

    Q4 -->|"Yes"| PARS["→ astera-parser"]
    Q4 -->|"No"| Q5{"Is it about resolving<br/>references?"}

    Q5 -->|"Yes"| RES["→ astera-resolver"]
    Q5 -->|"No"| Q6{"Is it about graph<br/>traversal or algorithms?"}

    Q6 -->|"Yes"| GRAPH["→ astera-graph"]
    Q6 -->|"No"| Q7{"Is it about complexity,<br/>coupling, or scoring?"}

    Q7 -->|"Yes"| MET["→ astera-metrics"]
    Q7 -->|"No"| Q8{"Is it about the HTTP<br/>server or API endpoints?"}

    Q8 -->|"Yes"| API["→ astera-api"]
    Q8 -->|"No"| Q9{"Is it about CLI<br/>commands or args?"}

    Q9 -->|"Yes"| CLI["→ astera-cli"]
    Q9 -->|"No"| Q10{"Is it about export<br/>to files?"}

    Q10 -->|"Yes"| EXP["→ astera-export"]
    Q10 -->|"No"| Q11{"Is it about file<br/>watching?"}

    Q11 -->|"Yes"| WATCH["→ astera-watcher"]
    Q11 -->|"No"| Q12{"Is it a plugin<br/>feature?"}

    Q12 -->|"Yes"| PLUG["→ astera-plugins"]
    Q12 -->|"No"| BIN["→ astera (binary)<br/>Wire it together"]

    style CORE fill:#81C784,color:#000
    style DISC fill:#64B5F6,color:#000
    style STOR fill:#64B5F6,color:#000
    style PARS fill:#64B5F6,color:#000
    style RES fill:#FFB74D,color:#000
    style GRAPH fill:#FFB74D,color:#000
    style MET fill:#FFB74D,color:#000
    style API fill:#CE93D8,color:#000
    style CLI fill:#CE93D8,color:#000
    style EXP fill:#CE93D8,color:#000
    style WATCH fill:#CE93D8,color:#000
    style PLUG fill:#CE93D8,color:#000
    style BIN fill:#EF9A9A,color:#000
```

### Quick Reference

| Want to change... | Modify | Don't touch |
|-------------------|--------|-------------|
| Add a new `NodeKind` variant | `astera-core` | Everything else will pick it up |
| Add support for a new language | `astera-parser` | Discovery auto-detects by extension |
| Fix a broken reference detection | `astera-resolver` | Parser output stays the same |
| Add a new REST endpoint | `astera-api` | Core types, storage, etc. |
| Add a new CLI command | `astera-cli` + `astera` binary | Other crates |
| Add a new metric type | `astera-metrics` | Storage handles it generically |
| Add a new export format | `astera-export` | Storage, core, etc. |
| Add a plugin type | `astera-plugins` + `astera-core` (for traits) | Most other crates |

## Why This Layering Matters

1. **Compilation speed**: Changing `astera-core` recompiles everything (~60s). Changing `astera-api` only recompiles api + binary (~5s). That's a 12× difference in iteration time.

2. **Testability**: You can test `astera-parser` without `astera-storage`. You can test `astera-graph` without `astera-api`. Each crate has focused test suites.

3. **Reusability**: `astera-parser` could be used by other projects that need tree-sitter parsing but don't need the full Astera stack. `astera-storage` could be extracted as a standalone SQLite abstraction.

4. **Clarity**: Each crate has exactly one job. When the query API is slow, you look in `astera-api`. When symbols are missing, you look in `astera-parser`. No guessing.

5. **Parallel development**: Two developers can work on `astera-api` and `astera-metrics` simultaneously without conflicts — they're in separate crates.

## Key Terms

| Term | Meaning |
|------|---------|
| **Dependency** | One crate uses another crate's code (declared in Cargo.toml) |
| **Dependent** | A crate that uses your crate's code (reverse dependency) |
| **Foundation layer** | Crates with no dependencies — the base of everything |
| **Infrastructure layer** | Basic services (storage, discovery) used by analysis and delivery |
| **Analysis layer** | Business logic (parsing, resolution, metrics) |
| **Delivery layer** | User-facing interfaces (API, CLI, export) |
| **Binary crate** | Produces an executable program — the final product |
| **Library crate** | Produces code other crates can import |
| **Workspace** | A Cargo group of crates that share a `Cargo.lock` and build together |
| **Cascade recompilation** | When changing a low-level crate forces recompilation of all dependents |
