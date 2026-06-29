# What Is Axum?

## The Problem: Serving an HTTP API by Hand

HTTP is a text-based protocol. At its core, a request looks like this:

```
GET /api/stats HTTP/1.1
Host: localhost:8080
Accept: application/json
```

And a response looks like this:

```
HTTP/1.1 200 OK
Content-Type: application/json

{"data":{"files":42,"symbols":1337,"edges":3891},"meta":{"count":1,"elapsed_ms":2}}
```

You *could* parse HTTP by hand — read bytes from a socket, split on `\r\n`, extract the method and path. But you'd need to handle:

- HTTP/1.0 vs HTTP/1.1 vs HTTP/2
- Chunked transfer encoding
- Request body parsing
- URL query parameters
- Headers, cookies, TLS
- Concurrent connections
- Keep-alive
- Content negotiation

This is thousands of lines of plumbing before you write a single line of business logic.

**An HTTP framework handles all of this.** You define routes and handlers; the framework does the rest.

## What Is an HTTP Framework?

An HTTP framework provides four things:

| Component | What it does | Restaurant analogy |
|-----------|-------------|-------------------|
| **Router** | Maps URLs to handler functions | The menu — "Appetizers" → appetizer chef, "Entrees" → entree chef |
| **Handler** | Processes a request and returns a response | The chef — takes an order, cooks the dish, plates it |
| **Extractor** | Deserializes request data (params, query, body) | The order ticket — automatically parsed from the customer's request |
| **State** | Shared data available to all handlers (database, caches) | The pantry — ingredients available to every chef |

## What Is Tower? (The Middleware Ecosystem)

Before diving into Axum, you need to understand **Tower** — the middleware ecosystem that Axum is built on.

Tower provides a standard interface for composing layers of behavior around request handling:

```mermaid
flowchart LR
    REQ["📥 Request\n(from client)"] --> CORS["🔒 CORS Layer\nCheck cross-origin policy"]
    CORS --> TRACE["📝 Trace Layer\nLog the request"]
    TRACE --> AUTH["🔑 Auth Layer\nVerify authentication"]
    AUTH --> HANDLER["👨‍🍳 Handler\nBusiness logic"]
    HANDLER --> AUTH2["🔑 (response back)"]
    AUTH2 --> TRACE2
    TRACE2 --> CORS2
    CORS2 --> RES["📤 Response\n(to client)"]

    style REQ fill:#e3f2fd,stroke:#2196f3,color:#000
    style CORS fill:#ffcdd2,stroke:#e53935,color:#000
    style TRACE fill:#fff3e0,stroke:#ff9800,color:#000
    style AUTH fill:#f3e5f5,stroke:#9c27b0,color:#000
    style HANDLER fill:#e8f5e9,stroke:#4caf50,color:#000
    style RES fill:#e3f2fd,stroke:#2196f3,color:#000
    style AUTH2 fill:#f3e5f5,stroke:#9c27b0,color:#000
    style TRACE2 fill:#fff3e0,stroke:#ff9800,color:#000
    style CORS2 fill:#ffcdd2,stroke:#e53935,color:#000
```

**Tower's key abstraction is the `Service` trait:**

```rust
// Simplified Tower Service
trait Service<Request> {
    type Response;
    type Error;
    type Future: Future<Output = Result<Self::Response, Self::Error>>;

    fn call(&mut self, req: Request) -> Self::Future;
}
```

Every middleware layer implements `Service`. You stack them like an onion:

- CORS wraps the outer layer → rejects cross-origin requests early
- Tracing wraps inside CORS → logs all requests that pass CORS
- Handler wraps inside Tracing → does the actual work

**Tower isn't specific to HTTP.** It's a generic middleware framework. But for HTTP, the key middleware crates are:

| Crate | What it provides | Astera uses it? |
|-------|-----------------|-----------------|
| **tower-http** | CORS, compression, tracing, rate limiting, auth | Yes (CORS + tracing) |
| **tower** | Core traits, load balancing, timeout | Yes (core) |
| **hyper** | HTTP/1 and HTTP/2 implementation | Yes (under Axum) |

## Axum's Architecture

Axum is a thin, ergonomic layer on top of Tower + Hyper. It provides the routing, extraction, and state management that you actually want as a developer.

```mermaid
flowchart TB
    subgraph "Axum Architecture"
        ROUTER["🗺️ Router\nMaps paths to handlers"]
        STATE["📦 State\nShared across all handlers\n(Database, caches, config)"]
        EXTRACTOR["🎟️ Extractor\nDeserializes request parts\n(query, path, body, headers)"]
        HANDLER["👨‍🍳 Handler\nYour business logic\n(async fn)"]
        LAYER["🧅 Layer\nMiddleware (CORS, tracing)\nvia Tower"]

        ROUTER -->|"maps path to"| HANDLER
        HANDLER -->|"receives data via"| EXTRACTOR
        HANDLER -->|"reads shared data from"| STATE
        LAYER -->|"wraps all routes"| ROUTER
    end

    style ROUTER fill:#e3f2fd,stroke:#2196f3,color:#000
    style STATE fill:#fff3e0,stroke:#ff9800,color:#000
    style EXTRACTOR fill:#f3e5f5,stroke:#9c27b0,color:#000
    style HANDLER fill:#e8f5e9,stroke:#4caf50,color:#000
    style LAYER fill:#ffcdd2,stroke:#e53935,color:#000
```

### The Request Lifecycle

When a client sends `GET /api/symbols?kind=Function` to Astera, here's what happens:

```mermaid
flowchart TD
    CLIENT["🌐 Client\nGET /api/symbols?kind=Function"] -->|"TCP connection"| HYPER["Hyper\nHTTP parser"]
    HYPER -->|"Parsed HTTP request"| CORS["CORS Layer\nOrigin: localhost:5173"]
    CORS -->|"Allowed"| TRACE["TraceLayer\nGET /api/symbols 200 OK 2ms"]
    TRACE -->|"Passed"| ROUTER["Router\nMatches /api/symbols"]
    ROUTER -->|"Routes to"| EXTRACT["Extractor\nDeserializes: SymbolQuery { kind: Some(\"Function\") }"]
    EXTRACT -->|"Provides"| HANDLER["handler::list_symbols\nState + Query<SymbolQuery>"]
    HANDLER -->|"Returns"| RESPONSE["Json<ApiResponse<Vec<Node>>>\n{\"data\":[...],\"meta\":{...}}"]
    RESPONSE -->|"Serialized"| CLIENT

    style CLIENT fill:#e3f2fd,stroke:#2196f3,color:#000
    style HYPER fill:#e0e0e0,stroke:#616161,color:#000
    style CORS fill:#ffcdd2,stroke:#e53935,color:#000
    style TRACE fill:#fff3e0,stroke:#ff9800,color:#000
    style ROUTER fill:#e3f2fd,stroke:#2196f3,color:#000
    style EXTRACT fill:#f3e5f5,stroke:#9c27b0,color:#000
    style HANDLER fill:#e8f5e9,stroke:#4caf50,color:#000
    style RESPONSE fill:#c8e6c9,stroke:#388e3c,color:#000
```

### The Extractor Pattern

The Extractor pattern is Axum's most powerful feature. Instead of manually parsing request data, you declare what you need as function parameters, and Axum deserializes it automatically:

```rust
// You write this:
pub async fn list_symbols(
    State(state): State<AppState>,                    // Extract shared state
    Query(query): Query<SymbolQuery>,                 // Extract query params
) -> Result<Json<ApiResponse<Vec<Node>>, (StatusCode, Json<ErrorResponse>)> {
    // `query` is already a SymbolQuery { kind: Option<String>, name: Option<String> }
    // `state` is already an AppState { db, ... }
    let symbols = db.query_nodes(query.kind.as_deref(), query.name.as_deref(), None)?;
    Ok(Json(ApiResponse { data: symbols, meta: ... }))
}
```

**What Axum does behind the scenes:**

```mermaid
flowchart LR
    REQ["GET /api/symbols?kind=Function\n\nHTTP Request"] --> STATE["State extractor\nGrabs AppState from\nglobal state"]
    REQ --> QUERY["Query extractor\nParses URL query string\ninto SymbolQuery struct"]

    STATE --> HANDLER["list_symbols(state, query)"]
    QUERY --> HANDLER

    HANDLER -->|"Ok(Json(response))"| RES1["200 OK\n{\"data\":[...]}"]
    HANDLER -->|"Err((StatusCode, Json(error)))"| RES2["500 Internal Server Error\n{\"error\":\"Database lock poisoned\"}"]

    style REQ fill:#e3f2fd,stroke:#2196f3,color:#000
    style STATE fill:#fff3e0,stroke:#ff9800,color:#000
    style QUERY fill:#f3e5f5,stroke:#9c27b0,color:#000
    style HANDLER fill:#e8f5e9,stroke:#4caf50,color:#000
    style RES1 fill:#c8e6c9,stroke:#388e3c,color:#000
    style RES2 fill:#ffcdd2,stroke:#e53935,color:#000
```

**Built-in extractors:**

| Extractor | What it extracts | Example |
|-----------|-----------------|---------|
| `State(state)` | Shared application state | `AppState { db, ... }` |
| `Query(query)` | URL query parameters | `?kind=Function&name=main` |
| `Path(id)` | URL path segments | `/api/symbols/{id}` → `id = 42` |
| `Json(body)` | JSON request body | `POST` with `{"name": "..."}` |
| `HeaderMap` | HTTP headers | Authorization tokens, content type |

The Restaurant Analogy: The extractor is like an automatic order ticket system. Instead of the chef manually asking "What table? What did they order? Any special requests?", the ticket system automatically fills in all the details. The chef just reads the ticket and starts cooking.

## Astera's Complete Route Structure

Astera defines all 17 REST endpoints in `astera-api/src/lib.rs`:

```rust
// crates/astera-api/src/lib.rs

Router::new()
    // ─── Core data endpoints ───
    .route("/api/stats", get(routes::stats))
    .route("/api/files", get(routes::list_files))
    .route("/api/symbols", get(routes::list_symbols))
    .route("/api/symbols/{id}", get(routes::get_symbol))
    .route("/api/edges", get(routes::list_edges))
    .route("/api/search", get(routes::search))

    // ─── Graph visualization endpoints ───
    .route("/api/graph/modules", get(routes::modules))
    .route("/api/graph/children/{id}", get(routes::children))
    .route("/api/graph/subtree/{id}", get(routes::dependency_subtree))
    .route("/api/graph/dependency", get(routes::dependency_graph))

    // ─── Analysis endpoints ───
    .route("/api/metrics", get(routes::metrics))
    .route("/api/impact", get(routes::impact))
    .route("/api/broken-refs", get(routes::broken_refs))

    // ─── Evolution tracking ───
    .route("/api/snapshots", get(routes::list_snapshots).post(routes::save_snapshot))
    .route("/api/snapshots/{id}", get(routes::get_snapshot))
    .route("/api/trend", get(routes::get_trend))

    // ─── Real-time events ───
    .route("/api/events", get(ws::ws_handler))

    // ─── Middleware ───
    .fallback(fallback_handler)        // Serve static files / SPA
    .layer(cors)                        // CORS: allow any origin
    .layer(TraceLayer::new_for_http())  // Log every request
    .with_state(state)                  // Share AppState with all handlers
```

### Route Anatomy: A Real Handler

Let's look at one of Astera's actual handlers — `stats` — and understand every piece:

```rust
// crates/astera-api/src/routes.rs

pub async fn stats(
    State(state): State<AppState>,                    // ← Extractor: get AppState
) -> Result<
    Json<ApiResponse<StatsResponse>>,                // ← Success type: JSON response
    (StatusCode, Json<ErrorResponse>)                // ← Error type: status + JSON error
> {
    let start = std::time::Instant::now();            // Time the request

    let db = state.db.lock().map_err(|_| {            // Lock the database mutex
        (                                             // If lock is poisoned:
            StatusCode::INTERNAL_SERVER_ERROR,        //   500 status
            Json(ErrorResponse {                      //   JSON error body
                error: "Database lock poisoned".into(),
            }),
        )
    })?;

    let files = db.file_count().unwrap_or(0);         // Query: count files
    let symbols = db.symbol_count().unwrap_or(0);     // Query: count symbols
    let edges = db.edge_count().unwrap_or(0);         // Query: count edges

    Ok(Json(ApiResponse {                             // Build success response
        data: StatsResponse {
            files,
            symbols,
            edges,
        },
        meta: ResponseMeta {
            count: 1,
            elapsed_ms: start.elapsed().as_millis() as u64,
        },
    }))
}
```

**What happens when you call `GET /api/stats`:**

1. **Router** matches the path `/api/stats` to `routes::stats`
2. **Extractor** grabs `AppState` from the shared state
3. **Handler** locks the database, queries counts, returns JSON
4. **Axum** serializes the response and sends it to the client

The response:
```json
{
  "data": {
    "files": 42,
    "symbols": 1337,
    "edges": 3891
  },
  "meta": {
    "count": 1,
    "elapsed_ms": 2
  }
}
```

## Middleware: CORS and Tracing

Astera uses two Tower middleware layers:

### CORS (Cross-Origin Resource Sharing)

```rust
// crates/astera-api/src/lib.rs

let cors = CorsLayer::new()
    .allow_origin(Any)      // Allow requests from any origin
    .allow_methods(Any)     // Allow GET, POST, PUT, DELETE, etc.
    .allow_headers(Any);    // Allow any headers
```

Why CORS matters: The API runs on `localhost:8080`, but the frontend dev server runs on `localhost:5173`. Without CORS, the browser would block the frontend from making API requests. The `CorsLayer` adds the necessary `Access-Control-Allow-*` headers to every response.

### Tracing (Request Logging)

```rust
.layer(TraceLayer::new_for_http())
```

Every request gets logged automatically:
```
2024-01-15T10:30:00Z GET /api/stats 200 OK 2.3ms
2024-01-15T10:30:01Z GET /api/symbols?kind=Function 200 OK 5.1ms
2024-01-15T10:30:01Z GET /api/edges 200 OK 12.3ms
```

This is invaluable for debugging and performance monitoring.

## State: Shared Data Across Handlers

Astera's `AppState` is shared across all handlers via Axum's `.with_state()`:

```rust
// crates/astera-api/src/lib.rs

#[derive(Clone)]
pub struct AppState {
    pub db: std::sync::Arc<Mutex<Database>>,     // Database connection (wrapped for thread safety)
    pub static_dir: Option<PathBuf>,              // Path to web UI build
    pub use_embedded: bool,                       // Whether to serve embedded frontend
    pub event_tx: broadcast::Sender<String>,      // WebSocket broadcast channel
    pub importance_cache: ImportanceCache,         // Cached importance scores
}
```

**Why `Arc<Mutex<Database>>`?**

- `Arc` (Atomically Reference Counted) — multiple handlers can share ownership of the database
- `Mutex` (Mutual Exclusion) — only one handler can use the database at a time (SQLite write lock)

```mermaid
flowchart TB
    subgraph "AppState (shared)"
        DB["🗄️ Arc<Mutex<Database>>"]
        CACHE["📊 ImportanceCache"]
        BROADCAST["📡 broadcast::Sender"]
    end

    H1["Handler 1:\nGET /api/stats"] -->|"lock()"| DB
    H2["Handler 2:\nGET /api/symbols"] -->|"lock()"| DB
    H3["Handler 3:\nGET /api/metrics"] -->|"lock()"| DB

    H1 -->|"read scores"| CACHE
    H2 -->|"read scores"| CACHE

    BROADCAST -->|"push events"| WS1["👤 WebSocket Client 1"]
    BROADCAST -->|"push events"| WS2["👤 WebSocket Client 2"]

    style DB fill:#e3f2fd,stroke:#2196f3,color:#000
    style CACHE fill:#fff3e0,stroke:#ff9800,color:#000
    style BROADCAST fill:#f3e5f5,stroke:#9c27b0,color:#000
    style H1 fill:#e8f5e9,stroke:#4caf50,color:#000
    style H2 fill:#e8f5e9,stroke:#4caf50,color:#000
    style H3 fill:#e8f5e9,stroke:#4caf50,color:#000
```

## Why Axum Over Alternatives?

| Framework | Pros | Cons |
|-----------|------|------|
| **Axum** | Tower ecosystem, type-safe extractors, Tokio-native, excellent docs | Newer (2021), fewer built-in features |
| **Actix-web** | Fastest benchmarks, mature, large ecosystem | Custom runtime integration, less ergonomic extractors |
| **Warp** | Filter-based design, composable | Steeper learning curve, custom combinators |
| **Rocket** | Built-in form handling, auto-generated API docs | Slightly slower, more opinionated |

Axum wins for Astera because:

1. **It's built on Tower** — middleware is just a `Layer` trait, not a custom system
2. **Extractors are type-safe** — the compiler catches mistakes at compile time
3. **It's Tokio-native** — works seamlessly with the rest of Astera's async infrastructure
4. **Minimal magic** — what you see is what you get; no proc macros hiding behavior
5. **First-class WebSocket support** — Astera's live event system uses Axum's WebSocket handler

The Restaurant Analogy:

| Framework | Restaurant Style |
|-----------|-----------------|
| **Axum** | Modern open kitchen — clean design, everything visible, uses standard equipment (Tower) |
| **Actix-web** | Fast-food franchise — incredibly fast throughput, but the kitchen has custom equipment you can't replace |
| **Warp** | Molecular gastronomy — powerful but the menu is written in a custom notation |
| **Rocket** | All-inclusive resort — lots of built-in amenities, but you're in their ecosystem |

## The WebSocket Handler

Astera's real-time event system uses Axum's WebSocket support:

```rust
// crates/astera-api/src/ws.rs

pub async fn ws_handler(
    ws: WebSocketUpgrade,              // ← Extractor: upgrade HTTP to WebSocket
    State(state): State<AppState>,     // ← Extractor: shared state
) -> Response {
    ws.on_upgrade(|socket| handle_socket(socket, state.event_tx))  // Upgrade and handle
}
```

When the frontend connects to `/api/events`:

```mermaid
sequenceDiagram
    participant FE as Frontend (React)
    participant API as Axum Server
    participant WS as WebSocket Handler
    participant WATCHER as File Watcher

    FE->>API: GET /api/events (HTTP upgrade)
    API->>WS: WebSocket established
    WS-->>FE: {"event": "connected"}

    Note over WATCHER: User saves a file...

    WATCHER->>API: UpdateResult via mpsc channel
    API->>WS: broadcast_event("index_updated")
    WS-->>FE: {"event": "index_updated", "files_changed": 1}
    FE->>FE: Re-fetch /api/stats to update UI
```

This is how Astera's web UI updates in real-time when files change — the watcher detects changes, broadcasts events via Tokio's broadcast channel, Axum pushes them to connected WebSocket clients, and the React frontend re-fetches data.

## Why Error Handling Matters

Every Astera handler returns `Result<Json<T>, (StatusCode, Json<ErrorResponse>)>`. This pattern ensures:

1. **No panics in handlers** — errors are returned, not unwound
2. **Consistent error format** — every error is `{"error": "..."}`
3. **Proper HTTP status codes** — 404 for not found, 500 for server errors
4. **No information leakage** — internal error details are logged, but clients get safe messages

```rust
// Pattern every handler follows:
match db.get_node(id) {
    Ok(Some(node)) => Ok(Json(node)),                    // 200 + data
    Ok(None) => Err((StatusCode::NOT_FOUND, Json(...))), // 404
    Err(e) => Err((StatusCode::INTERNAL_SERVER_ERROR, Json(...))), // 500
}
```

## Key Terms

| Term | Meaning |
|------|---------|
| **HTTP framework** | A library that handles HTTP routing, parsing, and response generation |
| **Axum** | Tower-based HTTP framework for Rust (by the Tokio team) |
| **Tower** | Generic middleware framework; provides `Service` and `Layer` traits |
| **Router** | Maps URL paths + HTTP methods to handler functions |
| **Handler** | An `async fn` that processes a request and returns a response |
| **Extractor** | A type that deserializes data from the request (query, path, body, state) |
| **State** | Shared application data available to all handlers (database, caches) |
| **Layer** | A middleware component that wraps request/response processing |
| **Middleware** | Code that runs before/after handlers (CORS, logging, authentication) |
| **CORS** | Cross-Origin Resource Sharing — browser security for cross-domain requests |
| **TraceLayer** | Tower middleware that logs every HTTP request and response |
| **WebSocket** | A persistent, bidirectional connection between client and server |
| **`Json<T>`** | An Axum extractor/responder that serializes/deserializes JSON |
| **`Query<T>`** | An Axum extractor that deserializes URL query parameters |
| **`Path<T>`** | An Axum extractor that deserializes URL path segments |
| **`State<T>`** | An Axum extractor that provides shared application state |
| **`Arc`** | Atomically Reference Counted — allows multiple owners of heap-allocated data |
| **`Mutex`** | Mutual Exclusion — ensures only one thread accesses data at a time |
| **SPA fallback** | Serving `index.html` for all unmatched routes (client-side routing) |
| **Status code** | HTTP response code (200 OK, 404 Not Found, 500 Server Error) |
| **Content-Type** | HTTP header indicating the format of the response body (application/json) |
