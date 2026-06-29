# astera-api: The Phone Line

## What It Does

**astera-api** is an HTTP server that lets other programs (like the web frontend) ask questions about indexed code. It's the "receptionist" — you ask questions, it looks up answers in the database.

Think of it like a restaurant: the menu (API endpoints) lists what you can order. You (the frontend) place an order (HTTP request). The waiter (Axum router) takes your order to the kitchen (handlers), which looks in the pantry (database) and brings back your meal (JSON response). The kitchen also has a loudspeaker (WebSocket) that announces when new dishes are ready (re-index events).

## HTTP Request Lifecycle

```mermaid
sequenceDiagram
    participant Client as 🌐 Browser/Frontend
    participant Router as 🛣️ Axum Router
    participant Middleware as 🔧 Middleware
    participant Handler as 📋 Route Handler
    participant Cache as ⚡ Importance Cache
    participant DB as 💾 SQLite Database
    participant Response as 📦 JSON Response

    Client->>Router: GET /api/symbols?kind=Function
    Router->>Middleware: Process request
    Middleware->>Middleware: CORS check ✓
    Middleware->>Middleware: Trace logging ✓
    Middleware->>Handler: Forward to handler

    Handler->>DB: Lock mutex, query nodes
    DB-->>Handler: Vec of Function nodes

    Handler->>Cache: Lookup importance scores
    Cache-->>Handler: Cached scores

    Handler->>Handler: Serialize to ApiResponse
    Handler->>Response: { data: [...], meta: {...} }
    Response-->>Client: 200 OK + JSON
```

**What happens on error**:
```mermaid
sequenceDiagram
    participant Client as 🌐 Browser
    participant Handler as 📋 Handler
    participant DB as 💾 Database

    Client->>Handler: GET /api/symbols/99999
    Handler->>DB: Query symbol by ID
    DB-->>Handler: Error: not found
    Handler->>Handler: Map to HTTP 404
    Handler-->>Client: 404 + { error: "Symbol not found" }
```

## Axum Framework

Astera uses **Axum** — a Rust HTTP framework built on Tower:

```rust
let app = Router::new()
    .route("/api/stats", get(routes::stats))
    .route("/api/files", get(routes::list_files))
    .route("/api/symbols", get(routes::list_symbols))
    .route("/api/symbols/{id}", get(routes::get_symbol))
    .route("/api/edges", get(routes::list_edges))
    .route("/api/search", get(routes::search))
    .route("/api/graph/modules", get(routes::modules))
    .route("/api/graph/children/{id}", get(routes::children))
    .route("/api/graph/subtree/{id}", get(routes::dependency_subtree))
    .route("/api/graph/dependency", get(routes::dependency_graph))
    .route("/api/metrics", get(routes::metrics))
    .route("/api/impact", get(routes::impact))
    .route("/api/snapshots", get(routes::snapshots))
    .route("/api/broken-refs", get(routes::broken_refs))
    .route("/api/architecture/validate", get(routes::validate_architecture))
    .route("/ws", get(ws::ws_handler))
    .fallback(static_handler);

// CORS middleware — allows frontend to call API from different port
let cors = CorsLayer::new()
    .allow_origin(Any)
    .allow_methods(Any)
    .allow_headers(Any);

// Trace middleware — logs every request
let trace = TraceLayer::new_for_http();
```

**Why Axum?**
- **Built on Tower**: Middleware ecosystem (CORS, tracing, compression)
- **Excellent async support**: Non-blocking I/O for concurrent requests
- **Type-safe**: Rust catches errors at compile time (no runtime "undefined is not a function")
- **Fast**: Zero-cost abstractions — no overhead from the framework
- **Extractor pattern**: Automatic deserialization of query params, JSON bodies, path params

## Router Structure

```mermaid
flowchart TD
    CLIENT["🌐 Client Request"]

    ROUTER["🛣️ Axum Router<br/><i>/api/*, /ws, static files</i>"]

    subgraph MIDDLEWARE["🔧 Middleware Layer"]
        CORS["CORS<br/><i>Allow cross-origin requests</i>"]
        TRACE["Trace<br/><i>Log request/response pairs</i>"]
    end

    subgraph API_ENDPOINTS["📋 REST API Endpoints"]
        STATS["/api/stats<br/><i>Index statistics</i>"]
        FILES["/api/files<br/><i>List source files</i>"]
        SYMBOLS["/api/symbols<br/><i>List/query symbols</i>"]
        SYMBOL_ID["/api/symbols/{id}<br/><i>Get single symbol</i>"]
        EDGES["/api/edges<br/><i>List/query edges</i>"]
        SEARCH["/api/search?q=...<br/><i>Full-text search</i>"]
        GRAPH["/api/graph/*<br/><i>Graph queries</i>"]
        METRICS["/api/metrics<br/><i>Code metrics</i>"]
        IMPACT["/api/impact?id=N<br/><i>Impact analysis</i>"]
        BROKEN["/api/broken-refs<br/><i>Unresolved references</i>"]
        SNAPSHOTS["/api/snapshots<br/><i>Evolution history</i>"]
        ARCH["/api/architecture/validate<br/><i>Rule validation</i>"]
    end

    subgraph WS["🔌 WebSocket"]
        LIVE["/ws<br/><i>Live index events</i>"]
    end

    subgraph STATIC["📁 Static Files"]
        EMBEDDED["Embedded Frontend<br/><i>Compiled into binary via<br/>rust-embed</i>"]
        DEV["Development Server<br/><i>Vite dev server in dev mode</i>"]
    end

    CLIENT --> ROUTER
    ROUTER --> MIDDLEWARE
    MIDDLEWARE --> API_ENDPOINTS
    MIDDLEWARE --> WS
    MIDDLEWARE --> STATIC
```

## Key Endpoints

### GET /api/stats

Index statistics — how many files, symbols, and edges:

```
Request:  GET /api/stats
Response: {
    "data": {
        "files": 42,
        "symbols": 1234,
        "edges": 5678
    },
    "meta": { "count": 1, "elapsed_ms": 2 }
}
```

### GET /api/symbols

List all symbols with optional filtering:

```
Request:  GET /api/symbols?kind=Function
Response: {
    "data": [
        { "id": 1, "kind": "Function", "name": "main", "file_id": 1, ... },
        { "id": 2, "kind": "Function", "name": "parse", "file_id": 2, ... }
    ],
    "meta": { "count": 2, "elapsed_ms": 5 }
}
```

**Filter options**:
- `?kind=Function` — only functions
- `?name=parse` — symbols matching "parse"
- `?file_id=1` — symbols in file 1

### GET /api/graph/subtree/{id}

Get the full dependency subtree for a node (bidirectional BFS):

```
Request:  GET /api/graph/subtree/1?max_depth=5
Response: {
    "data": {
        "nodes": [
            { "id": 1, "label": "main", "group": "Function", "importance": 0.85 },
            { "id": 2, "label": "parse", "group": "Function", "importance": 0.72 },
            ...
        ],
        "edges": [
            { "from": 1, "to": 2, "arrows": "to" },
            ...
        ]
    }
}
```

This is what happens when you double-click a node in the graph — it fetches all callers and callees up to depth 5.

### GET /api/search?q=...

Full-text search using FTS5:

```
Request:  GET /api/search?q=error+handling
Response: {
    "data": [
        { "id": 42, "name": "handle_error", "kind": "Function", "score": 0.95 },
        { "id": 87, "name": "error_handler", "kind": "Class", "score": 0.82 }
    ],
    "meta": { "count": 2, "elapsed_ms": 1 }
}
```

FTS5 uses BM25 ranking — results are sorted by relevance, not just string matching.

### GET /api/impact?id=N

Impact analysis — what code is affected if you change this function:

```
Request:  GET /api/impact?id=42&max_depth=5
Response: {
    "data": {
        "root": 42,
        "root_name": "calculate_tax",
        "total_affected": 12,
        "max_depth": 4,
        "cycle_detected": false,
        "affected": [
            { "node_id": 55, "name": "process_order", "depth": 1, "edge_path": ["Calls"] },
            { "node_id": 12, "name": "main", "depth": 2, "edge_path": ["Calls", "Calls"] },
            ...
        ]
    }
}
```

### GET /api/broken-refs

Get all unresolved references:

```
Request:  GET /api/broken-refs?kind=UnresolvedCall
Response: {
    "data": [
        { "ref_name": "nonexistent", "kind": "UnresolvedCall", "file_id": 3, "line": 42 },
        ...
    ],
    "meta": { "count": 5, "elapsed_ms": 3 }
}
```

## WebSocket: Live Updates

When the file watcher detects changes and re-indexes, the API broadcasts events over WebSocket:

```mermaid
sequenceDiagram
    participant Watcher as 👀 File Watcher
    participant Indexer as 🔧 Indexer
    participant API as 🌐 API Server
    participant WS as 🔌 WebSocket Hub
    participant Frontend as 🖥️ Frontend

    Watcher->>Indexer: File change detected
    Indexer->>API: Broadcast event: index_started
    API->>WS: { "event": "index_started" }
    WS->>Frontend: Push event

    loop Re-indexing
        Indexer->>API: Broadcast: index_progress (50%)
        API->>WS: { "event": "index_progress", "progress": 0.5 }
        WS->>Frontend: Update progress bar
    end

    Indexer->>API: Broadcast: index_completed
    API->>WS: { "event": "index_completed", "stats": {...} }
    WS->>Frontend: Refresh graph data
```

**Event types**:
```json
{ "event": "index_started" }
{ "event": "index_progress", "progress": 0.5, "message": "Parsing 42 files..." }
{ "event": "index_completed", "files_changed": 3, "nodes_added": 12, "nodes_removed": 2, "edges_added": 15, "elapsed_ms": 234 }
```

**Why WebSocket instead of polling?** Polling (frontend asks "done yet?" every second) wastes bandwidth and adds latency. WebSocket pushes events immediately when they happen — the frontend updates in real-time with zero wasted requests.

## Error Handling

All errors follow a consistent format:

```json
{
    "error": {
        "code": "SYMBOL_NOT_FOUND",
        "message": "Symbol with id 12345 not found"
    }
}
```

**Error handling pattern in handlers**:

```rust
pub async fn list_symbols(
    State(state): State<AppState>,
    Query(query): Query<SymbolQuery>,
) -> Result<Json<ApiResponse<Vec<Node>>>, (StatusCode, Json<ErrorResponse>)> {
    let db = state.db.lock().map_err(|_| {
        (
            StatusCode::INTERNAL_SERVER_ERROR,
            Json(ErrorResponse {
                error: "Database lock poisoned".into(),
            }),
        )
    })?;

    let symbols = db
        .query_nodes(query.kind.as_deref(), query.name.as_deref(), query.file_id)
        .map_err(|e| {
            (
                StatusCode::INTERNAL_SERVER_ERROR,
                Json(ErrorResponse {
                    error: format!("Database error: {}", e),
                }),
            )
        })?;

    Ok(Json(ApiResponse {
        data: symbols,
        meta: ResponseMeta {
            count: symbols.len(),
            elapsed_ms: start.elapsed().as_millis() as u64,
        },
    }))
}
```

The `Result<T, (StatusCode, Json<ErrorResponse>)>` return type means: either return the success type `T`, or return an HTTP status code + error JSON. Axum converts this into the appropriate HTTP response automatically.

## Middleware

Middleware runs before and after every request:

```mermaid
flowchart LR
    REQUEST["📥 Incoming Request"]
    CORS["🔒 CORS Middleware<br/><i>Check Origin header<br/>Add Access-Control headers</i>"]
    TRACE["📝 Trace Middleware<br/><i>Log: GET /api/symbols 200 OK (5ms)</i>"]
    HANDLER["📋 Handler<br/><i>Process request</i>"]
    TRACE_OUT["📝 Trace Middleware<br/><i>Log: response sent</i>"]
    CORS_OUT["🔒 CORS Middleware<br/><i>Add CORS headers to response</i>"]
    RESPONSE["📤 Response"]

    REQUEST --> CORS --> TRACE --> HANDLER --> TRACE_OUT --> CORS_OUT --> RESPONSE
```

**CORS (Cross-Origin Resource Sharing)**: In development, the frontend runs on `localhost:5173` (Vite) and the API on `localhost:3000`. Browsers block cross-origin requests by default. CORS middleware adds `Access-Control-Allow-Origin: *` to let them through.

**Trace**: Logs every request with timing information. Useful for debugging slow queries.

## Application State

All handlers share state via Axum's `State` extractor:

```rust
pub struct AppState {
    pub db: Arc<Mutex<Database>>,          // Database connection
    pub static_dir: Option<PathBuf>,       // Dev static files path
    pub use_embedded: bool,                // Use embedded frontend?
    pub event_tx: broadcast::Sender<String>, // WebSocket event channel
    pub importance_cache: ImportanceCache,  // Cached importance scores
}
```

The `Arc<Mutex<Database>>` pattern means: shared ownership (`Arc`) with exclusive access (`Mutex`). Multiple threads can access the database, but only one at a time. This is necessary because SQLite doesn't support concurrent writes.

The `broadcast::Sender` is Tokio's multi-producer, multi-consumer channel. The indexer publishes events, and all connected WebSocket clients receive them.

## Embedded Frontend

Astera compiles the React frontend into the binary at build time:

```rust
#[derive(Embed)]
#[folder = "frontend"]
struct FrontendAssets;
```

This means:
- **Single binary**: No separate frontend deployment
- **Always in sync**: Frontend version matches API version
- **Zero config**: Just run `astera serve` — frontend is served automatically
- **Development mode**: Falls back to Vite dev server for hot reload

## Key Terms

| Term | Meaning |
|------|---------|
| **HTTP** | Protocol for web communication (request-response) |
| **REST** | Architectural style for APIs (resources + HTTP verbs) |
| **Endpoint** | A specific URL you can request (e.g., `/api/symbols`) |
| **Route** | Maps a URL pattern to a handler function |
| **Handler** | Function that processes a request and returns a response |
| **Axum** | Rust HTTP framework built on Tower |
| **Tower** | Middleware ecosystem for async services |
| **WebSocket** | Persistent bidirectional connection (server ↔ client) |
| **JSON** | JavaScript Object Notation — the data format for API responses |
| **Middleware** | Code that runs before/after handlers (CORS, logging, etc.) |
| **CORS** | Cross-Origin Resource Security — controls which domains can call the API |
| **Mutex** | Mutual exclusion lock — ensures only one thread accesses shared data |
| **Arc** | Atomic Reference Counted — shared ownership across threads |
| **Broadcast channel** | Multi-producer, multi-consumer event channel |
| **Embedded frontend** | React app compiled into the binary via rust-embed |
| **BM25** | Ranking algorithm used by FTS5 for relevance scoring |
