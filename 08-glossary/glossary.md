# Comprehensive Glossary

## A

**API (Application Programming Interface)**
A way for two programs to communicate. Astera's REST API lets the web frontend ask questions about indexed code.

**AST (Abstract Syntax Tree)**
A simplified tree representation of code, without punctuation. Astera uses tree-sitter to produce ASTs.

**Async/Await**
Rust's way of handling operations that take time (network, file I/O) without blocking other work. `async fn` marks a function that can be paused and resumed. `await` pauses until a result is ready. Under the hood, Rust compiles async code into state machines managed by an executor (like Tokio).

**Axum**
Rust HTTP framework used for Astera's API server. Built on Tower middleware. Key concepts: `Router` defines routes, `Handler` functions process requests, `Extractor` types pull data from requests. Supports WebSocket upgrades, JSON serialization, and CORS. Chosen over Actix-web for its type-safe extractor pattern and Tower ecosystem compatibility.

**anyhow**
Rust error handling crate that provides `anyhow::Result<T>` — a catch-all error type. Astera uses it throughout to avoid writing custom error types for every function. When you need to know the specific error kind, `thiserror` is used instead.

## B

**BFS (Breadth-First Search)**
Graph traversal that visits all neighbors before going deeper. Used for impact analysis and dependency subtree expansion.

**Binary Crate**
A Rust package that produces an executable program (as opposed to a library crate).

**Broken Reference**
A name in code that can't be resolved to any definition. Three types: UnresolvedCall (function not found), DeadImport (imported module doesn't exist), UnresolvedRef (variable/type not found). Astera detects these and reports them via the API and UI.

**BM25**
Best Matching 25 — a ranking function used by SQLite's FTS5 extension. Scores results based on term frequency and document length. More relevant matches score higher. Powers Astera's full-text search over symbol names and doc comments.

## C

**C++**
Programming language. Astera can parse C++ code using tree-sitter. Known for performance but complex syntax and manual memory management.

**Canvas 2D**
HTML element for drawing graphics. Astera uses it for the force-directed graph visualization.

**Cargo**
Rust's package manager and build tool. Handles dependencies, building, testing, formatting.

**Cargo.toml**
The manifest file that describes a Rust project and its dependencies.

**Closure**
An anonymous function that can capture variables from its surrounding scope.

**Clippy**
Rust's linter. Finds code that could be improved, even if it's not wrong.

**CPG (Code Property Graph)**
Unified graph combining AST, call graph, and data flow. Astera's core data structure.

**Crate**
Rust's term for a package. Can be a library or a binary.

**CST (Concrete Syntax Tree)**
Full structural representation of code including all punctuation. Tree-sitter produces CSTs.

## D

**Database**
Organized storage for structured data. Astera uses SQLite.

**Debouncing**
Delaying an action until a burst of activity stops. Astera's file watcher uses 500ms debouncing — if 10 files change in 100ms (like during `git pull`), it waits 500ms after the last change before re-indexing. This avoids redundant work during rapid edits.

**DFS (Depth-First Search)**
Graph traversal that goes as deep as possible before backtracking.

**Directed Graph**
A graph where edges have a direction (one-way). Astera's code graph is directed.

**Docker**
Platform for running applications in containers. Astera provides a Dockerfile.

## E

**Edge**
A connection between two nodes in a graph. Types: Contains, Calls, References, Imports, etc.

**EdgeKind**
Enum classifying edge types in Astera's CPG.

**Enum**
A type that can be one of several variants. Rust's enums are powerful (like tagged unions).

**Extractor**
Code that walks a syntax tree and pulls out symbols. Each language has its own extractor.

## F

**Force-Directed Layout**
Graph layout algorithm using physics simulation (repulsion + attraction). Used for Astera's graph visualization.

**Foreign Key**
A reference to another table's primary key in a database.

**Frontend**
The user-facing part of the application (web UI). React + TypeScript + Canvas 2D in Astera.

**FTS5**
SQLite's full-text search extension. Enables fast text search with BM25 ranking.

## G

**Git**
Version control system. Astera respects .gitignore for file discovery.

**Graph**
Collection of nodes connected by edges. The core data structure for code analysis.

**GraphQL**
Alternative to REST for APIs where clients specify exactly what data they need. Astera uses REST (simpler, sufficient for our use case).

## H

**Handlebars**
Template language for GitHub Actions workflow files. Used in Astera's reusable CI action at `.github/actions/astera-index/`.

**Hash (SHA-256)**
Digital fingerprint of file content. Used to detect changes for incremental updates.

## I

**Impact Analysis**
Finding all code affected by a change. Uses BFS traversal from the changed node.

**Incremental Parsing**
Tree-sitter's ability to re-parse only changed parts of a file.

**Index**
Data structure that speeds up database queries. Also: the process of analyzing code (Astera "indexes" a repo).

**Inheritance**
Class extending another class. Astera tracks Inherits edges.

**Interface**
A contract defining methods a class must implement. Astera tracks Implements edges.

**IoC (Inversion of Control)**
Design principle where control flow is inverted — framework calls your code, not the other way around.

## J

**JavaScript**
Programming language. Astera can parse JavaScript (and TypeScript) code.

## K

**Keyword**
Reserved words in a programming language (fn, let, if, etc.).

## L

**Lambda**
Anonymous function. Same as closure in Rust.

**Library Crate**
A Rust package that produces code other crates can use (as opposed to a binary crate).

**Linting**
Analyzing code for potential issues. Clippy is Rust's linter.

## M

**Macro**
Code that generates code. Rust macros (println!, vec!, etc.) are expanded at compile time.

**Metrics**
Measurements of code quality: complexity, coupling, importance.

**Module**
A namespace that groups related code. Rust uses mod, Python uses packages.

**Monorepo**
Multiple projects in one repository. Astera supports workspace mode.

## N

**Node**
A point in a graph representing a code element (function, class, variable, etc.).

**NodeKind**
Enum classifying node types in Astera's CPG.

## O

**ORM (Object-Relational Mapping)**
Library that maps database tables to code objects. Astera uses rusqlite directly (no ORM).

**OLED**
Display technology where each pixel emits its own light. Astera's #0D0D0D background is OLED-friendly.

**Ownership**
Rust's memory management system. Every value has exactly one owner.

## P

**Parallelism**
Doing multiple things at the same time. Astera uses rayon for parallel parsing.

**Parser**
Code that converts source code into a syntax tree. Tree-sitter is Astera's parser.

**Pipeline**
Series of stages that transform data. Astera's indexing pipeline: Discover → Parse → Extract → Resolve → Store.

**Primary Key**
Unique identifier for each row in a database table.

**Property**
Extra data attached to a node or edge (stored as JSON).

## Q

**Query**
Request for data from the database. SQL queries in Astera's storage layer.

**Query Client**
React Query's manager for cache and data fetching.

## R

**Ractor**
Actor framework for Rust. Not used in Astera — tokio's async tasks are sufficient for our concurrency needs.

**Radix**
UI component library for accessible, unstyled React primitives. Not used directly, but similar patterns inform Astera's component design.

**Random Forest**
Machine learning algorithm. Not used in Astera — we use deterministic static analysis, not probabilistic ML models.

**Rayon**
Rust library for data parallelism. Provides `.par_iter()` that automatically distributes work across CPU cores using a work-stealing thread pool. Astera uses rayon to parse files in parallel during indexing. Key insight: rayon's work-stealing scheduler dynamically balances load — if one thread finishes early, it steals work from busier threads. This gives near-linear speedup for CPU-bound tasks like parsing without manually managing thread pools.

**React**
JavaScript library for building user interfaces. Astera's frontend uses React.

**React Query**
Server state management library. Handles caching, loading states, background refetching. Server state is different from UI state — it lives on the server and becomes stale over time. React Query manages the lifecycle: fetch → cache → refetch → invalidate.

**Recursive CTE**
SQL feature for traversing hierarchies. Used in Astera's storage for graph queries. CTE = Common Table Expression. A recursive CTE references itself, enabling traversal of tree or graph structures directly in SQL.

**Reducer**
Pattern for managing state transitions. Used in some state management approaches.

**Reference**
Using a value without taking ownership (in Rust: `&`). Also: a name that refers to a definition.

**Resolution**
Matching a reference to its definition. The resolver does this. For example, when code calls `foo()`, resolution finds where `foo` is defined — same file, another file, or nowhere (broken reference).

**REST**
Architectural style for APIs. Resources have URLs, use standard HTTP methods. GET retrieves, POST creates, PUT updates, DELETE removes. Astera's API follows REST conventions with consistent JSON response formats.

**Root Cause**
The fundamental reason something went wrong. Systematic debugging finds root causes before fixing.

**Rust**
Programming language Astera is written in. Fast, safe, no garbage collector. Key features: ownership system (no memory bugs at compile time), zero-cost abstractions (high-level code with low-level performance), pattern matching (exhaustive case handling), traits (shared behavior without inheritance).

**rusqlite**
Rust bindings for SQLite. Used for database operations. Provides `Connection::open()` for database access, prepared statements for queries, and transaction support for batch operations.

**rust-embed**
Rust crate that embeds static files (HTML, CSS, JS) into the compiled binary at build time. Astera uses this to bundle the frontend — the single binary serves both API and web UI with no separate deployment.

**rustfmt**
Rust's built-in code formatter. Enforces consistent style across the codebase. `cargo fmt` formats all code, `cargo fmt --check` verifies without modifying. Used in CI and pre-commit hooks.

**rustyline**
Rust crate for readline-like terminal input. Used in Astera's interactive CLI for history, tab completion, and line editing.

## S

**SCC (Strongly Connected Component)**
Group of nodes where every node is reachable from every other node. Tarjan's algorithm finds these.

**Schema**
Structure of database tables (what columns exist, what types).

**Scope**
The region of code where a name is visible. Lexical scoping means scope is determined by text position.

**Selector**
Function that extracts specific state from a Zustand store.

**Semantic Versioning**
Version numbering scheme: MAJOR.MINOR.PATCH.

**Side Effect**
Operation that affects external state (file I/O, network, database). useEffect handles these in React.

**Single Source of Truth**
One authoritative source for data. The database is Astera's single source of truth.

**Software Engineering**
Application of engineering principles to software development.

**SQLite**
Embedded database engine. No server needed, entire database is one file.

**State**
Data that changes over time in an application.

**Static Analysis**
Analyzing code without running it. Astera's core approach.

**Struct**
A collection of named fields. Rust's struct is like a class in other languages.

**Subgraph**
A subset of nodes and their edges from a larger graph.

**Subtree**
A node and all its descendants in a tree/graph. Double-click expands the dependency subtree.

**Syntax Highlighting**
Coloring code based on its structure. Tree-sitter powers GitHub's syntax highlighting.

## T

**Tarjan's Algorithm**
Graph algorithm for finding strongly connected components (cycles). O(V+E) time. Astera uses it in the metrics crate to detect circular dependencies between modules.

**Tarpaulin**
Rust code coverage tool. Measures which lines of code are executed by tests. Used to ensure test quality across Astera's 154+ tests.

**thiserror**
Rust crate for defining custom error types with derive macros. Astera uses it alongside `anyhow` — `thiserror` for library error types that consumers need to match on, `anyhow` for application-level error propagation.

**Three.js**
JavaScript 3D library. Was considered for Astera's graph visualization but Canvas 2D was chosen for better performance at scale and simpler label rendering.

**Tokio**
Async runtime for Rust. Powers Astera's HTTP server and file watching. Provides the executor (runs async tasks), reactor (handles I/O events), and scheduler (distributes work across threads). Astera uses the multi-threaded runtime with work-stealing — tasks can migrate between threads for optimal load balancing.

**Topological Sort**
Ordering nodes so dependencies come before dependents. Used for layer analysis. Astera uses Kahn's algorithm to compute module layering — if module A depends on B, B appears first in the sorted order.

**Tower**
Rust middleware framework. Provides `Service` trait (request → response) and composable layers (CORS, logging, timeouts). Axum is built on Tower, so Astera's API inherits Tower's middleware ecosystem. Each middleware wraps the next, creating a processing pipeline.

**Tree-sitter**
Parser generator. Creates fast, error-tolerant parsers from grammars. Used by GitHub for syntax highlighting, by Neovim for code parsing. Astera uses 8 language grammars. Key features: incremental parsing (re-parse only changed parts), error recovery (partial results for broken code), and millisecond parse times.

**TypeScript**
JavaScript with types. Astera's frontend is written in TypeScript. TypeScript adds static type checking to JavaScript — catches errors at compile time instead of runtime. Compiles to plain JavaScript for browser execution.

## U

**Unresolved Reference**
A name in code that can't be matched to any definition.

## V

**Vercel**
Cloud platform for frontend deployment. Astera's frontend could be deployed there.

**Virtual DOM**
React's in-memory representation of the DOM. Enables efficient updates.

**Vite**
Frontend build tool. Used for Astera's frontend development server.

## W

**WAL (Write-Ahead Logging)**
SQLite mode that allows concurrent reads during writes.

**WebSocket**
Persistent bidirectional protocol for live updates. Astera uses it for index progress events.

**Workspace**
Multiple Rust crates in one repository, sharing dependencies.

## X

**XML**
Data format. Not used in Astera (JSON is simpler).

## Y

**YAGNI (You Aren't Gonna Need It)**
Principle: don't build something until you actually need it.

## Z

**Zustand**
Lightweight state management for React. Used for UI state in Astera. Unlike Redux, Zustand has no boilerplate — just a function that returns state and actions. Used for UI-only state like sidebar open/closed, selected view, filter preferences.

## Additional Technology Terms

**clap**
Rust crate for building command-line interfaces. Provides argument parsing, help generation, and subcommand routing. Astera's CLI uses clap's derive macro for type-safe argument definitions. Example: `astera index --depth 3` is parsed by clap into structured options.

**serde**
Rust serialization/deserialization framework. `Serialize` and `Deserialize` derive macros auto-generate JSON conversion code. Astera uses serde throughout — every Node, Edge, Config type has serde derives. Also used for SQLite row mapping and API request/response formats.

**tracing**
Rust structured logging framework (replaces `log` crate). Provides span-based tracing — you can track a request through multiple function calls with context. Astera uses `tracing-subscriber` for colored terminal output and `tracing` spans for indexing performance analysis.

**rayon**
Rust data-parallelism library. `.par_iter()` on any iterator automatically distributes work across CPU cores. Uses work-stealing: idle threads steal tasks from busy threads. Astera uses rayon for parallel file parsing during indexing.

**work-stealing**
Thread scheduling strategy where idle threads take tasks from busy threads' queues. Better than a single shared queue (less contention) and better than static assignment (no idle threads while others are overloaded). Used by both rayon (parallel parsing) and Tokio (async task scheduling).

**WASM (WebAssembly)**
Binary instruction format for web browsers. Runs near-native speed in the browser. Astera's current frontend uses Canvas 2D directly, but WASM is planned for future plugin system — custom analyzers written in any language that compiles to WASM can be loaded into Astera.

**Barrel file**
A Rust `mod.rs` or file that re-exports items from sub-modules. Astera's crate `lib.rs` files serve as barrel files — they define the public API by re-exporting types from internal modules.

**Newtype pattern**
Wrapping a primitive type in a struct for type safety. Example: `struct FileId(u64)` prevents accidentally passing a NodeId where a FileId is expected. Astera uses this pattern for IDs.

**Builder pattern**
Creating complex objects step by step instead of one constructor call. Astera uses builder patterns for Config and Indexer construction.

**Zero-cost abstractions**
High-level Rust syntax that compiles to the same machine code as hand-written low-level code. No runtime penalty for using iterators, closures, generics, or async. This is why Astera can use elegant Rust patterns without performance compromise.

**Feature flags**
Cargo compile-time configuration. `cfg(feature = "xyz")` conditionally includes code. Astera could use feature flags to make language grammars optional — compile with only the languages you need for a smaller binary.
