# What Are Crates? (Rust's Package System)

## From Functions to Libraries to Crates

### Step 1: A Single File

You write code in files. A simple Rust program is one file:

```rust
// main.rs
fn main() {
    println!("Hello!");
}
```

### Step 2: Multiple Files

As programs grow, you split code across files:

```rust
// math.rs
pub fn add(a: i32, b: i32) -> i32 { a + b }

// main.rs
mod math;  // "I want to use the math file"
fn main() {
    let result = math::add(5, 3);  // 8
}
```

### Step 3: Libraries (Crates)

When code is useful to OTHER projects, you package it as a **crate** (Rust's term for a library). A crate is a package that other people can download and use.

Think of it like this:
- **Function** → does one small thing (like a single recipe step)
- **Module** → groups related functions in one project (like a chapter of a cookbook)
- **Crate** → a package anyone can use in their project (like a whole published cookbook)

### What Is Cargo?

**Cargo** is Rust's package manager and build tool. It does everything:

| Task | Cargo Command |
|------|---------------|
| Create a new project | `cargo new my-project` |
| Build the project | `cargo build` |
| Run the project | `cargo run` |
| Run tests | `cargo test` |
| Check for warnings | `cargo clippy` |
| Format code | `cargo fmt` |
| Add a dependency | `cargo add serde` |
| Build benchmarks | `cargo bench` |

### What Is Cargo.toml?

Every Rust project has a `Cargo.toml` file — its manifest:

```toml
[package]
name = "astera"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["rt-multi-thread"] }
```

- `[package]` — metadata about YOUR project
- `[dependencies]` — other crates YOUR project needs
- When you run `cargo build`, Cargo downloads all dependencies, compiles them, and links them together

### What Is a Workspace?

A **Cargo workspace** is multiple crates in one repository, sharing one root `Cargo.toml` and — critically — **sharing the same dependency versions**.

```toml
# Root Cargo.toml
[workspace]
members = [
    "crates/astera-core",
    "crates/astera-parser",
    "crates/astera-api",
    # ... etc
]

# Workspace-level: one version of each dependency shared by ALL members
[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
anyhow = "1"
rusqlite = { version = "0.31", features = ["bundled"] }
tree-sitter = "0.25"
```

Then each crate references these shared versions instead of specifying its own:

```toml
# crates/astera-parser/Cargo.toml
[package]
name = "astera-parser"

[dependencies]
astera-core = { path = "../astera-core" }  # Local dependency
serde.workspace = true                       # Uses workspace version
anyhow.workspace = true                      # Uses workspace version
tree-sitter.workspace = true                 # Uses workspace version
```

**Why this matters:** Without a workspace, crate A might use `serde 1.0.150` and crate B might use `serde 1.0.180`. When they're linked together, Cargo has to compile two different versions — wasting time and causing confusion. A workspace ensures everyone uses exactly one version of each dependency.

**Why use a workspace?** Astera is split into 12 crates because:
1. **Separation of concerns** — each crate has one job
2. **Compilation speed** — only recompile what changed
3. **Testability** — test each crate independently
4. **Reusability** — other projects could use `astera-parser` alone

### Astera's Crate Structure

```mermaid
graph TD
    subgraph "🖥️ astera (Binary Crate)"
        B["astera\nCLI entry point\nCommand routing"]
    end

    subgraph "📚 Library Crates"
        CORE["astera-core\nShared types, config\nNodeKind, EdgeKind"]
        DISC["astera-discovery\nFilesystem walk\nLanguage detection"]
        PARS["astera-parser\nTree-sitter parsing\nSymbol extraction"]
        RESOLV["astera-resolver\nReference resolution\nBroken ref detection"]
        STOR["astera-storage\nSQLite + FTS5\nCRUD operations"]
        METR["astera-metrics\nComplexity scoring\nCoupling analysis"]
        IMPACT["astera-impact\nBFS impact analysis\nCycle detection"]
        API["astera-api\nAxum HTTP server\nWebSocket + REST"]
        PLUGIN["astera-plugins\nPlugin trait + registry\nNative/WASM loading"]
        EXPORT["astera-export\nJSON/CSV/DOT export\nGit diff analysis"]
        WATCH["astera-watcher\nFile watching\nDeletion detection"]
    end

    B --> API
    B --> CORE
    API --> STOR
    API --> PLUGIN
    PARS --> CORE
    DISC --> CORE
    RESOLV --> CORE
    RESOLV --> STOR
    METR --> CORE
    METR --> STOR
    IMPACT --> CORE
    IMPACT --> STOR
    PLUGIN --> CORE
    EXPORT --> STOR
    WATCH --> DISC
    STOR --> CORE

    style B fill:#ffcdd2,stroke:#e53935,color:#000
    style CORE fill:#c8e6c9,stroke:#43a047,color:#000
    style DISC fill:#bbdefb,stroke:#1e88e5,color:#000
    style PARS fill:#d1c4e9,stroke:#7e57c2,color:#000
    style RESOLV fill:#ffe0b2,stroke:#fb8c00,color:#000
    style STOR fill:#b2dfdb,stroke:#00897b,color:#000
    style METR fill:#f8bbd0,stroke:#d81b60,color:#000
    style IMPACT fill:#c5cae9,stroke:#5c6bc0,color:#000
    style API fill:#fff9c4,stroke:#f9a825,color:#000
    style PLUGIN fill:#d7ccc8,stroke:#6d4c41,color:#000
    style EXPORT fill:#e0f7fa,stroke:#00acc1,color:#000
    style WATCH fill:#f0f4c3,stroke:#9e9d24,color:#000
```

### How the Crates Work Together

Think of crates like departments in a company:

- **astera-core** = Legal (defines the contracts/types everyone agrees on)
- **astera-discovery** = Mailroom (finds and delivers files)
- **astera-parser** = Analysts (reads and understands each file)
- **astera-resolver** = Librarian (tracks which references point where, finds broken links)
- **astera-storage** = Archive (stores structured data in SQLite)
- **astera-metrics** = Risk Assessment (scores complexity, coupling, importance)
- **astera-impact** = Business Continuity (what breaks if something changes?)
- **astera-api** = Receptionist (answers phone calls / HTTP requests)
- **astera-plugins** = Innovation Lab (extensible tool system)
- **astera-export** = Reporting (produces JSON, CSV, graph exports)
- **astera-watcher** = Security Monitor (watches for file changes in real time)
- **astera** = CEO's office (tells everyone what to do)

### Data Flow Through the Crates

When you run `astera index`, data flows through the crates like an assembly line:

```mermaid
flowchart LR
    FS["🗄️ Filesystem"] --> DISC["astera-discovery\nFind & classify files"]
    DISC --> PARS["astera-parser\nParse into symbols"]
    PARS --> RESOLV["astera-resolver\nResolve references"]
    RESOLV --> METR["astera-metrics\nCompute metrics"]
    METR --> IMPACT["astera-impact\nAnalyze impact"]
    IMPACT --> STOR["astera-storage\nSave to SQLite"]

    style FS fill:#e0e0e0,stroke:#616161,color:#000
    style DISC fill:#bbdefb,stroke:#1e88e5,color:#000
    style PARS fill:#d1c4e9,stroke:#7e57c2,color:#000
    style RESOLV fill:#ffe0b2,stroke:#fb8c00,color:#000
    style METR fill:#f8bbd0,stroke:#d81b60,color:#000
    style IMPACT fill:#c5cae9,stroke:#5c6bc0,color:#000
    style STOR fill:#b2dfdb,stroke:#00897b,color:#000
```

Each crate receives data from the previous one, does its specific job, and passes the result forward. This is why splitting into crates works so well — each step is independent and testable.

## Key Terms

| Term | Meaning |
|------|---------|
| **Crate** | A Rust package — either a library or a binary |
| **Cargo** | Rust's build tool and package manager |
| **Cargo.toml** | The manifest file that describes a project and its dependencies |
| **Workspace** | Multiple crates in one repository, sharing dependencies and a root Cargo.toml |
| **Workspace dependencies** | Shared dependency versions defined once in the root Cargo.toml |
| **Dependency** | A crate your project uses (downloaded by Cargo) |
| **Binary crate** | A crate that produces an executable program |
| **Library crate** | A crate that produces code other crates can use |
| **`pub`** | Keyword making something visible to other crates |
