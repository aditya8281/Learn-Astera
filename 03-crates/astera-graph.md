# astera-graph: Building the Code Property Graph

## What It Does

**astera-graph** constructs the CPG from parsed data and provides graph algorithms for traversal, cycle detection, and analysis.

> **Note**: In Astera, the graph construction and algorithm logic is split across `astera-metrics` (Tarjan's SCC, complexity, importance) and `astera-impact` (BFS traversal, impact analysis, architecture validation). This document covers the conceptual algorithms regardless of which crate implements them.

Think of the graph as a **city map**. Buildings are nodes (functions, classes, variables). Roads are edges (calls, imports, inheritance). The graph algorithms are different ways of navigating this map: "which buildings can I reach from here?" (BFS), "are there circular roads?" (Tarjan's), "in what order should I visit buildings?" (topological sort).

## Graph Construction

The builder takes parse results and resolution results, then assembles the full graph:

```mermaid
flowchart TD
    PARSE["🌲 Parse Output<br/><i>Vec of Nodes + Vec of Edges<br/>from astera-parser</i>"]
    RESOLVE["🔗 Resolution Results<br/><i>Resolved references,<br/>broken refs, scope chains<br/>from astera-resolver</i>"]
    STORAGE["💾 SQLite Database<br/><i>All nodes, edges, and files<br/>stored by astera-storage</i>"]
    MERGE["🔄 Merge & Deduplicate<br/><i>Combine parse output + resolution<br/>Remove duplicate edges<br/>Assign database IDs</i>"]
    CPG["📊 Code Property Graph<br/><i>Unified graph of:<br/>• AST structure (Contains edges)<br/>• Function calls (Calls edges)<br/>• References (References edges)<br/>• Imports (Imports edges)<br/>• Inheritance (Inherits edges)</i>"]

    PARSE --> MERGE
    RESOLVE --> MERGE
    MERGE --> CPG
    CPG --> STORAGE
```

**What is a CPG?** A Code Property Graph combines three perspectives:
- **AST** (Abstract Syntax Tree): the structure of code — what's inside what
- **CFG** (Control Flow Graph): how execution flows — what calls what
- **DDG** (Data Dependency Graph): how data flows — what references what

By combining all three, you can answer questions like "which functions call a function that reads environment variables?" — a query that requires both call information AND data flow information.

## Algorithms

### Bidirectional BFS (Dependency Subtree)

Used when you double-click a node in the frontend. Finds all callers AND callees up to a depth limit:

```mermaid
flowchart TD
    START["🎯 Starting from: process()"]
    START --> FORWARD["↗️ BFS Forward (callees)"]
    START --> BACKWARD["↙️ BFS Backward (callers)"]

    FORWARD --> F1["process() → Calls → parse()"]
    FORWARD --> F2["process() → Calls → validate()"]
    F1 --> F1A["parse() → Calls → tokenize()"]
    F1 --> F1B["parse() → Calls → build_ast()"]

    BACKWARD --> B1["main() → Calls → process()"]
    BACKWARD --> B2["test_main() → Calls → process()"]
    B1 --> B1A["app::main() → Calls → main()"]

    F1A --> RESULT["📊 Full Dependency Subtree<br/><i>12 nodes, 14 edges<br/>max depth: 3</i>"]
    F1B --> RESULT
    B1A --> RESULT

    style START fill:#e8f5e9
    style RESULT fill:#e3f2fd
```

**How it works**:
1. Start at the target node
2. Follow all `Calls` edges **forward** (who does this function call?)
3. Follow all `Calls` edges **backward** (who calls this function?)
4. Repeat up to `max_depth` (default: 5)
5. Return the complete subtree

**Complexity**: O(V + E) where V = nodes visited, E = edges traversed. With a depth limit of 5, this is bounded by the branching factor^5 — typically a few hundred nodes.

```rust
// From astera-impact: ImpactAnalyzer
pub fn impact_analysis(&self, root_id: i64, max_depth: Option<u32>) -> ImpactResult {
    let max_d = max_depth.unwrap_or(10);
    let mut visited: HashMap<i64, u32> = HashMap::new();
    let mut queue: VecDeque<(i64, u32, Vec<String>)> = VecDeque::new();

    visited.insert(root_id, 0);
    queue.push_back((root_id, 0, Vec::new()));

    while let Some((current, depth, path)) = queue.pop_front() {
        if depth >= max_d { continue; }
        if let Some(neighbors) = self.adjacency.get(&current) {
            for (next, edge_kind) in neighbors {
                if visited.contains_key(next) {
                    // Already visited — might be a cycle
                    continue;
                }
                visited.insert(*next, depth + 1);
                queue.push_back((*next, depth + 1, new_path));
            }
        }
    }
}
```

### Tarjan's Algorithm (Cycle Detection)

Finds strongly connected components — groups of nodes where every node can reach every other node. In code, this means circular dependencies:

```mermaid
flowchart TD
    subgraph SCC1["🔴 SCC 1: Circular"]
        A["module_a<br/>calls module_b"] --> B["module_b<br/>calls module_a"]
        B --> A
    end

    subgraph SCC2["🟡 SCC 2: Circular"]
        C["handler.rs<br/>calls service.rs"] --> D["service.rs<br/>calls handler.rs"]
        D --> C
    end

    subgraph SCC3["🟢 SCC 3: Circular"]
        E["auth.rs<br/>calls user.rs"] --> F["user.rs<br/>calls auth.rs"]
        F --> E
    end

    A -->|"valid import"| C
    D -->|"valid import"| E

    style SCC1 fill:#ffcdd2
    style SCC2 fill:#fff9c4
    style SCC3 fill:#c8e6c9
```

**How Tarjan's works** (simplified):

1. Do a DFS (depth-first search) from each unvisited node
2. Track each node's discovery time and "low link" value
3. A node's low link = smallest discovery time reachable from it
4. When a node's low link equals its discovery time, it's the root of an SCC
5. Pop all nodes in the SCC from the stack

**Complexity**: O(V + E) — linear in the size of the graph. This is optimal because you must visit every node and edge at least once.

**Why it matters**: Circular dependencies are a code smell. They make code harder to test, harder to understand, and can cause infinite loops. Tarjan's algorithm finds ALL circular dependencies in one pass.

```rust
// From astera-metrics: find_circular_dependencies
fn find_sccs(nodes: &[Node], edges: &[Edge]) -> Vec<Vec<i64>> {
    let mut state = TarjanState {
        index: 0,
        stack: Vec::new(),
        indices: HashMap::new(),
        lowlinks: HashMap::new(),
        on_stack: HashMap::new(),
        sccs: Vec::new(),
    };

    // Build adjacency list
    // Run Tarjan's from each unvisited node
    // Return SCCs with more than one node (actual cycles)
}
```

### Topological Sort (Layer Analysis)

Orders nodes so dependencies come before dependents. This tells you the correct order to compile, test, or deploy:

```mermaid
flowchart TD
    L0["Layer 0: Foundation<br/><i>astera-core</i><br/>No dependencies on other crates"]
    L1["Layer 1: Leaf Services<br/><i>astera-discovery</i><br/><i>astera-storage</i><br/>Only depend on astera-core"]
    L2["Layer 2: Analysis Engines<br/><i>astera-parser</i> (core + discovery)<br/><i>astera-resolver</i> (core + parser)<br/><i>astera-metrics</i> (core + storage)<br/><i>astera-plugins</i> (core)<br/><i>astera-export</i> (core + storage)"]
    L3["Layer 3: High-Level Analysis<br/><i>astera-impact</i> (core + metrics)<br/><i>astera-watcher</i> (core + discovery + parser)"]
    L4["Layer 4: Application<br/><i>astera-api</i> (core + storage + metrics + impact)<br/><i>astera binary</i> (everything)"]

    L0 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4

    style L0 fill:#c8e6c9
    style L1 fill:#dcedc8
    style L2 fill:#fff9c4
    style L3 fill:#ffe0b2
    style L4 fill:#ffcdd2
```

**How it works**:
1. Find all nodes with no incoming edges (foundations) → Layer 0
2. Remove them, find new nodes with no incoming edges → Layer 1
3. Repeat until all nodes are assigned

**Complexity**: O(V + E) using Kahn's algorithm (BFS-based) or DFS-based approach.

**Why it matters**: This tells you which crates can be compiled in parallel (same layer), and which must wait for others (higher layers). It also reveals architectural health — if layer 3 depends on layer 0 directly, that's fine. If layer 0 depends on layer 4, something is wrong.

### BFS Impact Analysis

Finds all code affected by a change to a specific function:

```mermaid
flowchart LR
    CHANGE["🔴 Changed: calculate_tax()"]
    L1["Level 1<br/><i>process_order()<br/>calls calculate_tax</i>"]
    L2["Level 2<br/><i>main()<br/>calls process_order</i>"]
    L3["Level 3<br/><i>test_main()<br/>calls main</i>"]
    L4["Level 4<br/><i>deploy_script()<br/>calls test_main</i>"]

    CHANGE --> L1 --> L2 --> L3 --> L4

    RESULT["📊 Impact Zone:<br/>4 functions affected<br/>4 levels deep<br/>Max depth reached: 4"]

    L4 --> RESULT

    style CHANGE fill:#ffcdd2
    style RESULT fill:#e3f2fd
```

**Real-world example**:

```rust
// Changed function
fn calculate_tax(amount: f64) -> f64 {
    amount * 0.08  // tax rate changed from 0.07 to 0.08
}

// Level 1: directly calls calculate_tax
fn process_order(order: Order) -> f64 {
    let subtotal = order.items.iter().map(|i| i.price).sum();
    let tax = calculate_tax(subtotal);  // ← affected
    subtotal + tax
}

// Level 2: calls process_order
fn main() {
    let total = process_order(current_order);  // ← affected
    println!("Total: {}", total);
}

// Level 3: calls main (in tests)
#[test]
fn test_total() {
    main();  // ← affected
}
```

**Complexity**: O(V + E) per BFS pass. With a depth limit, it's bounded.

**Two directions**:
- **Forward impact** (who do I affect?): Follow `Calls` edges forward. "If I change this function, who breaks?"
- **Reverse impact** (what affects me?): Follow `Calls` edges backward. "What functions call this one?"

### Critical Path (Shortest Path)

Finds the shortest path between two functions via BFS:

```mermaid
flowchart LR
    A["main()"] -->|"Calls"| B["process()"]
    A -->|"Calls"| C["validate()"]
    B -->|"Calls"| D["save()"]
    C -->|"Calls"| D
    B -->|"Calls"| E["transform()"]
    E -->|"Calls"| D

    style A fill:#c8e6c9
    style D fill:#ffcdd2
```

Shortest path from `main()` to `save()`: `main() → process() → save()` (2 hops).
Not: `main() → validate() → save()` (also 2 hops, but different path).

**Complexity**: O(V + E) — BFS guarantees shortest path in unweighted graphs.

### Architecture Rule Validation

Validates that code respects layering constraints:

```rust
// Example rule: UI must not depend on Storage
ArchitectureRule {
    name: "ui_independence".into(),
    layer: "ui".into(),
    allowed_dependencies: vec!["service".into(), "core".into()],
    patterns: vec!["src/ui/**".into()],
}
```

The validator checks every `DependsOn` edge:
1. Map each file to its layer(s) using glob patterns
2. For each edge, check if the source layer is allowed to depend on the target layer
3. If not → violation

**Complexity**: O(R × F × E) where R = rules, F = files, E = edges. Typically small.

## Key Terms

| Term | Meaning |
|------|---------|
| **CPG** | Code Property Graph — unified graph of AST + calls + data flow |
| **BFS** | Breadth-First Search — level-by-level traversal (O(V+E)) |
| **DFS** | Depth-First Search — go-deep-first traversal (O(V+E)) |
| **Tarjan's** | Algorithm for finding cycles (strongly connected components) in O(V+E) |
| **Topological sort** | Order nodes so dependencies come first (O(V+E)) |
| **SCC** | Strongly Connected Component — group of mutually reachable nodes |
| **Impact analysis** | Find all code affected by a change (BFS with depth limit) |
| **Critical path** | Shortest path between two nodes (BFS in unweighted graph) |
| **Transitive closure** | All nodes reachable from a starting node |
| **Forward impact** | "If I change X, who breaks?" (follows Calls edges forward) |
| **Reverse impact** | "What calls X?" (follows Calls edges backward) |
| **Adjacency list** | Map from node → list of neighbors (how graphs are stored in memory) |
