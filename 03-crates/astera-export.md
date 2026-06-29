# astera-export — Export & Git Diff Analysis

## What Does This Crate Do?

`astera-export` exports Astera's indexed data to standard formats (JSON, CSV, DOT) and analyzes changes between Git commits. It lets you pipe Astera's analysis into other tools, generate reports, or compare code quality over time.

## Export Formats

### JSON

Full graph export with all nodes, edges, and metadata:

```json
{
  "nodes": [
    { "id": 1, "kind": "Function", "name": "parseFile", "file": "src/parser.ts", "line": 42 }
  ],
  "edges": [
    { "source": 1, "target": 2, "kind": "Calls" }
  ],
  "metadata": {
    "total_nodes": 8432,
    "total_edges": 12891,
    "indexed_at": "2026-06-28T12:00:00Z"
  }
}
```

**Use case:** Import into other analysis tools, custom visualizations, CI/CD pipelines.

### CSV

Flat table format for spreadsheet analysis:

```
id,kind,name,file,line,complexity
1,Function,parseFile,src/parser.ts,42,8
2,Function,buildAST,src/parser.ts,67,15
3,Class,Parser,src/parser.ts,10,3
```

**Use case:** Import into Excel/Google Sheets for team review, generate reports.

### DOT (Graphviz)

Graph description language for visual graph tools:

```dot
digraph G {
    "parseFile" -> "buildAST" [color="#00E5CC"];
    "buildAST" -> "resolveTypes" [color="#00E5CC"];
    "parseFile" -> "processTokens" [color="#00E5CC"];
}
```

**Use case:** Generate visual dependency graphs with Graphviz, embed in documentation.

```mermaid
flowchart LR
    A["Astera Index<br/>(SQLite DB)"] --> B["JSON Export<br/>(full graph)"]
    A --> C["CSV Export<br/>(flat table)"]
    A --> D["DOT Export<br/>(graph visualization)"]
    A --> E["Git Diff Analysis<br/>(commit comparison)"]

    style A fill:#FF6B00,color:#000
    style B fill:#00E5CC,color:#000
    style C fill:#00E5CC,color:#000
    style D fill:#00E5CC,color:#000
    style E fill:#00E5CC,color:#000
```

## Git Diff Analysis

Compares two commits and shows what changed in the code graph:

```mermaid
flowchart TD
    A["Commit A<br/>(baseline)"] --> Differ["Git Diff Analyzer"]
    B["Commit B<br/>(current)"] --> Differ
    Differ --> Changed["Changed files<br/>(diff)"]
    Differ --> Added["Added symbols<br/>(new functions/classes)"]
    Differ --> Removed["Removed symbols<br/>(deleted functions/classes)"]
    Differ --> Impact["Impact report<br/>(what broke?)"]

    Changed --> Report["Combined Report"]
    Added --> Report
    Removed --> Report
    Impact --> Report

    style A fill:#1C1C1C,color:#E8E8E8
    style B fill:#FF6B00,color:#000
    style Report fill:#00E5CC,color:#000
```

**What it detects:**
- Files that changed between commits
- New symbols (functions, classes, variables added)
- Removed symbols (deleted)
- Modified symbols (signature changed, complexity changed)
- Impact zone (what callers are affected)

## CLI Usage

```bash
# Export full graph as JSON
astera export -o graph.json

# Export as CSV
astera export --format csv -o symbols.csv

# Export as DOT (Graphviz)
astera export --format dot -o deps.dot

# Compare two commits
astera export --diff HEAD~5 HEAD -o diff-report.json

# Export only functions with complexity > 20
astera export --filter "kind=Function" --min-complexity 20 -o complex.json
```

## Key Terms

| Term | Meaning |
|------|---------|
| **JSON** | JavaScript Object Notation — structured data format |
| **CSV** | Comma-Separated Values — flat table format |
| **DOT** | Graph description language for Graphviz visualization |
| **Graphviz** | Tool for rendering graph visualizations from DOT files |
| **Git diff** | Comparison between two commits showing changes |
| **Export** | Converting internal data to a standard format |
| **Baseline** | Reference point for comparison (e.g., a previous commit) |
