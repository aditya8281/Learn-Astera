# What Is Static Analysis?

## The Problem

You have a large codebase with thousands of files. How do you answer questions like:

- "What functions does this function call?"
- "What would break if I change this function?"
- "Are there circular dependencies?"
- "What's the most complex function in the codebase?"

You could read every file manually. That's what developers do. But it takes forever and you miss things.

## Static Analysis: Answering Questions Without Running Code

**Static analysis** means analyzing code without executing it. You read the code, understand its structure, and answer questions.

The word "static" means "without running." You're looking at the code as text, not as a running program.

### Dynamic Analysis (The Alternative)

**Dynamic analysis** means analyzing code while it runs. You execute the program and observe what happens:

```rust
// Dynamic analysis: run this and measure
fn main() {
    let start = std::time::Instant::now();
    process_data(&large_dataset);
    println!("Time: {:?}", start.elapsed());
}
```

Dynamic analysis tells you what **actually** happens. Static analysis tells you what **could** happen.

### Static vs Dynamic Analysis: A Visual Comparison

```mermaid
flowchart LR
    subgraph STATIC["Static Analysis"]
        S1["Read source code"] --> S2["Build graph"] --> S3["Traverse graph"] --> S4["Answer questions"]
    end

    subgraph DYNAMIC["Dynamic Analysis"]
        D1["Run program"] --> D2["Feed inputs"] --> D3["Observe behavior"] --> D4["Answer questions"]
    end

    S1 -- "No execution" --- S4
    D1 -- "Execution required" --- D4

    style STATIC fill:#d4edda,stroke:#28a745,stroke-width:2px
    style DYNAMIC fill:#fff3cd,stroke:#ffc107,stroke-width:2px
```

### Why Static Analysis?

| Approach | Pros | Cons |
|----------|------|------|
| **Dynamic** | Shows real behavior, catches runtime bugs | Slow, can't test all inputs, requires running code |
| **Static** | Fast, checks all code paths, no setup needed | Can't know runtime values, may have false positives |

Astera uses **static analysis** because:

1. **Speed** — analyze millions of lines in seconds
2. **Completeness** — checks all code paths, not just the ones you run
3. **No setup** — just point at a codebase and analyze
4. **Safety** — never executes untrusted code

## What Static Analysis Catches (vs What Only Dynamic Analysis Catches)

Understanding the boundary between static and dynamic analysis helps you know when to use each:

### Things Only Static Analysis Can Catch

| Issue | Why Only Static | Example |
|-------|----------------|---------|
| **Unused imports** | No need to run the code — just check if an import is referenced | `use std::collections::HashMap;` but `HashMap` never appears in code |
| **Dead code** | A function exists but nothing calls it — visible from the call graph | `fn helper()` defined but no edge points to it |
| **Circular dependencies** | A → B → A cycle in the module graph | `mod_a` imports `mod_b`, `mod_b` imports `mod_a` |
| **Architecture violations** | Module A depends on Module B but shouldn't | UI layer importing database layer directly |
| **Naming inconsistencies** | Naming patterns visible across the codebase | Some functions `snake_case`, others `camelCase` |
| **Missing documentation** | Public API without docs — structural, not behavioral | `pub fn important_api()` with no `///` comment |
| **Complexity hotspots** | Deeply nested code, long functions — visible in AST | Function with cyclomatic complexity > 50 |

### Things Only Dynamic Analysis Can Catch

| Issue | Why Only Dynamic | Example |
|-------|----------------|---------|
| **Runtime panics** | Depends on actual execution paths | `unwrap()` on a `None` value at runtime |
| **Memory leaks** | Depends on actual allocation patterns | Allocating in a loop without freeing |
| **Race conditions** | Depends on thread timing | Two threads writing to the same variable simultaneously |
| **Actual performance** | Depends on real data sizes and hardware | Algorithm is O(n²) but n is always small |
| **Network failures** | Depends on external services | API call times out, no retry logic |

### Things Both Can Catch

| Issue | Static Approach | Dynamic Approach |
|-------|----------------|-----------------|
| **Type errors** | Type checker (mypy, rustc) | Runtime TypeError / compile error |
| **Null/None bugs** | Optional type analysis | NullPointerException / panic |
| **Out-of-bounds** | Range checking in analyzer | Index out of bounds error |
| **Wrong argument count** | Signature matching | Runtime argument error |

**The takeaway:** Static analysis is excellent for structural and architectural questions. Dynamic analysis is essential for behavioral and performance questions. Astera focuses on the structural side — which is exactly the kind of analysis that scales to millions of lines of code.

## Types of Static Analysis

### 1. Linting (Style Checking)

```rust
// Clippy (Rust linter) catches this:
let x = 5;
if x == 5 {
    println!("yes");
}
// Warning: this comparison is always true
```

Linters check for code style, common mistakes, and anti-patterns. They're fast and lightweight but don't understand deep semantics.

### 2. Type Checking

```python
# Python type checker catches this:
def add(a: int, b: int) -> int:
    return a + b

result = add("hello", "world")  # Error: str not int
```

Type checkers verify that values flow through the program correctly. They're the most common form of static analysis and catch entire categories of bugs.

### 3. Data Flow Analysis

```rust
// Where does this variable come from?
fn process() {
    let input = read_input();           // defined here
    let data = parse(input);            // used here
    let result = transform(data);       // used here
    save(result);                       // used here
}
```

Astera tracks data flow to answer "where is this variable defined and used?" This is essential for understanding what would break if you change a variable's meaning.

### 4. Call Graph Analysis

```rust
// Who calls whom?
fn main() {
    let data = fetch();      // main calls fetch
    let parsed = parse(data); // main calls parse
    process(parsed);          // main calls process
}

fn fetch() { /* ... */ }
fn parse() { /* ... */ }
fn process() { /* ... */ }
// Call graph: main → fetch, main → parse, main → process
```

Call graph analysis builds a picture of which functions call which. This is the foundation for impact analysis, dead code detection, and understanding code dependencies.

### 5. Impact Analysis

```rust
// What breaks if I change this?
fn calculate_tax(amount: f64) -> f64 {
    amount * 0.08
}

// Impact: every function that calls calculate_tax
// - process_order()
// - generate_invoice()
// - total_cart()
```

Impact analysis starts from a changed element and follows edges outward to find all affected code. It answers "how big is the blast radius?"

## How Astera Does Static Analysis

Astera builds a **Code Property Graph** (CPG) — a unified graph combining:

1. **AST** (structure) — what is nested inside what
2. **Call graph** (calls) — which functions call which
3. **Data flow** (references) — where variables are defined and used

Then it answers questions by traversing this graph:

```mermaid
flowchart LR
    Q["Question: What breaks if I change process()?"]
    BFS["BFS traversal from process()"]
    CALLERS["Find all callers"]
    CHAIN["Find callers' callers"]
    RESULT["Answer: main(), test_main.rs, 3 other functions"]

    Q --> BFS --> CALLERS --> CHAIN --> RESULT

    style Q fill:#3498db,color:#fff
    style RESULT fill:#2ecc71,color:#fff
```

**Why BFS?** Because BFS explores the graph layer by layer, giving you not just "what breaks" but "what breaks first" and "what breaks next" — the exact blast radius at each distance.

## The Analysis Pipeline

When you run `astera index`, Astera executes this pipeline automatically:

```mermaid
flowchart TD
    S["📄 Source Code"]
    D["🔍 [1] Discovery: Find all files"]
    P["🌳 [2] Parsing: Tree-sitter → AST"]
    E["⛏️ [3] Extraction: Walk AST → nodes & edges"]
    R["🔗 [4] Resolution: Connect references to definitions"]
    M["📊 [5] Metrics: Complexity, coupling, importance"]
    B["🚨 [6] Broken Refs: Detect unresolved references"]
    ST["💾 [7] Storage: Save to SQLite"]
    DB["🗄️ Queryable Database"]

    S --> D --> P --> E --> R --> M --> B --> ST --> DB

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

Each step builds on the previous one. The pipeline is designed to be resumable — if indexing is interrupted, Astera can pick up where it left off.

### What Each Stage Does

| Stage | Input | Output | Crate |
|-------|-------|--------|-------|
| **Discovery** | Root directory | List of source files | `astera-discovery` |
| **Parsing** | Source files | AST (Concrete Syntax Tree) per file | `astera-parser` |
| **Extraction** | ASTs | Graph nodes and edges | `astera-parser` |
| **Resolution** | Nodes + edges | Resolved references | `astera-resolver` |
| **Metrics** | Full graph | Complexity scores, importance rankings | `astera-metrics` |
| **Broken Refs** | Unresolved edges | List of broken references | `astera-resolver` |
| **Storage** | All graph data | SQLite database | `astera-storage` |

## What Astera Can Tell You

| Question | How Astera Answers It |
|----------|----------------------|
| "What does this function call?" | Follow outgoing Calls edges |
| "Who calls this function?" | Follow incoming Calls edges |
| "What's the dependency graph?" | Follow Imports/DependsOn edges |
| "What would break if I change X?" | BFS from X, find all affected nodes |
| "Are there circular dependencies?" | Tarjan's SCC algorithm |
| "What's the most complex function?" | Cyclomatic complexity metric |
| "What imports this file?" | Follow incoming Imports edges |
| "Find all functions named 'parse'" | Full-text search on node names |
| "Which modules have the highest coupling?" | Count of incoming + outgoing edges |
| "Is this code well-structured?" | Architecture rule validation |

## Key Terms

| Term | Meaning |
|------|---------|
| **Static analysis** | Analyzing code without running it |
| **Dynamic analysis** | Analyzing code while it runs |
| **Linting** | Checking code style and common mistakes |
| **Type checking** | Verifying types match at compile time |
| **Data flow** | Tracking where variables are defined and used |
| **Call graph** | Graph of which functions call which |
| **Impact analysis** | What would break if something changes |
| **False positive** | Static analysis says there's a bug, but there isn't |
| **False negative** | There's a bug, but static analysis misses it |
| **AST** | Abstract Syntax Tree — structural representation of code |
| **CPG** | Code Property Graph — unified graph combining AST, CFG, and DFG |
| **BFS** | Breadth-First Search — layer-by-layer graph traversal |
