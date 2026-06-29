# astera-parser: Understanding Code Structure

## What It Does

**astera-parser** takes source code and turns it into structured data (nodes and edges). It's the "analyst" that reads code and understands what it means.

Think of it like a literary analyst reading a novel: they don't just see words on a page — they identify characters (functions), plot points (calls), relationships (inheritance), and settings (files). The parser does the same thing for code.

## The Parse Pipeline

```mermaid
flowchart TD
    SRC["📄 Source bytes<br/><i>Read from file on disk</i>"]
    GRAMMAR["🔧 Select Grammar<br/><i>tree_sitter_rust::LANGUAGE<br/>tree_sitter_python::LANGUAGE<br/>tree_sitter_typescript::LANGUAGE</i>"]
    PARSE["🌲 Parse with Tree-sitter<br/><i>parser.parse(source, None)</i>"]
    CST["📋 Concrete Syntax Tree<br/><i>Full structural representation<br/>with ERROR nodes for broken syntax</i>"]
    CURSOR["🚶 Walk with Cursor<br/><i>tree.root_node().walk()<br/>Depth-first traversal of every node</i>"]
    CLASSIFY["🏷️ Classify Nodes<br/><i>Match tree-sitter node types<br/>to astera NodeKind variants</i>"]
    EXTRACT["📦 Extract Nodes + Edges<br/><i>Function → Node with kind: Function<br/>f(x) → Edge with kind: Calls</i>"]
    OUTPUT["📊 ParseOutput<br/><i>Vec of Nodes + Vec of Edges</i>"]

    SRC --> GRAMMAR --> PARSE --> CST --> CURSOR --> CLASSIFY --> EXTRACT --> OUTPUT
```

## How It Works

### Step 1: Select Grammar

Each language has its own grammar file that tells tree-sitter how to parse it. Tree-sitter uses a formal grammar definition (written in a DSL) that specifies the syntax rules for each language. The `Grammar` enum maps language names to their tree-sitter grammar:

```rust
pub enum Grammar {
    TypeScript,
    JavaScript,
    Tsx,
    Python,
    Rust,
    Go,
    C,
    Cpp,
    Java,
}

impl Grammar {
    pub fn from_language(lang: &str) -> Option<Self> {
        match lang {
            "typescript" => Some(Grammar::TypeScript),
            "javascript" | "js" => Some(Grammar::JavaScript),
            "tsx" => Some(Grammar::Tsx),
            "python" => Some(Grammar::Python),
            "rust" => Some(Grammar::Rust),
            "go" => Some(Grammar::Go),
            "c" => Some(Grammar::C),
            "cpp" | "c++" => Some(Grammar::Cpp),
            "java" => Some(Grammar::Java),
            _ => None,
        }
    }
}
```

### Step 2: Parse

```rust
pub fn parse(source: &[u8], language: &str) -> Result<ParsedFile, String> {
    let grammar = Grammar::from_language(language)
        .ok_or_else(|| format!("Unknown language: {}", language))?;
    let lang = get_language(grammar)?;

    let mut parser = tree_sitter::Parser::new();
    parser.set_language(&lang)
        .map_err(|e| format!("Failed to set language {}: {}", language, e))?;

    let tree = parser.parse(source, None)
        .ok_or_else(|| format!("Failed to parse {} file", language))?;

    Ok(ParsedFile {
        language: language.to_string(),
        source: source.to_vec(),
        file_id: 0, // caller sets this after storage
        tree,
    })
}
```

This produces a Concrete Syntax Tree (CST) — a full representation of the code's structure. Unlike an Abstract Syntax Tree (AST), a CST preserves all syntactic details including whitespace, comments, and parentheses.

### Step 3: Extract Symbols

The `Extractor` struct walks the CST and pulls out meaningful symbols:

```rust
pub struct Extractor;

impl Extractor {
    pub fn extract(parsed: &ParsedFile) -> ParseOutput {
        let root = parsed.tree.root_node();
        let source = &parsed.source;
        let file_id = parsed.file_id;

        match parsed.language.as_str() {
            "typescript" | "javascript" | "tsx" => Self::extract_ts(root, source, file_id),
            "python" => Self::extract_python(root, source, file_id),
            "rust" => Self::extract_rust(root, source, file_id),
            "go" => Self::extract_go(root, source, file_id),
            "c" => Self::extract_c(root, source, file_id),
            "cpp" => Self::extract_cpp(root, source, file_id),
            "java" => Self::extract_java(root, source, file_id),
            _ => ParseOutput { nodes: vec![], edges: vec![] },
        }
    }
}
```

Each extractor walks the tree using a cursor and pattern-matches on tree-sitter node types:

```rust
fn extract_rust(tree: &Tree, source: &[u8], file_id: i64) -> ParseOutput {
    let mut nodes = Vec::new();
    let mut edges = Vec::new();
    let mut cursor = tree.root_node().walk();
    walk_tree(&mut cursor, source, file_id, &mut nodes, &mut edges);
    ParseOutput { nodes, edges }
}
```

## Per-Language Extractors

Each language has different syntax, so each needs its own extraction logic. They all share the same interface — `Extractor::extract()` — but the internal logic differs:

```mermaid
flowchart LR
    EXTRACTOR["Extractor<br/>Common Interface"]
    TS["TypeScript<br/>extract_ts()"]
    JS["JavaScript<br/>(uses TS extractor)"]
    PY["Python<br/>extract_python()"]
    RS["Rust<br/>extract_rust()"]
    GO["Go<br/>extract_go()"]
    C["C<br/>extract_c()"]
    CPP["C++<br/>extract_cpp()"]
    JAVA["Java<br/>extract_java()"]

    EXTRACTOR --> TS
    EXTRACTOR --> JS
    EXTRACTOR --> PY
    EXTRACTOR --> RS
    EXTRACTOR --> GO
    EXTRACTOR --> C
    EXTRACTOR --> CPP
    EXTRACTOR --> JAVA

    TS -.->|"shares grammar"| JS
```

### Rust Extractor

```rust
// Recognizes:
fn greet(name: &str) { ... }          // Function
struct Database { ... }               // Class
impl Database { ... }                 // Method container
use std::collections::HashMap;       // Import
let x = 5;                           // Variable
trait Plugin { ... }                  // Interface
enum Color { Red, Green }            // Enum
macro_rules! define_all { ... }      // Macro
```

### TypeScript Extractor

```typescript
// Recognizes:
function greet(name: string) { ... }  // Function
class Database { ... }                 // Class
import { something } from 'module';   // Import
const x = 5;                          // Variable
interface User { ... }                 // Interface
type ID = string;                      // TypeAlias
export default class App { ... }       // Export
const add = (a: number) => a + 1;     // Anonymous (arrow fn)
```

### Python Extractor

```python
# Recognizes:
def greet(name):              # Function
class Database:               # Class
import os                     # Import
from sys import argv          # Import
x = 5                         # Variable
class Handler(BaseHandler):   # Inheritance
```

### Go Extractor

```go
// Recognizes:
func process(data []byte) error { ... }  // Function
type Server struct { ... }                // Struct
func (s *Server) Handle() { ... }        // Method
import "fmt"                              // Import
type Reader interface { ... }            // Interface
```

### C/C++ Extractor

```c
// Recognizes:
int calculate(int x) { ... }    // Function
struct Point { ... }             // Struct
#include <stdio.h>              // Import (preprocessor)
enum Status { ... }              // Enum
```

### Java Extractor

```java
// Recognizes:
public void process() { ... }           // Method
class Database { ... }                   // Class
import java.util.List;                  // Import
interface Serializable { ... }          // Interface
enum Direction { NORTH, SOUTH }          // Enum
```

## Error Tolerance

Tree-sitter can parse broken code — this is one of its most powerful features. Here's what happens:

```mermaid
flowchart TD
    BROKEN["❌ Broken Source Code<br/><i>fn broken() { println!('oops');<br/><br/>Missing closing brace</i>"]
    TREE_SITTER["🌲 Tree-sitter Parser<br/><i>Error-tolerant parsing<br/>Inserts ERROR nodes for invalid syntax</i>"]
    PARTIAL["📋 Partial CST<br/><i>Valid: fn 'broken' — Function node<br/>Valid: println!() — Call node<br/>Invalid: ERROR node for missing brace</i>"]
    EXTRACT["📦 Partial Extraction<br/><i>✓ Function('broken')<br/>✓ Call('println!')<br/>✗ ERROR node skipped</i>"]

    BROKEN --> TREE_SITTER --> PARTIAL --> EXTRACT
```

```rust
// This has a syntax error (missing closing brace)
fn broken() {
    println!("oops");
// Tree-sitter still extracts:
// - Function("broken")         ← valid node
// - Call(println!)             ← valid node
// - ERROR node                 ← skipped, but noted
// It just notes the error and continues
```

**Why this matters**:
1. **Real codebases have syntax errors** — you're often analyzing code mid-edit
2. **Partial analysis is better than none** — you can still see function signatures and imports
3. **Developers expect analysis while typing** — IDEs need fast, tolerant parsing
4. **Broken code is the norm during development** — only release code is fully valid

## What Gets Extracted

| Symbol Type | What It Captures | Example | Properties |
|------------|------------------|---------|------------|
| Function | Name, parameters, return type, body span | `fn parse() -> AST` | `{"return_type": "AST", "is_async": false}` |
| Class | Name, fields, methods | `struct Database` | `{"superclass": "BaseModel"}` |
| Method | Name, parameters, body, owning class | `impl DB { fn query() }` | `{"is_static": false}` |
| Variable | Name, type, initial value | `let count = 0` | `{"type_hint": "i32"}` |
| Import | Module path, imported names | `use std::io` | `{"path": "std::io", "kind": "Use"}` |
| Interface | Name, methods | `trait Plugin` | `{}` |
| Enum | Name, variants | `enum Color { Red, Green }` | `{"variants": ["Red", "Green"]}` |
| TypeAlias | Name, underlying type | `type ID = string` | `{"alias_for": "string"}` |
| Macro | Name, invocation pattern | `macro_rules! define_all` | `{}` |
| Anonymous | Lambda/closure | `fn(x) => x + 1` | `{"captures": ["y", "z"]}` |

## Performance

Tree-sitter is fast because of its design:

1. **Incremental**: Re-parses only changed parts of a file. If you edit line 50, only the subtree containing line 50 is rebuilt.
2. **Streaming**: Doesn't need the whole file in memory at once — processes as it reads.
3. **C core**: The parser engine is written in C (via Rust bindings), giving near-native speed.
4. **Deterministic**: Same input always produces same output — no ambiguity.

Typical performance:
- **Single-threaded**: ~1 million lines/second
- **8 cores with rayon**: ~10 million lines/second
- **Large repo (100k lines)**: Parses in under 100ms

The bottleneck is usually I/O (reading files from disk), not parsing. Astera parallelizes both I/O and parsing with rayon for maximum throughput.

## Key Terms

| Term | Meaning |
|------|---------|
| **Grammar** | Rules defining syntax for a language (used by tree-sitter) |
| **CST** | Concrete Syntax Tree — full structural representation including all tokens |
| **AST** | Abstract Syntax Tree — simplified tree without syntactic details |
| **Extractor** | Code that walks the CST and pulls out meaningful symbols |
| **Error-tolerant** | Can parse code with syntax errors by inserting ERROR nodes |
| **Incremental parsing** | Re-parses only changed parts of a file |
| **Cursor** | Tool for walking through tree nodes (depth-first traversal) |
| **Tree-sitter** | Parsing library that produces CSTs for many languages |
| **Rayon** | Rust library for easy data parallelism |
