# astera-core: The Foundation

## What It Does

**astera-core** defines the shared types and configuration that every other crate uses. It's the "dictionary" that everyone reads from.

Think of it like the contracts in a company — every department agrees on what "customer," "invoice," and "order" mean because they all read the same dictionary. In Astera, every crate (parser, storage, resolver, API, frontend) agrees on what a `Node`, `Edge`, `NodeKind`, and `EdgeKind` are because they all import from `astera-core`.

**Why does this matter?** In a large Rust workspace with 12+ crates, without a shared foundation you'd have to keep 12 separate definitions of "Function" in sync. One crate calls it `FnKind::Function`, another calls it `SymbolType::Func`, a third calls it `NodeType::Fn`. The moment you add a new symbol type (say, `Macro`), you have to update all 12 crates — and if one gets missed, you get confusing type mismatches at compile time.

With `astera-core`, there's exactly **one source of truth**. Change `NodeKind` once, and every crate sees the new variant. This is the same principle behind protobuf definitions, GraphQL schemas, or OpenAPI specs — shared contracts prevent drift.

## Architecture Overview

```mermaid
classDiagram
    class NodeKind {
        <<enum>>
        File
        Module
        Function
        Class
        Method
        Interface
        Enum
        Variable
        Field
        Parameter
        TypeAlias
        Import
        Macro
        Anonymous
    }

    class EdgeKind {
        <<enum>>
        Contains
        Calls
        References
        Defines
        Inherits
        Implements
        Overrides
        Imports
        Exports
        DependsOn
        Declares
        Next
    }

    class Node {
        +Option~i64~ id
        +NodeKind kind
        +String name
        +i64 file_id
        +SourceSpan span
        +Option~String~ doc_comment
        +Value properties
        +new(kind, name, file_id, span) Node
        +with_properties(props) Node
        +with_doc_comment(doc) Node
    }

    class Edge {
        +Option~i64~ id
        +i64 source_node_id
        +i64 target_node_id
        +EdgeKind kind
        +Option~i64~ file_id
        +Value properties
        +new(source, target, kind) Edge
    }

    class SourceSpan {
        +u32 start_line
        +u32 start_col
        +u32 end_line
        +u32 end_col
        +contains(line, col) bool
    }

    class AsteraConfig {
        +String repo_root
        +Vec~String~ exclude_patterns
        +Vec~String~ languages
        +Option~String~ db_path
        +Vec~RepoConfig~ repos
        +Vec~ArchitectureRule~ rules
    }

    class BrokenRefKind {
        <<enum>>
        UnresolvedCall
        DeadImport
        UnresolvedRef
    }

    class UnresolvedRef {
        +Option~i64~ id
        +i64 source_node_id
        +String ref_name
        +i64 file_id
        +u32 line
        +BrokenRefKind kind
        +Option~String~ target_name
    }

    class WorkspaceConfig {
        +String name
        +Vec~RepoConfig~ repos
        +Vec~ArchitectureRule~ rules
        +add_repo(repo)
        +remove_repo(path) bool
        +find_repo(name) Option
    }

    class RepoConfig {
        +String name
        +String path
        +Vec~String~ exclude_patterns
        +Vec~String~ languages
    }

    class ArchitectureRule {
        +String name
        +String description
        +String layer
        +Vec~String~ allowed_dependencies
        +Vec~String~ patterns
    }

    class FileInfo {
        +Option~i64~ id
        +String repo_root
        +String relative_path
        +String language
        +String hash
        +u64 size
        +u64 line_count
        +Option~String~ indexed_at
        +String last_modified
    }

    Node --> NodeKind : kind is
    Node --> SourceSpan : has span
    Edge --> EdgeKind : kind is
    UnresolvedRef --> BrokenRefKind : kind is
    AsteraConfig --> WorkspaceConfig : multi-repo
    WorkspaceConfig --> RepoConfig : contains
    WorkspaceConfig --> ArchitectureRule : validates
    AsteraConfig --> ArchitectureRule : validates
```

## How Core Types Flow Through the System

Every other crate depends on `astera-core`. Here's how types flow through the system:

```mermaid
flowchart TD
    CORE["📦 astera-core<br/><i>NodeKind, EdgeKind, Node,<br/>Edge, Config, BrokenRefKind</i>"]

    DISC["🔍 astera-discovery<br/><i>Uses FileInfo</i>"]
    PARS["🌲 astera-parser<br/><i>Uses Node, Edge,<br/>NodeKind, EdgeKind</i>"]
    RES["🔗 astera-resolver<br/><i>Uses Node, Edge,<br/>BrokenRefKind, UnresolvedRef</i>"]
    STORE["💾 astera-storage<br/><i>Stores/queries all core types</i>"]
    MET["📊 astera-metrics<br/><i>Uses Node, Edge for computation</i>"]
    IMPACT["💥 astera-impact<br/><i>Uses Node, Edge for BFS</i>"]
    API["🌐 astera-api<br/><i>Serves core types as JSON</i>"]
    PLUGIN["🔌 astera-plugins<br/><i>Uses Node, Edge in patterns</i>"]
    EXPORT["📤 astera-export<br/><i>Serializes core types</i>"]
    WATCH["👀 astera-watcher<br/><i>Triggers re-parse with core types</i>"]
    BINARY["⚙️ astera binary<br/><i>Orchestrates all crates</i>"]

    CORE --> DISC
    CORE --> PARS
    CORE --> RES
    CORE --> STORE
    CORE --> MET
    CORE --> IMPACT
    CORE --> API
    CORE --> PLUGIN
    CORE --> EXPORT
    CORE --> WATCH
    CORE --> BINARY

    DISC --> PARS
    PARS --> RES
    RES --> STORE
    STORE --> MET
    STORE --> IMPACT
    STORE --> API
    STORE --> EXPORT
    WATCH --> DISC
    WATCH --> PARS
    BINARY --> API
    BINARY --> WATCH
```

## What It Contains

### 1. Node Types (What Exists in Code)

```rust
pub enum NodeKind {
    File,          // A source file
    Module,        // A namespace/package
    Function,      // A function definition
    Class,         // A class/struct/trait
    Method,        // A method inside a class
    Interface,     // An interface/trait
    Enum,          // An enumeration
    Variable,      // A variable declaration
    Field,         // A struct/class field
    Parameter,     // A function parameter
    TypeAlias,     // A type alias
    Import,        // An import statement
    Macro,         // A macro/annotation
    Anonymous,     // A lambda/closure
}
```

**Why this matters**: When the parser finds a function, it creates a `Node` with `kind: NodeKind::Function`. When the API serves this node, it knows to display it as a function. When the frontend renders it, it shows a function icon. The `NodeKind` enum is the universal classification system — it travels from parser → storage → API → frontend unchanged.

Each variant has a `as_str()` method for converting to/from strings (needed for SQLite storage, since SQLite doesn't have enum types):

```rust
impl NodeKind {
    pub fn as_str(&self) -> &'static str {
        match self {
            NodeKind::Function => "Function",
            NodeKind::Class => "Class",
            // ...
        }
    }

    pub fn parse_from_str(s: &str) -> Option<Self> {
        match s {
            "Function" => Some(NodeKind::Function),
            "Class" => Some(NodeKind::Class),
            // ...
        }
    }
}
```

### 2. Edge Types (How Things Connect)

```rust
pub enum EdgeKind {
    Contains,    // Parent → child nesting
    Calls,       // Function → function call
    References,  // Symbol → definition
    Defines,     // Symbol → its definition site
    Imports,     // File → imported module
    DependsOn,   // File → file dependency
    Inherits,    // Class → parent class
    Implements,  // Class → interface
    Overrides,   // Method → overridden method
    Exports,     // Module → exported symbol
    Declares,    // Container → declared symbol
    Next,        // Sequential ordering
}
```

Edges are the "verbs" of the code graph. A `Calls` edge answers "who calls whom?", `Contains` answers "what's inside this file?", and `Inherits` answers "what does this class extend?"

### 3. The Node Struct

```rust
pub struct Node {
    pub id: Option<i64>,              // Database ID (set after storage)
    pub kind: NodeKind,               // What kind of symbol
    pub name: String,                 // The name (e.g., "main", "Database")
    pub file_id: i64,                 // Which file this is in
    pub span: SourceSpan,             // Start/end line and column
    pub doc_comment: Option<String>,  // Documentation comment (if any)
    pub properties: serde_json::Value, // Extra data (JSON bag)
}
```

The `properties` field is a JSON bag that holds language-specific data without needing new enum variants. For example:
- A function might have `{"return_type": "void", "is_async": true}`
- A class might have `{"superclass": "BaseModel", "is_abstract": false}`
- A variable might have `{"type_hint": "Vec<String>", "is_mutable": true}`

This extensibility means adding new metadata never requires changing the core schema.

### 4. The Edge Struct

```rust
pub struct Edge {
    pub id: Option<i64>,
    pub source_node_id: i64,       // From node
    pub target_node_id: i64,       // To node
    pub kind: EdgeKind,            // Relationship type
    pub file_id: Option<i64>,      // Optional: which file this edge is in
    pub properties: serde_json::Value,
}
```

The `file_id` on edges is optional because some edges (like cross-file imports) span multiple files.

### 5. The SourceSpan

```rust
pub struct SourceSpan {
    pub start_line: u32,
    pub start_col: u32,
    pub end_line: u32,
    pub end_col: u32,
}
```

Used by every node to record exactly where it lives in the source. This powers "click to jump to definition" in the frontend. The `contains()` method checks if a given line/column falls within the span — useful for "what symbol is at line 42?" queries.

### 6. Configuration

```rust
pub struct AsteraConfig {
    pub repo_root: String,               // Path to project root
    pub exclude_patterns: Vec<String>,   // Files/dirs to skip
    pub languages: Vec<String>,          // Languages to index
    pub db_path: Option<String>,         // Custom DB path
    pub repos: Vec<RepoConfig>,          // Multiple repos (workspace)
    pub rules: Vec<ArchitectureRule>,    // Architecture validation rules
}
```

The default config excludes common non-source directories:

```rust
impl Default for AsteraConfig {
    fn default() -> Self {
        AsteraConfig {
            exclude_patterns: vec![
                ".git".into(),
                "node_modules".into(),
                "target".into(),
                "build".into(),
                "dist".into(),
                ".astera".into(),
            ],
            languages: vec![
                "typescript".into(), "javascript".into(),
                "python".into(), "rust".into(),
                "go".into(), "c".into(),
                "cpp".into(), "java".into(),
            ],
            // ...
        }
    }
}
```

### 7. Workspace and Architecture Rules

```rust
pub struct WorkspaceConfig {
    pub name: String,
    pub repos: Vec<RepoConfig>,
    pub rules: Vec<ArchitectureRule>,
}

pub struct ArchitectureRule {
    pub name: String,
    pub description: String,
    pub layer: String,                           // e.g., "ui", "service"
    pub allowed_dependencies: Vec<String>,       // e.g., ["service", "core"]
    pub patterns: Vec<String>,                   // e.g., ["src/ui/**"]
}
```

Architecture rules enforce layering constraints like "the UI layer must not directly import from the storage layer." The `astera-impact` crate validates these rules against the actual dependency graph.

## Why Separate Crate?

**Without astera-core**: Every crate defines its own types. When you change `NodeKind`, you have to update 12 crates. This leads to "type drift" where one crate might define `Macro` but another hasn't heard of it yet.

**With astera-core**: All crates import from one place. When you change `NodeKind`, only `astera-core` recompiles, then every dependent crate recompiles too. This is Rust's "change propagation" — but it's centralized and controlled.

**Compilation trade-off**: Changing `astera-core` recompiles everything (the cost). But changing any other crate only recompiles that crate plus crates that directly depend on it (the benefit). Since `astera-core` changes rarely and other crates change frequently, this is the right trade-off.

## Key Types Summary

| Type | Purpose | Used By |
|------|---------|---------|
| `NodeKind` | Classifies symbols into 14 categories | Parser, Storage, API, Frontend |
| `EdgeKind` | Classifies 12 relationship types | Parser, Storage, API, Frontend |
| `Node` | A symbol in the code (name, location, kind) | Everything |
| `Edge` | A relationship between two symbols | Everything |
| `SourceSpan` | Line/column range in source files | Node, Parser, Frontend |
| `AsteraConfig` | Project configuration | Discovery, Storage, Binary |
| `BrokenRefKind` | Types of broken references (3 kinds) | Resolver, Storage, API |
| `UnresolvedRef` | A specific broken reference instance | Resolver, Storage, API |
| `WorkspaceConfig` | Multi-repo workspace definition | Binary, CLI |
| `ArchitectureRule` | Layer dependency constraints | Impact, Binary |
| `FileInfo` | Metadata about a discovered file | Discovery, Storage |

## Key Terms

| Term | Meaning |
|------|---------|
| **Foundation crate** | Crate with no dependencies that others build on |
| **Shared types** | Data structures used across multiple crates |
| **Enum** | A type that can be one of several variants (like a dropdown menu) |
| **Struct** | A collection of named fields (like a database row) |
| **Serialize/Deserialize** | Convert to/from JSON automatically (via serde) |
| **JSON bag** | A flexible JSON field that holds extra data without schema changes |
| **Source span** | A range of lines and columns in a source file |
| **Architecture rule** | A constraint on which layers can depend on which |
