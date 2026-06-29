# Learn Astera: Complete Learning Guide

This folder teaches you everything about the Astera project — from absolute basics to interview-ready knowledge. No programming background required.

## How to Use This Guide

**Read in order.** Each section builds on the previous one. Skip ahead only if you already know the topic.

**Total reading time:** ~4-6 hours for thorough reading.

## Visual Learning

Every file uses **Mermaid diagrams** — rendered as interactive flowcharts, graphs, sequence diagrams, and ER diagrams in any Markdown viewer (GitHub, VS Code, etc.). These diagrams replace all plain-text ASCII art with proper visual representations of:

- **Flowcharts** — pipelines, decision trees, data flow
- **Graphs** — crate dependencies, code relationships, component trees
- **Sequence diagrams** — HTTP request lifecycle, WebSocket protocol, CLI execution
- **ER diagrams** — database schema with foreign key relationships
- **Class diagrams** — type relationships and shared interfaces

---

## Reading Order

### Phase 1: Absolute Basics (Start Here)

If you've never programmed, start here. If you have experience, skip to Phase 2.

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 1 | `00-foundations/what-is-programming.md` | What programming is, in plain language | 15 min |

### Phase 2: Technology Foundations

Understand the tools Astera is built with.

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 2 | `00-foundations/what-is-rust.md` | Why Rust, ownership, borrowing, traits | 30 min |
| 3 | `00-foundations/what-are-crates.md` | Cargo, packages, workspaces | 20 min |
| 4 | `00-foundations/what-is-a-database.md` | SQLite, SQL, FTS5 | 25 min |
| 5 | `00-foundations/what-is-tokio.md` | Async runtime, task scheduling, concurrency | 25 min |
| 6 | `00-foundations/what-is-rayon.md` | Parallel processing, work-stealing, par_iter | 20 min |
| 7 | `00-foundations/what-is-axum.md` | HTTP framework, routing, extractors, Tower | 25 min |

### Phase 3: Core Concepts

Understand the ideas behind Astera.

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 8 | `01-core-concepts/what-is-a-graph.md` | Nodes, edges, BFS, DFS, cycles | 20 min |
| 9 | `01-core-concepts/what-is-static-analysis.md` | Analyzing code without running it | 20 min |
| 10 | `01-core-concepts/what-is-tree-sitter.md` | Parsing code into syntax trees | 25 min |
| 11 | `01-core-concepts/what-is-a-code-property-graph.md` | The unified graph model | 20 min |

### Phase 4: Architecture

Understand how Astera is put together.

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 12 | `02-architecture/how-astera-works.md` | End-to-end pipeline | 25 min |
| 13 | `02-architecture/crate-dependency-graph.md` | How 12 crates relate | 15 min |
| 14 | `02-architecture/data-flow.md` | How data moves through the system | 20 min |

### Phase 5: Crate Deep-Dives

Understand what each crate does and why it exists.

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 12 | `03-crates/astera-core.md` | Shared types and configuration | 10 min |
| 13 | `03-crates/astera-parser.md` | Tree-sitter integration, extraction | 15 min |
| 14 | `03-crates/astera-storage.md` | SQLite operations, schema | 15 min |
| 15 | `03-crates/astera-resolver.md` | Reference resolution, broken refs | 15 min |
| 16 | `03-crates/astera-graph.md` | Graph construction, algorithms | 10 min |
| 17 | `03-crates/astera-api.md` | REST API, WebSocket | 15 min |
| 18 | `03-crates/astera-discovery.md` | File finding, language classification | 10 min |
| 19 | `03-crates/astera-metrics.md` | Complexity, coupling, maintainability | 10 min |
| 20 | `03-crates/astera-impact.md` | Change impact analysis, BFS traversal | 10 min |
| 21 | `03-crates/astera-plugins.md` | Plugin system, WASM, pattern checker | 10 min |
| 22 | `03-crates/astera-export.md` | JSON/CSV/DOT export, git diff analysis | 10 min |
| 23 | `03-crates/astera-watcher.md` | File watching, incremental updates | 10 min |

### Phase 6: API & Frontend

Understand how users interact with Astera.

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 24 | `04-api/rest-api-explained.md` | HTTP, REST, endpoints | 20 min |
| 25 | `04-api/websocket-explained.md` | Real-time updates | 15 min |
| 26 | `05-frontend/react-explained.md` | Components, state, effects | 25 min |
| 27 | `05-frontend/canvas-2d-explained.md` | Graph visualization | 20 min |
| 28 | `05-frontend/state-management.md` | React Query + Zustand | 15 min |

### Phase 7: Quality & Design

Understand how quality is maintained.

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 29 | `06-testing/unit-tests.md` | Writing and running tests | 20 min |
| 30 | `06-testing/clippy-and-formatting.md` | Code quality enforcement | 10 min |
| 31 | `07-design/design-tokens.md` | Visual design system | 15 min |
| 32 | `07-design/OLED-black-rationale.md` | Why #0D0D0D | 5 min |

### Phase 8: Reference & Interview Prep

| # | File | What You'll Learn | Time |
|---|------|-------------------|------|
| 33 | `08-glossary/glossary.md` | Every term defined | Reference |
| 34 | `09-interview/interview-qa.md` | Q&A for interviews | 30 min |

---

## Quick Start (If Short on Time)

If you only have 1 hour, read these 5 files:

1. `00-foundations/what-is-rust.md` — Why Rust
2. `01-core-concepts/what-is-a-code-property-graph.md` — The core idea
3. `02-architecture/how-astera-works.md` — How it all fits together
4. `03-crates/astera-parser.md` — The most important crate
5. `09-interview/interview-qa.md` — Interview prep

---

## After Reading

You should be able to answer:

- **What is Astera?** A local-first static analysis engine with a Code Property Graph
- **Why Rust?** Tree-sitter native bindings, performance, memory safety
- **Why SQLite?** Zero setup, single file, fast enough, portable
- **What is a CPG?** Unified graph of AST + call graph + data flow
- **How does parsing work?** Tree-sitter → CST → extract nodes/edges
- **How does resolution work?** Definition map → match references → detect broken refs
- **How does the API work?** Axum HTTP server with REST endpoints + WebSocket
- **How does the frontend work?** React + Canvas 2D force-directed graph
- **Why OLED black?** OLED efficiency, contrast, surface hierarchy
- **What are the trade-offs?** Every technology choice has pros and cons — you should know them

---

## File Structure

```mermaid
graph TD
    ROOT["learnAstera/<br/>You are here"]
    F00["00-foundations/"]
    F01["01-core-concepts/"]
    F02["02-architecture/"]
    F03["03-crates/"]
    F04["04-api/"]
    F05["05-frontend/"]
    F06["06-testing/"]
    F07["07-design/"]
    F08["08-glossary/"]
    F09["09-interview/"]

    ROOT --> F00
    ROOT --> F01
    ROOT --> F02
    ROOT --> F03
    ROOT --> F04
    ROOT --> F05
    ROOT --> F06
    ROOT --> F07
    ROOT --> F08
    ROOT --> F09

    F00 --> P00["what-is-programming.md"]
    F00 --> P01["what-is-rust.md"]
    F00 --> P02["what-are-crates.md"]
    F00 --> P03["what-is-a-database.md"]
    F00 --> P03a["what-is-tokio.md"]
    F00 --> P03b["what-is-rayon.md"]
    F00 --> P03c["what-is-axum.md"]

    F01 --> P04["what-is-a-graph.md"]
    F01 --> P05["what-is-static-analysis.md"]
    F01 --> P06["what-is-tree-sitter.md"]
    F01 --> P07["what-is-a-code-property-graph.md"]

    F02 --> P08["how-astera-works.md"]
    F02 --> P09["crate-dependency-graph.md"]
    F02 --> P10["data-flow.md"]

    F03 --> P11["astera-core.md"]
    F03 --> P12["astera-parser.md"]
    F03 --> P13["astera-storage.md"]
    F03 --> P14["astera-resolver.md"]
    F03 --> P15["astera-graph.md"]
    F03 --> P16["astera-api.md"]
    F03 --> P17["astera-discovery.md"]

    F04 --> P18["rest-api-explained.md"]
    F04 --> P19["websocket-explained.md"]

    F05 --> P20["react-explained.md"]
    F05 --> P21["canvas-2d-explained.md"]
    F05 --> P22["state-management.md"]

    F06 --> P23["unit-tests.md"]
    F06 --> P24["clippy-and-formatting.md"]

    F07 --> P25["design-tokens.md"]
    F07 --> P26["OLED-black-rationale.md"]

    F08 --> P27["glossary.md"]
    F09 --> P28["interview-qa.md"]

    style ROOT fill:#FF6B00,color:#000
    style F00 fill:#1C1C1C,color:#E8E8E8
    style F01 fill:#1C1C1C,color:#E8E8E8
    style F02 fill:#1C1C1C,color:#E8E8E8
    style F03 fill:#1C1C1C,color:#E8E8E8
    style F04 fill:#1C1C1C,color:#E8E8E8
    style F05 fill:#1C1C1C,color:#E8E8E8
    style F06 fill:#1C1C1C,color:#E8E8E8
    style F07 fill:#1C1C1C,color:#E8E8E8
    style F08 fill:#1C1C1C,color:#E8E8E8
    style F09 fill:#1C1C1C,color:#E8E8E8
```

**Total: 33 files, covering every technology and concept in the Astera project.**

Every file contains **Mermaid diagrams** for visual learning — flowcharts, graphs, sequence diagrams, ER diagrams, and class diagrams. These render automatically in GitHub, VS Code (with Mermaid extension), and most Markdown viewers.
