# astera-plugins — Extensible Analysis System

## What Does This Crate Do?

`astera-plugins` provides a plugin system that lets users add custom analyzers to Astera. It defines a trait (interface) that plugins implement, a registry that discovers and loads them, and two built-in plugins (pattern checker and custom metrics).

## Plugin Architecture

```mermaid
flowchart TD
    Core["Astera Core<br/>(finds the plugin trait)"] --> Registry["Plugin Registry<br/>(discovers & loads plugins)"]
    Registry --> Native["Native Plugins<br/>(Rust code, compiled in)"]
    Registry --> WASM["WASM Plugins<br/>(WebAssembly, loaded at runtime)"]
    Native --> PC["Built-in: Pattern Checker"]
    Native --> CM["Built-in: Custom Metrics"]
    WASM --> User["User plugins<br/>(any language → WASM)"]

    style Core fill:#FF6B00,color:#000
    style Registry fill:#00E5CC,color:#000
```

## The Plugin Trait

Every plugin implements the `Analyzer` trait — a contract defining what a plugin can do:

```rust
pub trait Analyzer {
    fn name(&self) -> &str;
    fn version(&self) -> &str;

    fn analyze(&self, graph: &CodePropertyGraph) -> Vec<Finding>;

    fn supported_languages(&self) -> Vec<Language>;
}
```

A `Finding` is a structured result:

```rust
pub struct Finding {
    pub severity: Severity,      // Error, Warning, Info
    pub category: String,        // e.g. "naming", "complexity"
    pub message: String,         // Human-readable description
    pub location: SourceLocation, // File, line, column
    pub suggestion: Option<String>, // How to fix it
}
```

## Built-in Plugins

### Pattern Checker

Scans for common code smells:

| Pattern | What It Detects | Severity |
|---------|----------------|----------|
| `TODO` / `FIXME` markers | Unfinished work | Info |
| `console.log` in production | Debug statements left in code | Warning |
| `any` type usage (TypeScript) | Type safety violations | Warning |
| Hardcoded secrets | API keys, passwords in code | Error |
| Very long functions | Functions > 100 lines | Warning |
| Deeply nested code | Nesting > 4 levels | Warning |

### Custom Metrics

Computes extended metrics beyond what `astera-metrics` provides:

- **Code duplication** — similar code blocks across files
- **Naming consistency** — mixed camelCase/snake_case
- **Import hygiene** — unused imports, circular imports
- **Documentation coverage** — functions without doc comments

## WASM Plugin System

Users can write plugins in any language that compiles to WebAssembly:

```mermaid
flowchart LR
    User["User writes plugin<br/>(Rust, Go, C, etc.)"]
    User --> Compile["Compile to WASM"]
    Compile --> Load["Astera loads .wasm file"]
    Load --> Sandboxed["Runs in sandbox<br/>(no filesystem access)"]
    Sandboxed --> Results["Returns findings<br/>(JSON)"]

    style User fill:#FF6B00,color:#000
    style Results fill:#00E5CC,color:#000
```

**Why WASM?**
- **Sandboxed** — plugins can't access the filesystem or network
- **Language-agnostic** — write in Rust, Go, C, or any language with a WASM target
- **Portable** — same .wasm file works on Linux, macOS, Windows
- **Safe** — WASM can't crash the host process

## How It Works

```mermaid
flowchart TD
    A["Astera starts"] --> B["Scan plugin directories"]
    B --> C{"Native or WASM?"}
    C -->|"Native"| D["Load compiled Rust plugin"]
    C -->|"WASM"| E["Load .wasm file via wasmtime"]
    D --> F["Register in plugin registry"]
    E --> F
    F --> G["Run after indexing completes"]
    G --> H["Collect findings"]
    H --> I["Store in database"]
    I --> J["Serve via API"]

    style A fill:#FF6B00,color:#000
    style J fill:#00E5CC,color:#000
```

## Key Terms

| Term | Meaning |
|------|---------|
| **Plugin** | Extensible code that adds functionality without modifying core |
| **Trait** | Rust interface — a contract that types must implement |
| **Registry** | Central catalog of available plugins |
| **WASM** | WebAssembly — sandboxed binary format for portable code |
| **Finding** | A structured result from a plugin analysis |
| **Sandbox** | Isolated execution environment (plugins can't access host resources) |
| **wasmtime** | Rust crate for executing WASM modules |
| **Severity** | How serious a finding is (Error > Warning > Info) |
