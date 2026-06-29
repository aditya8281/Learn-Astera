# astera-impact — Change Impact Analysis

## What Does This Crate Do?

`astera-impact` answers the question: "If I change this function, what else breaks?" It uses graph traversal to find every piece of code that depends on the changed code — directly or transitively.

## How Impact Analysis Works

### Bidirectional BFS (Breadth-First Search)

```mermaid
flowchart TD
    Start["Clicked node:<br/>parseFile()"] --> Forward["Forward BFS<br/>(what does this call?)"]
    Start --> Backward["Backward BFS<br/>(what calls this?)"]

    Forward --> F1["processTokens()"]
    F1 --> F2["buildAST()"]
    F2 --> F3["resolveTypes()"]

    Backward --> B1["indexFile()"]
    B1 --> B2["watchRepository()"]

    style Start fill:#FF6B00,color:#000
    style Forward fill:#00E5CC,color:#000
    style Backward fill:#00E5CC,color:#000
```

**Forward BFS** finds everything the changed code calls (its dependencies).
**Backward BFS** finds everything that calls the changed code (its dependents).

Together, they give you the full impact zone — every file that could be affected.

### Depth Limit

To prevent explosion on large codebases, BFS has a configurable depth limit (default: 3 levels). This means:

- Depth 1: direct callees/callers only
- Depth 2: callees of callees + callers of callers
- Depth 3: three levels deep (usually sufficient)

### Critical Path Analysis

Finds the longest path through the dependency graph — the chain of modules where a change would cascade the furthest:

```mermaid
flowchart LR
    A["config.rs"] --> B["parser.rs"]
    B --> C["resolver.rs"]
    C --> D["storage.rs"]
    D --> E["api.rs"]
    E --> F["frontend.ts"]

    style A fill:#FF6B00,color:#000
    style F fill:#FF4444,color:#FFF
```

Changing `config.rs` could cascade through 5 layers to reach the frontend.

### Cycle Detection

Uses Tarjan's algorithm to find strongly connected components (circular dependencies). If module A depends on B and B depends on A, changing either one is risky — you can't reason about them independently.

## API Endpoints

| Endpoint | What It Returns |
|----------|----------------|
| `POST /api/v1/repos/{id}/impact` | Impact analysis for a given symbol |
| `GET /api/v1/repos/{id}/impact/{sym_id}` | Impact zone of a specific symbol |
| `GET /api/v1/repos/{id}/circular` | List of circular dependencies |

## Key Terms

| Term | Meaning |
|------|---------|
| **Impact analysis** | Finding all code affected by a change |
| **BFS** | Breadth-First Search — level-by-level graph traversal |
| **Critical path** | Longest dependency chain in the graph |
| **Depth limit** | Maximum traversal depth to prevent explosion |
| **Transitive closure** | All nodes reachable from a starting node |
| **SCC** | Strongly Connected Component — circular dependency group |
