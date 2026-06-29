# astera-metrics — Code Quality Measurements

## What Does This Crate Do?

`astera-metrics` computes code quality measurements for every function, class, and module in the indexed codebase. It answers questions like "which functions are most complex?" "which modules are most tightly coupled?" and "what's the overall maintainability index?"

## Metrics Computed

### Cyclomatic Complexity

Measures how many independent paths a function has — more paths = more complex = harder to test and maintain.

```mermaid
flowchart TD
    Start["Function entry"] --> Decision{"if / else if / match / while"}
    Decision -->|"each branch adds +1"| Count["Complexity count"]
    Count --> Decision
    Decision -->|"no more branches"| End["Total complexity"]

    style Start fill:#FF6B00,color:#000
    style End fill:#00E5CC,color:#000
```

**Scale:**

| Score | Meaning | Example |
|-------|---------|---------|
| 1-10 | Simple, easy to test | `fn add(a, b) { a + b }` |
| 11-20 | Moderate, needs attention | Function with several if/else branches |
| 21-50 | Complex, hard to test | Large switch statement, nested conditionals |
| 50+ | Untestable, must refactor | Spaghetti code |

**Formula:** `M = E - N + 2P` where E = edges, N = nodes, P = connected components in the control flow graph.

### Coupling (Fan-In / Fan-Out)

Measures how connected a module is to other modules:

```mermaid
flowchart LR
    A["Module A"] -->|"calls"| B["Module B"]
    A -->|"calls"| C["Module C"]
    D["Module D"] -->|"calls"| B
    E["Module E"] -->|"calls"| B

    A -.- |"fan-out: 2"| B
    B -.- |"fan-in: 3"| A

    style A fill:#FF6B00,color:#000
    style B fill:#00E5CC,color:#000
```

- **Fan-in (coupling)** — how many other modules call this module. High fan-in = widely used = changes affect many callers
- **Fan-out (dependencies)** — how many other modules this module calls. High fan-out = depends on many = fragile

### Maintainability Index

A composite score combining complexity, lines of code, and coupling:

```
MI = 171 - 5.2 * ln(V) - 0.23 * G - 16.2 * ln(LOC) + 50 * sin(2.4 * CCM)
```

Where V = Halstead volume, G = cyclomatic complexity, LOC = lines of code, CCM = percent of comment lines.

**Scale:** 0-100 (higher is better)

### Tarjan's SCC (Strongly Connected Components)

Detects circular dependencies between modules. A group of modules that all depend on each other forms an SCC:

```mermaid
flowchart TD
    A["Module A"] -->|"imports"| B["Module B"]
    B -->|"imports"| C["Module C"]
    C -->|"imports"| A
    D["Module D"] -->|"imports"| B

    subgraph "SCC: Circular Dependency"
        A
        B
        C
    end

    style A fill:#FF4444,color:#FFF
    style B fill:#FF4444,color:#FFF
    style C fill:#FF4444,color:#FFF
    style D fill:#00E5CC,color:#000
```

Modules A, B, and C form a cycle — changing any one of them could break the others. Astera reports these as warnings.

## How It Works

```mermaid
flowchart TD
    A["Resolved graph<br/>(nodes + edges)"] --> B["Walk each function"]
    B --> C["Build control flow graph<br/>within the function"]
    C --> D["Compute cyclomatic complexity"]
    D --> E["Count fan-in / fan-out<br/>per module"]
    E --> F["Compute maintainability index"]
    F --> G["Run Tarjan's SCC<br/>on module dependency graph"]
    G --> H["Store metrics in<br/>JSON properties blob"]

    style A fill:#1C1C1C,color:#E8E8E8
    style H fill:#FF6B00,color:#000
```

## Key Terms

| Term | Meaning |
|------|---------|
| **Cyclomatic complexity** | Number of independent paths through a function |
| **Fan-in** | How many modules depend on this module |
| **Fan-out** | How many modules this module depends on |
| **Maintainability index** | Composite quality score (0-100) |
| **Halstead volume** | Measure of code complexity based on operators and operands |
| **SCC** | Strongly Connected Component — a group of mutually dependent modules |
| **Control flow graph** | Graph of execution paths within a function |
| **Coupling** | Degree of interdependence between modules |
