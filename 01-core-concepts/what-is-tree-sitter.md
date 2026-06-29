# What Is Tree-sitter?

## The Problem

Different programming languages have different syntax rules:

```python
# Python uses indentation
def greet(name):
    print(f"Hello, {name}")
```

```rust
// Rust uses braces
fn greet(name: &str) {
    println!("Hello, {}", name);
}
```

To analyze code, you need to understand the structure of each language. Writing a parser for every language is huge work. That's where Tree-sitter comes in.

## Tree-sitter: Universal Parser

Tree-sitter is a parser generator that can parse any programming language. It's:

1. **Error-tolerant** — can parse code with syntax errors (unlike most parsers)
2. **Incremental** — can re-parse only the changed parts of a file
3. **Fast** — parses millions of lines per second
4. **Multi-language** — has grammars for 100+ languages

Astera uses Tree-sitter to support 8 languages: TypeScript, JavaScript, Python, Rust, Go, C, C++, and Java. Adding a new language is as simple as adding a new grammar dependency.

## The Full Parse Pipeline

Here's the complete journey from source code to graph nodes and edges:

```mermaid
flowchart LR
    SRC["📄 Source Code"] --> LEX["🔤 Lexer<br/>Tokenize into tokens"] --> PAR["🌳 Parser<br/>Apply grammar rules"] --> CST["📋 CST<br/>Concrete Syntax Tree"] --> EX["⛏️ Extractor<br/>Walk tree, find symbols"] --> NODES["📦 Nodes<br/>Functions, classes, vars"]
    CST --> EDGES["🔗 Edges<br/>Calls, contains, refs"]

    style SRC fill:#3498db,color:#fff
    style LEX fill:#95a5a6,color:#fff
    style PAR fill:#9b59b6,color:#fff
    style CST fill:#e67e22,color:#fff
    style EX fill:#e74c3c,color:#fff
    style NODES fill:#2ecc71,color:#fff
    style EDGES fill:#2ecc71,color:#fff
```

**Key insight:** Tree-sitter does everything up to and including the CST. Astera's `astera-parser` crate handles the extraction step — walking the CST to pull out the nodes and edges that form the Code Property Graph.

## How Tree-sitter Works

### Step 1: Grammar

A **grammar** defines the syntax rules for a language:

```javascript
// Simplified tree-sitter grammar for a function
function_definition: $ => seq(
  'fn',
  field('name', $.identifier),
  field('parameters', $.parameter_list),
  field('body', $.block)
)
```

This grammar says: "A function definition starts with `fn`, followed by a name, parameters, and a body." Tree-sitter uses this grammar to build a parser automatically.

### Step 2: Parse

Tree-sitter takes source code and produces a **Concrete Syntax Tree (CST)**. The CST preserves every detail of the source code — including whitespace, punctuation, and comments.

Given this Rust function:

```rust
fn greet(name: &str) {
    println!("Hello, {}", name);
}
```

The CST looks like this:

```mermaid
graph TD
    FD["function_definition"]
    FN["'fn' keyword"]
    NAME["identifier: 'greet'"]
    PARAMS["parameters"]
    PARAM["parameter"]
    PNAME["identifier: 'name'"]
    PTY[": &str"]
    BODY["block"]
    CALL["call_expression"]
    FNAME["identifier: 'println!'"]
    ARGS["arguments"]
    ARG1["string: 'Hello, {}'"]
    ARG2["identifier: 'name'"]

    FD --> FN
    FD --> NAME
    FD --> PARAMS
    PARAMS --> PARAM
    PARAM --> PNAME
    PARAM --> PTY
    FD --> BODY
    BODY --> CALL
    CALL --> FNAME
    CALL --> ARGS
    ARGS --> ARG1
    ARGS --> ARG2

    style FD fill:#3498db,color:#fff
    style NAME fill:#2ecc71,color:#fff
    style PNAME fill:#2ecc71,color:#fff
    style FNAME fill:#e67e22,color:#fff
    style BODY fill:#9b59b6,color:#fff
```

### Step 3: Extract

Astera walks this CST and extracts nodes and edges:

```mermaid
graph LR
    subgraph "CST (Tree-sitter output)"
        FD2["function_definition"]
        NAME2["name: greet"]
        PARAM2["parameter: name"]
        CALL2["call_expression"]
        FNAME2["println!"]
    end

    subgraph "CPG Nodes"
        N1["Function: greet"]
        N2["Parameter: name"]
        N3["Import: println!"]
    end

    subgraph "CPG Edges"
        E1["Contains"]
        E2["Calls"]
    end

    FD2 -- "matches" --> N1
    PARAM2 -- "matches" --> N2
    FNAME2 -- "matches" --> N3
    N1 -- E1 --> N2
    N1 -- E2 --> N3

    style FD2 fill:#fff3cd,stroke:#ffc107
    style N1 fill:#2ecc71,color:#fff
    style N2 fill:#2ecc71,color:#fff
    style N3 fill:#2ecc71,color:#fff
    style E1 fill:#e74c3c,color:#fff
    style E2 fill:#e74c3c,color:#fff
```

The extractor knows which CST node types correspond to which CPG node kinds. For example:
- `function_item` (Rust CST) → `Function` (CPG Node)
- `struct_item` (Rust CST) → `Class` (CPG Node)
- `use_declaration` (Rust CST) → `Import` (CPG Node)
- `call_expression` (Rust CST) → `Calls` edge

## Why Not Write Your Own Parser?

| Approach | Pros | Cons |
|----------|------|------|
| **Regex** | Simple to write | Can't handle nested structures, breaks on edge cases |
| **Hand-written parser** | Full control | Massive effort, error-prone, hard to maintain |
| **Tree-sitter** | Battle-tested, error-tolerant, fast, multi-language | Learning curve, grammar dependency |

Tree-sitter is used by:
- **GitHub** — syntax highlighting in every repo
- **Atom editor** — original creator
- **Neovim, Zed, Helix** — code editors
- **Astera** — code analysis

The regex approach fails on even slightly complex code. Consider this Python:

```python
result = f"Hello, {get_name()}!"
```

A regex can't handle the nested parentheses. Tree-sitter handles this naturally because its grammar defines the nesting rules.

## Astera's Tree-sitter Usage

### In the Parser Crate

```rust
// astera-parser/src/lib.rs
pub fn parse(source: &[u8], language: &str) -> Result<ParsedFile, anyhow::Error> {
    let mut parser = tree_sitter::Parser::new();

    // Set the language grammar
    match language {
        "rust" => parser.set_language(tree_sitter_rust::language())?,
        "python" => parser.set_language(tree_sitter_python::language())?,
        "typescript" => parser.set_language(tree_sitter_typescript::language_typescript())?,
        // ... etc
    }

    // Parse the source code
    let tree = parser.parse(source, None)?;

    // Extract symbols from the tree
    let output = Extractor::extract(&ParsedFile {
        tree,
        source: source.to_vec(),
        language: language.to_string(),
    });

    Ok(output)
}
```

### Per-Language Extractors

Each language has its own extractor that knows how to walk the tree:

```rust
// astera-parser/src/lib.rs
fn extract_rust(parsed: &ParsedFile) -> ParseOutput {
    let mut nodes = Vec::new();
    let mut edges = Vec::new();

    // Walk the AST using a cursor
    let mut cursor = parsed.tree.root_node().walk();
    loop {
        let node = cursor.node();

        match node.kind() {
            "function_item" => {
                // Extract function name, parameters, body
                nodes.push(Node::new(NodeKind::Function, name, ...));
            }
            "struct_item" => {
                // Extract struct name, fields
                nodes.push(Node::new(NodeKind::Class, name, ...));
            }
            // ... etc
        }

        // Continue walking
        if !cursor.goto_next_sibling() {
            break;
        }
    }

    ParseOutput { nodes, edges }
}
```

Each language extractor is specialized. For example:
- **Rust extractor** knows about `fn`, `struct`, `impl`, `use`, `mod`
- **Python extractor** knows about `def`, `class`, `import`, `from ... import`
- **TypeScript extractor** knows about `function`, `class`, `interface`, `import`, `export`

## The Extraction Process

### 1. Find Nodes

Walk the tree and find declarations:

```mermaid
graph LR
    ROOT["tree root"] --> F1["function_item: 'parse'"]
    ROOT --> S1["struct_item: 'Database'"]
    ROOT --> U1["use_declaration: 'crate::x'"]
    ROOT --> I1["impl_block"]
    I1 --> F2["function_item: 'query'"]

    F1 -. "→ Node(Function, 'parse')" .-> N1["📦 Function: parse"]
    S1 -. "→ Node(Class, 'Database')" .-> N2["📦 Class: Database"]
    U1 -. "→ Node(Import, 'crate::x')" .-> N3["📦 Import: crate::x"]
    F2 -. "→ Node(Method, 'query')" .-> N4["📦 Method: query"]

    style ROOT fill:#3498db,color:#fff
    style F1 fill:#fff3cd,stroke:#ffc107
    style S1 fill:#fff3cd,stroke:#ffc107
    style U1 fill:#fff3cd,stroke:#ffc107
    style I1 fill:#fff3cd,stroke:#ffc107
    style F2 fill:#fff3cd,stroke:#ffc107
    style N1 fill:#2ecc71,color:#fff
    style N2 fill:#2ecc71,color:#fff
    style N3 fill:#2ecc71,color:#fff
    style N4 fill:#2ecc71,color:#fff
```

The extractor walks each CST node and, based on its `kind()` (the node type defined in the grammar), creates the corresponding CPG node.

### 2. Find Edges

Connect nodes based on tree structure:

```mermaid
graph TB
    subgraph "CST Structure"
        FI["function_item: 'parse'"]
        P1["parameter: 'source'"]
        P2["parameter: 'language'"]
        CE["call_expression: 'parser.set_language'"]
    end

    subgraph "Extracted Edges"
        E1["contains → parameter 'source'"]
        E2["contains → parameter 'language'"]
        E3["calls → set_language()"]
    end

    FI -- "Contains" --> E1
    FI -- "Contains" --> E2
    FI -- "Calls" --> E3

    style FI fill:#3498db,color:#fff
    style E1 fill:#e74c3c,color:#fff
    style E2 fill:#e74c3c,color:#fff
    style E3 fill:#e74c3c,color:#fff
```

Edges come from two sources:
1. **Tree structure** — parent/child relationships become `Contains` edges
2. **Function calls** — `call_expression` nodes become `Calls` edges

### 3. Resolve Calls

When you see `parser.set_language(...)`, find what `set_language` refers to. This happens in the resolution phase (`astera-resolver`), not during extraction:

```rust
fn resolve_calls(nodes: &[Node], edges: &[Edge]) -> Vec<Edge> {
    // For each call expression...
    // Find the function being called
    // If it's in our nodes list, add a Calls edge
}
```

Resolution walks the import graph to figure out that `parser.set_language` refers to the `set_language` function in the parser module. This step is what turns raw call expressions into meaningful cross-file edges.

## Error Tolerance: Why It Matters

Tree-sitter can parse code with syntax errors. This is critical for Astera because:

1. **Real codebases have errors** — developers check in code that doesn't compile
2. **Partial analysis is better than none** — you can still extract most symbols
3. **IDEs use this** — developers expect analysis while typing incomplete code

```rust
// This has a syntax error (missing closing brace)
fn broken() {
    println!("oops");
// Tree-sitter still extracts: Function("broken"), Call(println!)
// It just notes the error and continues
```

### Error Tolerance in Practice

Here are more examples of what Tree-sitter can handle gracefully:

**Missing closing delimiter:**
```python
def calculate(x):
    return x * 2
# Missing closing parenthesis on line above — but Tree-sitter still
# extracts Function("calculate"), Call("x", "*", "2")
```

**Incomplete statement (mid-edit):**
```javascript
// Developer is in the middle of typing...
const result = fetch("https://api.example.com")
  .then(response => response
// Tree-sitter extracts: Variable("result"), Call("fetch"), Call("then")
```

**Mixing syntax from different languages (accidental):**
```rust
fn process() {
    let data = vec![1, 2, 3];
    # This is a Python comment accidentally left in Rust code
    println!("{:?}", data);
}
// Tree-sitter extracts everything except the malformed comment
// Function("process"), Variable("data"), Call("vec!"), Call("println!")
```

### Why Other Parsers Can't Do This

Traditional parsers (like those used by compilers) fail on the first syntax error and refuse to continue. That's fine for compilation — you can't compile broken code. But for analysis, you want to extract as much information as possible, even from broken code.

Tree-sitter achieves this by using a **GLR (Generalized LR) parser** — it can handle ambiguous grammars and produce multiple possible parse trees, choosing the most likely one. When it encounters an error, it inserts an "ERROR" node into the tree and continues parsing.

```mermaid
graph TD
    SRC2["Source with error"] --> TS["Tree-sitter Parser"]
    TS --> |"Traditional parser"| FAIL["❌ Parse failed — nothing extracted"]
    TS --> |"Tree-sitter"| PARTIAL["✅ Partial CST with ERROR node"]
    PARTIAL --> EXTRACT["Extract valid symbols, skip errors"]

    style FAIL fill:#e74c3c,color:#fff
    style PARTIAL fill:#2ecc71,color:#fff
    style EXTRACT fill:#3498db,color:#fff
```

## Incremental Parsing

When you edit a file, Tree-sitter doesn't re-parse the entire thing. It uses the previous parse tree as context and only re-parses the regions that changed. This makes it fast enough for real-time use in editors.

```mermaid
flowchart LR
    OLD["Previous parse tree"] --> DIFF["Compare with new source"]
    DIFF --> |"Changed region identified"| REPARSE["Re-parse only changed region"]
    REPARSE --> MERGE["Merge new subtree into old tree"]
    MERGE --> NEW["Updated parse tree"]

    style OLD fill:#95a5a6,color:#fff
    style DIFF fill:#f1c40f,color:#333
    style REPARSE fill:#e74c3c,color:#fff
    style MERGE fill:#2ecc71,color:#fff
    style NEW fill:#2ecc71,color:#fff
```

This is especially valuable for Astera's `watch` mode — when you edit a file, only the changed parts are re-analyzed, making re-indexing nearly instant.

## Key Terms

| Term | Meaning |
|------|---------|
| **Tree-sitter** | Parser generator that creates parsers from grammars |
| **Grammar** | Rules defining the syntax of a programming language |
| **CST** | Concrete Syntax Tree — the full structural representation |
| **AST** | Abstract Syntax Tree — simplified tree without punctuation |
| **Error-tolerant** | Can parse code even with syntax errors |
| **Incremental parsing** | Can re-parse only changed parts of a file |
| **Cursor** | Tool for walking through tree nodes |
| **Node kind** | The type of tree node (function_item, struct_item, etc.) |
| **Extractor** | Code that walks the CST and pulls out CPG nodes and edges |
| **GLR parser** | Generalized LR parser that handles ambiguous grammars |
| **ERROR node** | Special node Tree-sitter inserts when it encounters syntax errors |
