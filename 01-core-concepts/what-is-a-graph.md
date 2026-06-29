# What Is a Graph? (And Why Code Is One)

## The Basic Idea

A **graph** is just dots connected by lines:

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
```

The dots are called **nodes** (or vertices). The lines are called **edges**. That's it — graphs are just nodes and edges.

Graphs are one of the most fundamental data structures in computer science. They appear everywhere — from social networks to road maps to the code you write every day. Understanding graphs is the key to understanding how Astera works.

## Types of Graphs

### Directed vs Undirected

**Undirected**: edges go both ways (like a road — you can drive either direction):

```mermaid
graph TD
    Alice --- Bob
    Alice --- Charlie
    Bob --- Diana
    Charlie --- Diana
```

**Directed**: edges have an arrow (like a one-way street):

```mermaid
graph TD
    Alice --> Bob
    Charlie --> Alice
    Diana --> Bob
    Charlie --> Diana
```

Astera's code graph is **directed** — a function calling another function is a one-way relationship.

### Weighted vs Unweighted

**Unweighted**: all edges are equal — the relationship either exists or it doesn't.

**Weighted**: edges have a number (distance, cost, strength):

```mermaid
graph TD
    Alice --5--> Bob
    Alice --3--> Charlie
    Bob --7--> Diana
    Charlie --2--> Diana
```

Astera's edges are unweighted — a "calls" edge is just "yes, this function calls that function." But weighted graphs are useful in other contexts: think of a GPS app where edge weights represent driving time between intersections.

## Real-World Graph Examples

| What | Nodes | Edges |
|------|-------|-------|
| **Social network** | People | Friendships |
| **Road map** | Cities | Roads |
| **Web** | Pages | Links |
| **Family tree** | People | Parent→child |
| **Code** | Functions, classes, files | Calls, imports, contains |
| **Neuron network** | Neurons | Synapses |
| **Supply chain** | Warehouses | Shipping routes |

## Code As a Graph

When Astera analyzes code, it builds a graph:

```mermaid
graph TB
    subgraph "src/main.rs"
        F1[File: main.rs]
    end
    subgraph "Functions"
        M[Function: main]
        P[Function: parse]
        PROC[Function: process]
        TS["Function: tree_sitter::parse()"]
        E[Function: extract]
        PL["Function: println!()"]
    end
    subgraph "Variables"
        C[Variable: config]
    end

    F1 -- contains --> M
    F1 -- contains --> P
    F1 -- contains --> PROC
    M -- calls --> P
    M -- calls --> PROC
    M -- uses --> C
    P -- calls --> TS
    P -- calls --> E
    PROC -- calls --> PL
```

The **nodes** are code elements (functions, classes, variables).
The **edges** are relationships (calls, uses, contains).

This is exactly what Astera builds when you run `astera index`. It parses every file, extracts every symbol, and connects them with edges — creating a single, queryable graph of your entire codebase.

## Graph Traversal

**Traversal** means visiting nodes by following edges. Two main approaches:

### Breadth-First Search (BFS)

Visit all neighbors before going deeper — like ripples in a pond:

```mermaid
flowchart TD
    A["🟢 Visit A (Level 0)"]
    B["🟡 Visit B (Level 1)"]
    C["🟡 Visit C (Level 1)"]
    D["🔴 Visit D (Level 2)"]
    E["🔴 Visit E (Level 2)"]
    F["🔴 Visit F (Level 2)"]
    G["🟣 Visit G (Level 3)"]
    H["🟣 Visit H (Level 3)"]

    A --> B
    A --> C
    B --> D
    B --> E
    C --> F
    C --> G
    E --> H

    style A fill:#2ecc71,color:#fff,stroke:#27ae60
    style B fill:#f1c40f,color:#fff,stroke:#f39c12
    style C fill:#f1c40f,color:#fff,stroke:#f39c12
    style D fill:#e74c3c,color:#fff,stroke:#c0392b
    style E fill:#e74c3c,color:#fff,stroke:#c0392b
    style F fill:#e74c3c,color:#fff,stroke:#c0392b
    style G fill:#9b59b6,color:#fff,stroke:#8e44ad
    style H fill:#9b59b6,color:#fff,stroke:#8e44ad
```

**Step-by-step:**
1. Visit A (green) — starting point
2. Visit B and C (yellow) — all neighbors of A
3. Visit D, E, F, G (red) — all neighbors of B and C
4. Visit H (purple) — neighbor of E

Key property: BFS finds the **shortest path** (fewest edges) from the start to any reachable node. That's why GPS apps use it.

### Depth-First Search (DFS)

Go as deep as possible before backtracking — like exploring a maze:

```mermaid
flowchart TD
    A["1️⃣ Visit A"]
    B["2️⃣ Visit B"]
    C["6️⃣ Visit C"]
    D["3️⃣ Visit D"]
    E["4️⃣ Visit E"]
    F["5️⃣ Visit F"]

    A --> B
    A --> C
    B --> D
    B --> E
    D --> F

    style A fill:#2ecc71,color:#fff,stroke:#27ae60
    style B fill:#3498db,color:#fff,stroke:#2980b9
    style C fill:#e67e22,color:#fff,stroke:#d35400
    style D fill:#9b59b6,color:#fff,stroke:#8e44ad
    style E fill:#1abc9c,color:#fff,stroke:#16a085
    style F fill:#e74c3c,color:#fff,stroke:#c0392b
```

**Step-by-step:**
1. Visit A → go to B → go to D → go to F (as deep as possible)
2. Backtrack to D (no more neighbors), backtrack to B → visit E
3. Backtrack to B (done), backtrack to A → visit C

DFS uses less memory than BFS (no need to track the full "frontier") and is great for detecting cycles — if DFS revisits a node that's currently on the call stack, you've found a cycle.

### BFS vs DFS: A Comparison

Both algorithms traverse the same graph, but they do it in fundamentally different orders:

| Property | BFS | DFS |
|----------|-----|-----|
| **Order** | Level by level | Branch by branch |
| **Data structure** | Queue (FIFO) | Stack (LIFO) or recursion |
| **Memory** | O(width) — stores entire frontier | O(depth) — stores current path |
| **Shortest path?** | ✅ Yes (fewest edges) | ❌ No guarantee |
| **Cycle detection** | Possible but less natural | ✅ Natural (track visited on stack) |
| **Best for** | Finding shortest paths, BFS impact | Topological sort, cycle detection |

**When each is used in Astera:**
- **BFS** for **impact analysis** — "What is the closest set of functions affected by this change?"
- **DFS** for **cycle detection** — "Are there circular dependencies in this module?"

### Visual Comparison: BFS vs DFS on the Same Graph

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    A --- D((D))
    B --- E((E))
    B --- F((F))
    C --- G((G))
    D --- H((H))
```

**BFS visit order from A:** A → B, C, D → E, F, G, H

```mermaid
flowchart LR
    A["1️⃣ A"] --> B["2️⃣ B"]
    A --> C["3️⃣ C"]
    A --> D["4️⃣ D"]
    B --> E["5️⃣ E"]
    B --> F["6️⃣ F"]
    C --> G["7️⃣ G"]
    D --> H["8️⃣ H"]

    style A fill:#2ecc71,color:#fff
    style B fill:#3498db,color:#fff
    style C fill:#2ecc71,color:#fff
    style D fill:#3498db,color:#fff
    style E fill:#e74c3c,color:#fff
    style F fill:#3498db,color:#fff
    style G fill:#e74c3c,color:#fff
    style H fill:#e74c3c,color:#fff
```

**DFS visit order from A:** A → B → E → F → C → G → D → H

```mermaid
flowchart LR
    A["1️⃣ A"] --> B["2️⃣ B"]
    A --> C["5️⃣ C"]
    A --> D["7️⃣ D"]
    B --> E["3️⃣ E"]
    B --> F["4️⃣ F"]
    C --> G["6️⃣ G"]
    D --> H["8️⃣ H"]

    style A fill:#2ecc71,color:#fff
    style B fill:#3498db,color:#fff
    style C fill:#e67e22,color:#fff
    style D fill:#9b59b6,color:#fff
    style E fill:#e74c3c,color:#fff
    style F fill:#1abc9c,color:#fff
    style G fill:#f1c40f,color:#fff
    style H fill:#e74c3c,color:#fff
```

Notice how BFS explores the graph in concentric waves while DFS dives down one branch and backtracks. Neither is "better" — they serve different purposes.

## Astera Uses BFS For Impact Analysis

When you ask "what breaks if I change this function?", Astera uses BFS:

```mermaid
flowchart LR
    P["process() ⚠️ CHANGED"]
    M["main()"]
    T["test_main.rs"]
    API["api_handler.rs"]
    WEB["web_routes.rs"]

    M -- "Level 1: caller" --> P
    T -- "Level 1: caller" --> M
    API -- "Level 2: caller" --> M
    WEB -- "Level 3: caller" --> API

    style P fill:#e74c3c,color:#fff,stroke:#c0392b
    style M fill:#f39c12,color:#fff,stroke:#e67e22
    style T fill:#f39c12,color:#fff,stroke:#e67e22
    style API fill:#3498db,color:#fff,stroke:#2980b9
    style WEB fill:#9b59b6,color:#fff,stroke:#8e44ad
```

**Result:** Changing `process()` affects `main()`, `test_main.rs`, `api_handler.rs`, and `web_routes.rs` — and BFS tells you the exact blast radius at each distance level.

## Strongly Connected Components (SCCs) and Tarjan's Algorithm

A **Strongly Connected Component** is a subgraph where every node is reachable from every other node within that component. In plain terms: if you can get from A to B **and** from B to A, they're in the same SCC.

### Why SCCs Matter in Code

When modules form an SCC, they have a circular dependency — they all depend on each other. This is a code smell: it means these modules can't be understood, tested, or deployed independently.

### Tarjan's Algorithm — Finding SCCs

Tarjan's algorithm finds all SCCs in a single DFS pass. It works by tracking when each node was discovered and using a stack to identify groups of nodes that form cycles.

```mermaid
graph TD
    subgraph SCC_1["SCC 1: auth module"]
        A2["auth.rs"]
        B2["tokens.rs"]
    end
    subgraph SCC_2["SCC 2: database module"]
        C2["db.rs"]
        D2["models.rs"]
        E2["queries.rs"]
    end
    subgraph SCC_3["SCC 3: standalone"]
        F2["utils.rs"]
    end

    A2 --> B2
    B2 --> A2
    C2 --> D2
    D2 --> E2
    E2 --> C2
    A2 --> C2
    F2 --> C2

    style SCC_1 fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style SCC_2 fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style SCC_3 fill:#d4edda,stroke:#28a745,stroke-width:2px
```

**Analysis:**
- **SCC 1** (yellow): `auth.rs` and `tokens.rs` have a circular dependency — they can't be separated.
- **SCC 2** (red): `db.rs`, `models.rs`, and `queries.rs` form a 3-node cycle — this is a bigger design problem.
- **SCC 3** (green): `utils.rs` is standalone — no circular dependency, easy to refactor.

Astera uses Tarjan's algorithm (in the `astera-metrics` crate) to detect these automatically.

## Topological Sort

A **topological sort** is an ordering of nodes in a DAG (Directed Acyclic Graph) such that for every directed edge A → B, node A comes before node B. It's the answer to: "In what order should I do things, given dependencies?"

### Example

```mermaid
graph LR
    A["1. Setup project"] --> B["2. Write parser"]
    A --> C["2. Write UI framework"]
    B --> D["3. Build analyzer"]
    C --> D
    D --> E["4. Integration tests"]
    D --> F["4. Documentation"]

    style A fill:#2ecc71,color:#fff
    style B fill:#3498db,color:#fff
    style C fill:#3498db,color:#fff
    style D fill:#e67e22,color:#fff
    style E fill:#9b59b6,color:#fff
    style F fill:#9b59b6,color:#fff
```

**Valid topological orderings:**
1. Setup → Parser → UI → Analyzer → Tests → Docs
2. Setup → UI → Parser → Analyzer → Docs → Tests
3. Setup → Parser → UI → Analyzer → Docs → Tests

**Key insight:** Topological sort is only possible if the graph has no cycles. If your dependency graph has a cycle, you can't order your build steps — which is exactly why circular dependencies are bad.

### When Topological Sort Is Used

- **Build systems:** Determine compilation order (if A depends on B, compile B first)
- **Package managers:** Install dependencies in the right order
- **Task scheduling:** Run tasks only after their prerequisites are done
- **Astera:** Ordering analysis passes that depend on each other

## Cycles in Code

Cycles happen when A depends on B and B depends on A:

```mermaid
graph LR
    A["module_a.rs"] -- "imports" --> B["module_b.rs"]
    B -- "imports" --> A

    style A fill:#e74c3c,color:#fff,stroke:#c0392b
    style B fill:#e74c3c,color:#fff,stroke:#c0392b
```

This is called a **circular dependency** — it's usually a design problem. Astera can detect these using **Tarjan's algorithm** (a clever graph algorithm that finds strongly connected components).

### A More Complex Cycle

Circular dependencies aren't always between just two files. Sometimes entire subsystems form a cycle:

```mermaid
graph LR
    A["auth.rs"] -- "needs" --> B["api.rs"]
    B -- "needs" --> C["db.rs"]
    C -- "needs" --> D["models.rs"]
    D -- "needs" --> A

    style A fill:#e74c3c,color:#fff
    style B fill:#e67e22,color:#fff
    style C fill:#f39c12,color:#fff
    style D fill:#c0392b,color:#fff
```

This is harder to see by reading code but trivial for a graph algorithm. Astera uses BFS to find these cycles and flags them as broken references.

## Connected Components

A **connected component** is a group of nodes where you can reach any node from any other node by following edges. In an undirected graph, disconnected components represent entirely isolated subsystems:

```mermaid
graph LR
    subgraph "Component 1: Auth"
        A1["auth.rs"] --- B1["tokens.rs"]
        B1 --- C1["session.rs"]
    end

    subgraph "Component 2: Database"
        D1["db.rs"] --- E1["models.rs"]
    end

    subgraph "Component 3: Utils"
        F1["helpers.rs"]
    end

    style A1 fill:#3498db,color:#fff
    style B1 fill:#3498db,color:#fff
    style C1 fill:#3498db,color:#fff
    style D1 fill:#e74c3c,color:#fff
    style E1 fill:#e74c3c,color:#fff
    style F1 fill:#2ecc71,color:#fff
```

If these components are in the same codebase, it suggests that the utils module is truly isolated (good for extracting a library), while auth and database are separate subsystems.

## Key Terms

| Term | Meaning |
|------|---------|
| **Graph** | Collection of nodes connected by edges |
| **Node** | A point in a graph (also called vertex) |
| **Edge** | A connection between two nodes |
| **Directed** | Edges have a direction (one-way) |
| **Undirected** | Edges go both ways (two-way) |
| **BFS** | Breadth-First Search — visit neighbors first |
| **DFS** | Depth-First Search — go deep first |
| **Cycle** | A path that returns to its starting node |
| **DAG** | Directed Acyclic Graph — no cycles |
| **Strongly Connected** | Every node reachable from every other node |
| **SCC** | Strongly Connected Component — a maximal set of mutually reachable nodes |
| **Degree** | Number of edges connected to a node |
| **Path** | Sequence of nodes connected by edges |
| **Topological Sort** | Linear ordering of nodes respecting edge directions (only for DAGs) |
| **Connected Component** | Maximal set of nodes reachable from each other |
