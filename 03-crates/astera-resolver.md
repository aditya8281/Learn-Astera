# astera-resolver: Finding References

## What It Does

**astera-resolver** figures out what each identifier in the code refers to. When you see `process(data)`, the resolver figures out that `process` is a function defined somewhere, and `data` is a variable defined somewhere else.

Think of it like a detective investigating a crime scene. Every name in the code is a clue: `process` is a suspect (which function?), `data` is a piece of evidence (which variable?), and `import std::io` is a witness (which module?). The resolver's job is to match each clue to its real identity.

## The Problem

```rust
fn main() {
    let data = load_data();     // data is DEFINED here
    let result = process(data); // data is USED here, process is CALLED here
    save(result);               // result is USED here, save is CALLED here
}
```

The parser creates nodes and edges, but it doesn't know that:
- `data` in `process(data)` refers to the `data` defined on line 2
- `process` refers to the function `fn process()` defined elsewhere
- `save` refers to the function `fn save()` defined elsewhere

The resolver figures this out by building a map of definitions and matching references to them.

## The Resolution Decision Tree

```mermaid
flowchart TD
    START["🔍 Resolve Reference<br/><i>Given: name = 'process'<br/>at call site in main()</i>"]
    DEF_MAP{"📋 Check Definition Map<br/><i>Is 'process' in the global<br/>or module-level definitions?</i>"}
    FOUND_DEF["✅ Resolved: Calls Edge<br/><i>main() → Calls → process()</i>"]
    SCOPE{"🔎 Check Scope Chain<br/><i>Walk up: block → function →<br/>module → global scope</i>"}
    FOUND_SCOPE["✅ Resolved: References Edge<br/><i>data → References → data def</i>"]
    IMPORTS{"📥 Check Imports<br/><i>Does any import statement<br/>provide this name?</i>"}
    FOUND_IMPORT["✅ Resolved: Imports Edge<br/><i>file → Imports → module.rs</i>"]
    BROKEN["❌ Broken Reference<br/><i>UnresolvedCall, DeadImport,<br/>or UnresolvedRef</i>"]

    START --> DEF_MAP
    DEF_MAP -->|"found"| FOUND_DEF
    DEF_MAP -->|"not found"| SCOPE
    SCOPE -->|"found"| FOUND_SCOPE
    SCOPE -->|"not found"| IMPORTS
    IMPORTS -->|"found"| FOUND_IMPORT
    IMPORTS -->|"not found"| BROKEN
```

## How Resolution Works

### Step 1: Build Definition Map

Scan all nodes and build a map of names to their definitions:

```
Definitions:
  "main"    → Node(id=1, kind=Function)
  "data"    → Node(id=2, kind=Variable)
  "process" → Node(id=5, kind=Function)
  "save"    → Node(id=8, kind=Function)
  "result"  → Node(id=3, kind=Variable)
```

### Step 2: Check References

For each `References` edge, look up the name in the definition map:

```
Edge: Node(2) --References--> "data"
Lookup: "data" → Node(id=2)
Result: References edge from Node(2) to Node(2) ✓
```

### Step 3: Check Calls

For each `Calls` edge, look up the function name:

```
Edge: main --Calls--> "process"
Lookup: "process" → Node(id=5)
Result: Calls edge from main to Node(5) ✓
```

### Step 4: Check Imports

For each import statement, resolve what it imports:

```
Import: "use crate::parser::parse"
Lookup: Find file that provides "parse"
Result: Import edge from current file to parser.rs ✓
```

### Step 5: Detect Broken References

If a name isn't in the definition map, it's broken:

```
Edge: main --Calls--> "nonexistent_function"
Lookup: "nonexistent_function" → NOT FOUND
Result: BrokenRef(UnresolvedCall, "nonexistent_function")
```

## Scope Chain

Variables have scope — they only exist within certain blocks. The resolver tracks a chain of nested scopes:

```mermaid
flowchart TD
    GLOBAL["🌍 Global Scope<br/><i>fn main, fn process,<br/>fn save — visible everywhere</i>"]
    MODULE["📦 Module Scope<br/><i>use statements, module-level<br/>constants, type aliases</i>"]
    FUNCTION["⚡ Function Scope<br/><i>fn parameters, local<br/>variables in function body</i>"]
    BLOCK["🧱 Block Scope<br/><i>Variables in if/else,<br/>for, match arms, blocks</i>"]

    GLOBAL --> MODULE --> FUNCTION --> BLOCK

    style GLOBAL fill:#e8f5e9
    style MODULE fill:#e3f2fd
    style FUNCTION fill:#fff3e0
    style BLOCK fill:#fce4ec
```

When resolving a name, the resolver walks up this chain from innermost to outermost:

```rust
fn main() {
    let x = 5;              // x defined in function scope
    {
        let y = 10;         // y defined in block scope
        println!("{}", x);  // ✓ x found: function scope
        println!("{}", y);  // ✓ y found: block scope
    }
    println!("{}", x);      // ✓ x found: function scope
    println!("{}", y);      // ✗ y NOT found: block scope gone
}
```

The scope chain is implemented as a stack:

```rust
pub struct ScopeChain {
    scopes: Vec<Scope>,
}

impl ScopeChain {
    /// Resolve a name by walking up the scope chain
    pub fn resolve(&self, name: &str) -> Option<i64> {
        let mut idx = self.scopes.len().checked_sub(1)?;
        loop {
            if let Some(&node_id) = self.scopes[idx].names.get(name) {
                return Some(node_id);
            }
            match self.scopes[idx].parent {
                Some(parent_idx) => idx = parent_idx,
                None => return None,  // Reached global scope, name not found
            }
        }
    }
}
```

This is the same mechanism programming languages use for variable resolution — inner scopes shadow outer scopes.

## Types of Broken References

The three kinds of broken references correspond to different failure modes:

```mermaid
flowchart TD
    BROKEN["❌ Broken References"]

    UNRESOLVED_CALL["📞 UnresolvedCall<br/><i>Called function doesn't exist</i>"]
    DEAD_IMPORT["📥 DeadImport<br/><i>Imported module/symbol missing</i>"]
    UNRESOLVED_REF["🔗 UnresolvedRef<br/><i>Variable/identifier undefined</i>"]

    BROKEN --> UNRESOLVED_CALL
    BROKEN --> DEAD_IMPORT
    BROKEN --> UNRESOLVED_REF

    UNRESOLVED_CALL_EX["Example:<br/>process_data()<br/>but no fn process_data() anywhere"]
    DEAD_IMPORT_EX["Example:<br/>use std::nonexistent<br/>or import { Missing } from 'nowhere'"]
    UNRESOLVED_REF_EX["Example:<br/>let x = y + 1<br/>but y was never defined"]

    UNRESOLVED_CALL --> UNRESOLVED_CALL_EX
    DEAD_IMPORT --> DEAD_IMPORT_EX
    UNRESOLVED_REF --> UNRESOLVED_REF_EX
```

| Kind | What It Means | Example | Why It Happens |
|------|--------------|---------|----------------|
| UnresolvedCall | Calling a function that doesn't exist | `foo()` but no `fn foo()` found | Deleted function, typo, external lib not indexed |
| DeadImport | Importing a module that doesn't exist | `use nonexistent::module` | Deleted file, renamed module, wrong import path |
| UnresolvedRef | Using a variable that doesn't exist | `let x = y;` but `y` not defined | Typo, wrong scope, deleted variable |

**Why track broken references?** They're the first sign of:
- Dead code (functions defined but never called)
- Missing dependencies (external libraries not in the index)
- Bugs (typos in function names)
- Refactoring artifacts (renamed function but forgot to update a call site)

## Resolution Examples

### Example 1: Simple Function Call

```rust
fn parse(source: &[u8]) -> AST {
    // ... implementation
}

fn main() {
    let ast = parse(source);  // ← resolver matches 'parse' to fn parse()
}
```

Resolution: `main` → `Calls` → `parse` ✓

### Example 2: Cross-File Import

```rust
// src/utils.rs
pub fn compute_hash(data: &[u8]) -> String { ... }

// src/main.rs
use crate::utils::compute_hash;  // ← resolver matches import

fn main() {
    let hash = compute_hash(data);  // ← resolver resolves through import
}
```

Resolution: `main.rs` → `Imports` → `utils.rs` ✓
Resolution: `compute_hash` call → `Calls` → `compute_hash` in utils.rs ✓

### Example 3: Method on Struct

```rust
struct Database { ... }

impl Database {
    fn query(&self, sql: &str) -> Result { ... }
}

fn main() {
    let db = Database::new();
    db.query("SELECT * FROM users");  // ← resolver matches query to impl
}
```

Resolution: `db.query()` → `Calls` → `Database::query` ✓

### Example 4: Broken Reference

```rust
fn main() {
    let result = process_data(input);  // ← process_data doesn't exist anywhere
}
```

Resolution: `process_data` → NOT FOUND → `BrokenRef(UnresolvedCall, "process_data")`

### Example 5: External Dependency

```rust
use serde::{Serialize, Deserialize};  // ← serde not in the indexed codebase

#[derive(Serialize)]
struct User { name: String }
```

Resolution: `serde` → NOT FOUND → `BrokenRef(DeadImport, "serde")`

This is expected! External dependencies aren't indexed, so their imports always show as broken. This is useful for understanding what external crates a project depends on.

## Limitations

Astera's resolver is **heuristic**, not perfect:

| What It Handles Well | What It Struggles With |
|---------------------|----------------------|
| Static function calls | Dynamic dispatch (`plugin.run()`) |
| Direct variable references | Closures with captured variables |
| Import resolution | Complex module systems (re-exports) |
| Simple scoping | Lexical closures across files |
| Named imports | Wildcard imports (`use std::*`) |
| Direct method calls | Trait method resolution |

**Why not perfect?** Full type-resolution for all languages is NP-hard. Heuristics work for 90% of cases and run in milliseconds. Perfect resolution would require a full type-checker for each language — that's essentially building a compiler.

**The pragmatic trade-off**: Astera's heuristic resolver is fast (milliseconds per file), covers common cases, and produces useful results. The 10% it misses (dynamic dispatch, complex generics) are rarely the source of bugs — they're more often the source of elegant abstractions.

## Key Terms

| Term | Meaning |
|------|---------|
| **Resolution** | Matching a reference to its definition |
| **Definition map** | Name → node_id mapping built from all symbols |
| **Scope** | The region of code where a name is visible |
| **Scope chain** | Nested stack of scopes (block → function → module → global) |
| **Broken reference** | A name that can't be resolved to any definition |
| **Heuristic** | A practical approach that works well but isn't perfect |
| **Dynamic dispatch** | Calling a method where the implementation is determined at runtime |
| **Shadowing** | Inner scope variable hiding an outer scope variable with the same name |
| **Cross-file reference** | A reference that spans multiple source files via imports |
