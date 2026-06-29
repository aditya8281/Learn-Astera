# Interview Q&A: Astera Project

This guide prepares you to answer interview questions about the Astera project. Each question includes a clear answer you can use or adapt.

---

## General Project Questions

### Q: What is Astera?

**A:** Astera is a local-first static analysis engine. It parses code repositories into a queryable Code Property Graph (CPG) — a unified data structure combining the abstract syntax tree, call graph, and data flow graph. It's a single binary with an embedded web UI, built in Rust with a React frontend.

**Quick architecture overview:**

```mermaid
flowchart LR
    CLI["CLI<br/>(clap)"] --> Core["Core Engine"]
    Core --> Discovery["Discovery<br/>(file walk)"]
    Core --> Parser["Parser<br/>(tree-sitter)"]
    Core --> Resolver["Resolver<br/>(references)"]
    Core --> Storage["Storage<br/>(SQLite)"]
    Core --> Metrics["Metrics<br/>(complexity)"]
    Core --> Impact["Impact<br/>(BFS analysis)"]
    Core --> API["API<br/>(Axum)"]
    API --> Frontend["Frontend<br/>(React + Canvas 2D)"]
    API --> WS["WebSocket<br/>(live updates)"]

    style Core fill:#FF6B00,color:#000
    style API fill:#00E5CC,color:#000
    style Frontend fill:#1C1C1C,color:#E8E8E8
```

---

### Q: Why did you choose Rust?

**A:** Three reasons:
1. **Tree-sitter has native Rust bindings** — the best integration of any language
2. **Performance** — Rust is 10-100x faster than Python for parsing and graph operations, with no garbage collector pauses
3. **Memory safety** — Rust's ownership system prevents crashes, buffer overflows, and use-after-free bugs at compile time, which matters when parsing untrusted code from many repositories

**Follow-up**: "What about Rust's learning curve?"
**Answer**: The borrow checker is the steepest part, but once it clicks, it prevents entire categories of bugs. The compiler is your best friend — if it compiles, it usually works. And `cargo clippy` catches the rest.

---

### Q: Why SQLite instead of PostgreSQL or Neo4j?

**A:** Zero setup. The entire index is one file (`index.db`). No server to install, configure, or maintain. You can copy it to another machine and it just works. For the scale we handle (millions of nodes), SQLite with B-tree indexes is fast enough, and FTS5 gives us full-text search. A graph database like Neo4j would be more natural for graph queries but requires a separate server, adds deployment complexity, and is overkill for single-machine use.

**Follow-up**: "What if the index gets too big for SQLite?"
**Answer**: SQLite handles databases up to 281 TB. For a code analysis tool, even the largest monorepo would be a few GB. We're nowhere near SQLite's limits.

---

### Q: Why a workspace with 12 crates instead of one big crate?

**A:** Separation of concerns. Each crate has one job (parsing, storage, API, etc.). This means:
- **Compilation speed** — changing the API crate only recompiles the API, not the parser
- **Testability** — you can test the parser independently of storage
- **Reusability** — other projects could use `astera-parser` alone
- **Clarity** — you know exactly where to look when something breaks

**Follow-up**: "How do you manage dependencies between crates?"
**Answer**: Strict layering. Core types flow down, never up. Changing the API doesn't recompile the parser.

---

### Q: What is a Code Property Graph?

**A:** A CPG is a single unified graph that combines three traditional code analysis views:
1. **Abstract Syntax Tree (AST)** — the structure of the code (what's nested inside what)
2. **Call Graph** — which functions call which
3. **Data Flow Graph** — where variables are defined and used

Nodes represent code elements (files, functions, classes, variables). Edges represent relationships (calls, imports, contains, references). This lets you answer complex questions like "What would break if I change this function?" with a single graph traversal.

---

### Q: Why tree-sitter instead of writing your own parser?

**A:**
| Approach | Pros | Cons |
|----------|------|------|
| Regex | Simple | Can't handle nested structures, breaks on edge cases |
| Hand-written parser | Full control | Massive effort, error-prone, hard to maintain |
| Tree-sitter | Battle-tested, error-tolerant, fast, multi-language | Learning curve, grammar dependency |

Tree-sitter is used by GitHub, Neovim, Zed, and Helix. It parses millions of lines per second, handles syntax errors gracefully (critical for real codebases), and supports 100+ languages. We use 8.

---

## Technical Deep-Dive Questions

### Q: How does the indexing pipeline work?

**A:** Seven stages:

```mermaid
sequenceDiagram
    participant FS as Filesystem
    participant Disc as Discovery
    participant Parse as Parser
    participant Res as Resolver
    participant Met as Metrics
    participant Store as Storage
    participant WS as WebSocket

    FS->>Disc: Walk directory
    Disc->>Disc: Respect .gitignore, classify by language
    Disc->>Parse: File paths + languages

    loop For each file (parallel via rayon)
        Parse->>Parse: Tree-sitter parse → CST
        Parse->>Parse: Extract symbols + relationships
    end

    Parse->>Res: Nodes + edges
    Res->>Res: Match references to definitions
    Res->>Res: Detect broken refs (UnresolvedCall, DeadImport)
    Res->>Met: Resolved graph

    Met->>Met: Complexity, coupling, importance scores
    Met->>Store: Enriched nodes + edges

    Store->>Store: Batch INSERT into SQLite
    Store->>WS: Broadcast index_completed
```

---

### Q: How does reference resolution work?

**A:** It's heuristic, not perfect:
1. Build a definition map (name → node_id) from all function/class/variable nodes
2. For each `References` edge, look up the name in the definition map
3. For each `Calls` edge, find the function being called
4. For each import statement, resolve the module path
5. Anything not found becomes a `BrokenRef` (UnresolvedCall, DeadImport, or UnresolvedRef)

Full type-resolution for all languages is NP-hard. Heuristics work for 90% of cases and run in milliseconds.

---

### Q: How does the dependency subtree (double-click) work?

**A:** Bidirectional BFS (Breadth-First Search):
1. Start at the clicked node
2. BFS forward: find all callees (functions this node calls), up to max depth
3. BFS backward: find all callers (functions that call this node), up to max depth
4. Deduplicate edges, collect all visited nodes
5. Return the subgraph to the frontend

This gives you the full impact zone — not just flat children, but the entire recursive dependency tree.

---

### Q: How does the file watcher work?

**A:** Uses the `notify` crate with a debouncer:
1. File system events are captured (create, modify, delete)
2. Events are debounced (500ms window) to batch rapid changes (like git pull)
3. Changed file paths are collected
4. Hash comparison determines which files actually changed
5. Only changed files are re-parsed
6. Stale nodes/edges are removed, new ones inserted
7. WebSocket broadcasts progress to connected clients

---

### Q: How do broken references get detected?

**A:** After parsing and basic resolution, the resolver calls `find_unresolved_refs()`:
1. Builds a definition map from all declaration nodes
2. Checks every `References` edge — if the target name isn't in the map, it's an UnresolvedRef
3. Checks every `Calls` edge — if the function name isn't in the map, it's an UnresolvedCall
4. Checks every `Import` node — if the imported module doesn't exist, it's a DeadImport
5. Results are stored in the `broken_refs` table and served via `GET /api/broken-refs`

---

### Q: How does the force-directed graph layout work?

**A:** Physics simulation:
1. Nodes repel each other (like magnets)
2. Edges attract connected nodes (like springs)
3. A centering force keeps the graph from drifting
4. Simulation runs until forces balance (convergence)
5. Canvas 2D redraws at 60fps during simulation

The layout is computed on the backend (force-directed algorithm) and sent to the frontend as node positions. The frontend renders using Canvas 2D for performance (handles 10K+ nodes).

---

## Architecture Questions

### Q: Explain the crate dependency graph.

**A:** Five layers:

```mermaid
graph TD
    subgraph "Layer 4: Binary"
        Bin["astera<br/>(CLI entry point)"]
    end
    subgraph "Layer 3: Delivery"
        API["astera-api<br/>(HTTP + WebSocket)"]
        CLI["astera-cli<br/>(commands)"]
        Export["astera-export<br/>(JSON, CSV, DOT)"]
        Watcher["astera-watcher<br/>(file watching)"]
    end
    subgraph "Layer 2: Analysis"
        Parser["astera-parser<br/>(tree-sitter)"]
        Resolver["astera-resolver<br/>(references)"]
        Metrics["astera-metrics<br/>(complexity)"]
        Impact["astera-impact<br/>(BFS analysis)"]
    end
    subgraph "Layer 1: Infrastructure"
        Discovery["astera-discovery<br/>(file walk)"]
        Storage["astera-storage<br/>(SQLite)"]
    end
    subgraph "Layer 0: Foundation"
        Core["astera-core<br/>(shared types)"]
    end

    Bin --> API
    Bin --> CLI
    API --> Parser
    API --> Resolver
    API --> Metrics
    API --> Impact
    API --> Storage
    CLI --> Parser
    CLI --> Storage
    Export --> Parser
    Watcher --> Storage
    Parser --> Discovery
    Parser --> Core
    Resolver --> Storage
    Metrics --> Core
    Impact --> Core
    Discovery --> Core
    Storage --> Core

    style Core fill:#FF6B00,color:#000
    style Bin fill:#00E5CC,color:#000
```

This layering means changing the API doesn't recompile the parser, and the core types are shared consistently.

---

### Q: Why Canvas 2D instead of Three.js or SVG?

**A:**
| Approach | Pros | Cons |
|----------|------|------|
| **SVG** | Easy interaction, DOM-based | Slow at 1000+ nodes (each node is a DOM element) |
| **Three.js (3D)** | Visually impressive | Unnecessary for 2D graphs, harder to read labels, performance overhead |
| **Canvas 2D** | Fast at 10K+ nodes, simple, sufficient | Manual hit-testing, no DOM events on nodes |

For code visualization, 2D is clearer than 3D (labels are readable, no occlusion). Canvas gives us the performance we need for large codebases without the complexity of WebGL.

---

### Q: How does the REST API handle errors?

**A:** Consistent error format:
```json
{
    "error": {
        "code": "SYMBOL_NOT_FOUND",
        "message": "Symbol with id 12345 not found"
    }
}
```
Every endpoint returns this structure on failure. The `code` is machine-readable (for programmatic handling), the `message` is human-readable. HTTP status codes match (404 for not found, 500 for server errors, 400 for bad requests).

---

### Q: How does React Query help with data fetching?

**A:** It handles four concerns:
1. **Caching** — if you request the same data twice, it returns from cache (instant)
2. **Loading states** — provides `isLoading` so you can show spinners
3. **Error states** — provides `error` so you can show error messages
4. **Background refetching** — stale data is refreshed automatically

Without React Query, you'd manually manage loading/error states, cache invalidation, and retry logic for every API call.

---

## Design Questions

### Q: Why OLED black (#0D0D0D) instead of dark gray?

**A:** Three reasons:
1. **OLED efficiency** — near-black pixels consume almost no power on OLED screens
2. **Contrast** — text pops clearly against near-black without the halation (glowing effect) you get with pure #000000
3. **Surface hierarchy** — cards at #141414 and elevated elements at #1C1C1C create depth through shade differences, not shadows

---

### Q: Why deep orange as the accent color?

**A:** Orange is:
- **Warm** — matches the "living codebase" feel
- **High-contrast** — pops against OLED black
- **Not blue/purple** — avoids the AI/SaaS cliché
- **Functional** — reserved for primary actions and selection, so when you see it, it matters

---

### Q: Why is the accent color limited to 2% of the interface?

**A:** Restrained color strategy. 90% is black/gray, 8% is text, 2% is accent. This means:
- The interface feels calm and focused
- Accent color has maximum impact when it appears
- It avoids the "rainbow vomit" problem where everything competes for attention
- It follows the product register principle: design serves the tool, not the other way around

---

## Process Questions

### Q: How do you ensure code quality?

**A:** Three layers:
1. **Clippy** — zero warnings enforced in CI (`cargo clippy --workspace -- -D warnings`)
2. **rustfmt** — all code formatted consistently (`cargo fmt --check`)
3. **154+ tests** — unit tests in every crate, covering parsing, storage, resolution, graph algorithms, metrics

---

### Q: How do you handle performance with large codebases?

**A:** Several strategies:
- **Parallel parsing** via rayon (8 threads)
- **SQLite indexes** on frequently queried columns
- **FTS5** for full-text search (BM25 ranking)
- **Canvas 2D** for rendering (handles 10K+ nodes)
- **Spatial indexing** in the frontend (only draw visible nodes)
- **Level of detail** (zoomed out = dots, zoomed in = full nodes)

---

### Q: What would you improve next?

**A:** Based on the roadmap:
- **Incremental updates** — currently full re-index on changes; incremental would be faster
- **More languages** — C/C++, Java extractors
- **Architecture rule engine** — validate layering constraints
- **Plugin system** — WASM-based custom analyzers
- **Export formats** — JSON, GraphML, DOT, CSV

---

## Behavioral Questions

### Q: Tell me about a challenging technical decision you made.

**A:** The biggest challenge was choosing between a graph database (Neo4j) and SQLite. Neo4j would be more natural for graph queries, but it adds deployment complexity (separate server, JVM dependency). I chose SQLite because Astera is local-first — the entire index is one file you can copy, share, or delete. For the scale we handle (millions of nodes), SQLite with proper indexes is fast enough. The trade-off is that complex graph queries require multiple SQL joins, but that's acceptable for the simplicity gain.

**Follow-up**: "Would you change anything?"
**Answer**: In hindsight, I'd add a query abstraction layer earlier. Right now, graph queries are spread across the storage crate. A dedicated query builder would make it easier to optimize and test.

---

### Q: How do you prioritize what to build?

**A:** I follow the "walking skeleton" approach: get the simplest version working end-to-end, then flesh it out. For Astera, that meant: parse → store → serve → render. Each step proved the architecture worked before adding complexity. The force-directed layout was the last major feature because it required the full pipeline to be working.

---

### Q: What would you do differently if you started over?

**A:** Three things:
1. **Start with tests earlier** — I wrote tests as I went, but testing the integration between crates earlier would have caught some bugs sooner
2. **Design the schema more carefully** — the SQLite schema evolved over time, and some columns could be better indexed
3. **Add more documentation** — the architecture is clear in my head, but writing it down earlier would help future contributors

---

### Q: How do you handle scope creep?

**A:** The roadmap helps. I keep a prioritized list of features and resist the urge to add "just one more thing" before shipping. The plugin system is on the roadmap for later — I could have built it now, but it would delay the core functionality. The key is knowing what's essential for the MVP vs. what's nice-to-have.

---

## Technology Deep-Dive Questions

### Q: How does Tokio work in Astera?

**A:** Tokio is the async runtime that powers Astera's HTTP server and file watching. It provides three things:
1. **Executor** — runs async tasks. When Axum receives an HTTP request, Tokio's executor runs the handler function
2. **Reactor** — monitors I/O events (new connections, file changes). When a file changes, the reactor notifies the watcher task
3. **Scheduler** — distributes tasks across threads using work-stealing. If one thread is busy with a slow database query, other threads pick up its pending tasks

Astera uses the multi-threaded runtime (`tokio::runtime::Runtime`), not the current-thread runtime, because the API server handles concurrent requests from multiple browser tabs.

**Follow-up**: "Why not use threads instead of async?"
**Answer**: Threads are expensive — each thread uses ~2MB of stack memory, and switching between threads costs ~1-10 microseconds. Async tasks use ~100 bytes of stack and switch in ~100 nanoseconds. For a web server handling many concurrent connections, async is 10-100x more memory efficient. For CPU-bound work (parsing), threads are still better — that's why we use rayon for parsing but Tokio for the API.

---

### Q: How does rayon help with performance?

**A:** Rayon provides automatic parallelism for CPU-bound work. Astera's indexing pipeline uses rayon to parse files in parallel across all CPU cores.

The key insight is work-stealing: instead of statically assigning files to threads (which leaves some threads idle while others are overloaded), rayon uses a distributed queue system. Each thread has its own local queue of files to parse. When a thread finishes its queue, it steals tasks from other threads' queues. This means:

- On a 4-core machine, all 4 cores are utilized
- No thread sits idle while others are busy
- The load balance adjusts dynamically as files of different sizes are parsed

We use `.par_iter()` on the file list, and rayon handles thread creation, task distribution, and result collection automatically.

**Follow-up**: "How much faster is parallel parsing?"
**Answer**: On a 4-core machine, we see ~3.5x speedup (not 4x due to thread coordination overhead). On an 8-core machine, ~7x. The speedup is near-linear until you hit memory bandwidth limits.

---

### Q: Why Axum over other Rust HTTP frameworks?

**A:**

| Framework | Pros | Cons |
|-----------|------|------|
| **Axum** | Type-safe extractors, Tower ecosystem, ergonomic API | Younger than Actix |
| **Actix-web** | Fastest benchmarks, mature | More boilerplate, less type safety |
| **Rocket** | Easy to use, macro-heavy | Less flexible, async support lagged |
| **Warp** | Composable filters | Steep learning curve, hard to debug |

Axum's killer feature is the **extractor pattern**: instead of manually parsing request bodies, headers, and query parameters, you declare what you want as function arguments:

```rust
async fn get_symbol(
    Path(sym_id): Path<u64>,        // extracted from URL
    Query(opts): Query<Options>,     // extracted from ?key=val
    State(db): State<Database>,      // injected from shared state
) -> Result<Json<Symbol>, AppError> {
    // sym_id is already a u64, db is already a Database
}
```

This is compile-time checked — if you forget to add a middleware or misconfigure a route, it won't compile. Other frameworks catch these errors at runtime.

---

### Q: How does the WebSocket implementation work?

**A:** WebSocket is a persistent bidirectional connection between browser and server. Unlike HTTP (one request → one response), WebSocket stays open — either side can send messages at any time.

Astera uses WebSocket for live index progress updates:
1. When the browser connects, the API server accepts the WebSocket upgrade
2. The server stores the connection in a broadcast channel
3. During indexing, progress events are broadcast to all connected clients
4. The browser receives events and updates the UI (progress bar, log messages)

The broadcast pattern means multiple browser tabs can all see the same progress simultaneously. When indexing completes, the server sends an `index_completed` event, and all tabs refresh their data.

---

## System Design Questions

### Q: How would you scale Astera to handle monorepos with millions of lines?

**A:** Several strategies:
1. **Incremental indexing** — only re-parse files that changed (hash comparison)
2. **Parallel parsing** — rayon's work-stealing scheduler handles this automatically
3. **SQLite WAL mode** — allows concurrent reads during writes
4. **Lazy loading** — frontend loads graph data on-demand, not all at once
5. **Sharding** — split the index by directory or language if needed

---

### Q: How would you add support for a new language?

**A:** Tree-sitter makes this straightforward:
1. Add the language's tree-sitter grammar to `Cargo.toml`
2. Write a new extraction module in `astera-parser` that maps CST nodes to Astera's `NodeKind` and `EdgeKind`
3. Add language detection in `astera-discovery`
4. Write tests for the new extractor
5. Add the language to the CLI help text

The architecture is designed for this: the parser crate is isolated, so adding a language doesn't affect storage, API, or frontend.

---

### Q: How would you implement collaborative features (multiple users)?

**A:** The current architecture supports this partially:
- SQLite has WAL mode for concurrent reads
- The API is stateless (REST)
- WebSocket can broadcast to multiple clients

For full collaboration, I'd add:
- **Event sourcing** — store all changes as events, replay for new users
- **Conflict resolution** — last-write-wins for now, CRDTs for later
- **Authentication** — JWT tokens for user identity
- **Real-time sync** — broadcast edits via WebSocket to all connected users

---

## Quick-Fire Questions

| Question | Answer |
|----------|--------|
| What database does Astera use? | SQLite via rusqlite, with FTS5 for full-text search |
| What parser does Astera use? | Tree-sitter with 8 language grammars |
| How many crates? | 12 crates in a Cargo workspace |
| How many tests? | 154+ passing |
| What HTTP framework? | Axum (Tower-based, async) |
| What frontend framework? | React + TypeScript + Vite |
| What graph visualization? | Canvas 2D with force-directed layout |
| What state management? | React Query (server state) + Zustand (client state) |
| What's the binary size? | ~15MB release build |
| How fast is indexing? | ~200K lines/second |
| How many languages? | TypeScript, JavaScript, Python, Rust, Go, C, C++, Java |
| What's the hardest part? | Reference resolution — it's heuristic, not perfect |

---

## Tips for the Interview

1. **Be specific** — don't just say "it's fast." Say "it indexes 200K lines per second using parallel parsing via rayon."

2. **Acknowledge trade-offs** — SQLite isn't perfect, but the simplicity gain is worth it for a local-first tool.

3. **Show the work** — walk through the architecture layer by layer. Interviewers love hearing "here's why we made this choice."

4. **Demo if possible** — if you can show the tool running, that's 10x more convincing than just talking about it.

5. **Connect to business value** — "this helps developers understand their codebase" is better than "this uses tree-sitter for parsing."

6. **Be honest about what you'd change** — it shows maturity and self-awareness. "I'd add more tests earlier" is a great answer.
