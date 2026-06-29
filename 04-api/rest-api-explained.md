# REST API Explained

## What Is an API?

**API** stands for Application Programming Interface. It's a way for two programs to talk to each other.

Think of it like a restaurant:
- **You** (the client) look at the menu and choose what you want
- **The waiter** (the API) takes your order to the kitchen
- **The kitchen** (the server) prepares your food
- **The waiter** brings back your food

You don't need to know how the kitchen works — you just need to know what's on the menu.

```mermaid
sequenceDiagram
    participant You as You (Client)
    participant Waiter as Waiter (API)
    participant Kitchen as Kitchen (Server)

    You->>Waiter: "I'll have the parse function, please"
    Waiter->>Kitchen: Order: parse function details
    Kitchen->>Kitchen: Look up symbol, build response
    Kitchen->>Waiter: Here's the data (JSON)
    Waiter->>You: Your parse function details!

    Note over You,Kitchen: You never go into the kitchen.<br/>You never touch the raw ingredients.<br/>The waiter handles everything.
```

The beauty of this separation is that the kitchen can completely rewrite its recipes, change suppliers, or reorganize — and as long as the waiter keeps taking the same orders and delivering the same format of food, you never notice.

## What Is REST?

**REST** (Representational State Transfer) is a style of API design with rules:

1. **Resources have URLs** — Every thing you can access has a unique address
2. **Use standard methods** — GET (read), POST (create), PUT (update), DELETE (remove)
3. **Stateless** — Each request contains all the info needed (no memory of previous requests)
4. **JSON format** — Data is sent as JSON (JavaScript Object Notation)

Think of URLs like street addresses for data. Just as you can visit `123 Main St` to find a specific house, you can visit `/api/symbols/42` to find symbol #42.

## Astera's REST API

### Base URL

```
http://localhost:3000/api
```

When you run `astera serve`, the API starts on port 3000.

### HTTP Request Lifecycle

When you make a request to Astera, here's everything that happens under the hood:

```mermaid
sequenceDiagram
    participant Client as Browser / curl
    participant Router as Axum Router
    participant CORS as CORS Middleware
    participant Handler as Route Handler
    participant DB as SQLite + FTS5
    participant Response as JSON Response

    Client->>Router: GET /api/symbols?kind=Function
    Router->>CORS: Check Origin Header
    CORS->>CORS: Allow localhost:5173?
    alt Allowed
        CORS->>Handler: Forward request
    else Blocked
        CORS-->>Client: 403 Forbidden
    end
    Handler->>Handler: Parse query params (kind=Function)
    Handler->>DB: SELECT * FROM nodes WHERE kind='Function'
    DB-->>Handler: Rows + execution time
    Handler->>Handler: Serialize to JSON, add meta (total, elapsed_ms)
    Handler->>Response: Build HTTP 200 response
    Response-->>Client: { "data": [...], "meta": {...} }
```

The beauty of this layered architecture is that each layer has one job: the router matches URLs to handlers, CORS handles cross-origin security, handlers contain business logic, and SQLite stores everything. You could swap any layer without affecting the others.

### Example Request

**What you want**: Get all functions

**Request**:
```
GET /api/symbols?kind=Function
```

**Response**:
```json
{
    "data": [
        {
            "id": 1,
            "kind": "Function",
            "name": "main",
            "file_id": 1,
            "start_line": 1,
            "end_line": 10
        },
        {
            "id": 2,
            "kind": "Function",
            "name": "parse",
            "file_id": 2,
            "start_line": 5,
            "end_line": 20
        }
    ],
    "meta": {
        "total": 42,
        "elapsed_ms": 12
    }
}
```

### Response Format

Every response has:
- **data**: The actual result (array, object, or null)
- **meta**: Information about the response (counts, timing)
- **error**: If something went wrong

### Error Response

```json
{
    "error": {
        "code": "SYMBOL_NOT_FOUND",
        "message": "Symbol with id 12345 not found"
    }
}
```

## HTTP Status Codes

Every HTTP response comes with a status code — a number that tells you what happened:

| Code | Meaning | When You See It |
|------|---------|-----------------|
| **200** OK | Success | Normal successful request |
| **201** Created | Resource created | After POST creates a new repo index |
| **400** Bad Request | Client error | Invalid query parameters |
| **404** Not Found | Resource doesn't exist | Symbol or file not found |
| **500** Server Error | Server-side error | Internal failure (shouldn't happen) |

**Mnemonic**: 2xx = good, 4xx = your fault, 5xx = my fault.

## Astera's Router Structure

When you run `astera serve`, Axum sets up a tree of routes:

```mermaid
flowchart TD
    Root["/api"]

    Root --> Repos["/repos"]
    Root --> Symbols["/symbols"]
    Root --> Graph["/graph"]
    Root --> Files["/files"]
    Root --> Search["/search"]
    Root --> BrokenRefs["/broken-refs"]
    Root --> Metrics["/metrics"]
    Root --> WS["/ws (WebSocket)"]

    Repos --> ReposList["GET /repos — list all"]
    Repos --> RepoIndex["POST /repos — index repo"]
    Repos --> RepoDetail["GET /repos/:id"]
    Repos --> RepoDelete["DELETE /repos/:id"]
    Repos --> RepoReindex["POST /repos/:id/reindex"]

    Symbols --> SymbolList["GET /symbols — list/search"]
    Symbols --> SymbolDetail["GET /symbols/:id"]
    Symbols --> SymbolRefs["GET /symbols/:id/references"]
    Symbols --> SymbolCallees["GET /symbols/:id/callees"]
    Symbols --> SymbolCallers["GET /symbols/:id/callers"]

    Graph --> GraphForce["GET /graph/force"]
    Graph --> GraphSubtree["GET /graph/subtree/:id"]
    Graph --> GraphCall["GET /graph/call/:id"]
    Graph --> GraphImpact["GET /graph/impact/:id"]

    Files --> FilesList["GET /files"]
    Files --> FileContent["GET /files/:path/content"]
```

This tree structure mirrors how Axum resolves routes — it walks down from the root, matching path segments until it finds the right handler. The colon segments (`:id`, `:path`) are dynamic parameters that the handler extracts at runtime.

## Key Endpoints

### Repository Management

| Method | Path | What It Does |
|--------|------|--------------|
| POST | `/repos` | Index a new repository |
| GET | `/repos` | List indexed repositories |
| GET | `/repos/{id}` | Get repo info |
| DELETE | `/repos/{id}` | Remove an index |
| POST | `/repos/{id}/reindex` | Re-index a repo |

### Symbols

| Method | Path | What It Does |
|--------|------|--------------|
| GET | `/symbols` | List/search symbols |
| GET | `/symbols/{id}` | Get symbol detail |
| GET | `/symbols/{id}/references` | All references to symbol |
| GET | `/symbols/{id}/callees` | Functions this symbol calls |
| GET | `/symbols/{id}/callers` | Functions that call this symbol |

### Graph

| Method | Path | What It Does |
|--------|------|--------------|
| GET | `/graph/force` | Force-directed layout data |
| GET | `/graph/subtree/{id}` | Dependency subtree (BFS) |
| GET | `/graph/call/{id}` | Call graph subgraph |
| GET | `/graph/impact/{id}` | Impact graph |

### Other

| Method | Path | What It Does |
|--------|------|--------------|
| GET | `/files` | List files |
| GET | `/files/{path}/content` | Get source code |
| GET | `/search?q=...` | Full-text search |
| GET | `/broken-refs` | Get broken references |
| GET | `/metrics` | Get metrics |

## Query Parameters and Pagination

Most list endpoints support query parameters for filtering and pagination:

```bash
# Filter by symbol kind
GET /api/symbols?kind=Function

# Filter by file
GET /api/symbols?file_id=3

# Full-text search
GET /api/search?q=parse

# Pagination (future)
GET /api/symbols?page=1&per_page=50

# Graph depth control
GET /api/graph/subtree/1?max_depth=5
```

**Pagination** is how you handle large result sets. Instead of returning all 10,000 symbols at once, you request them in pages:
- Page 1: symbols 1–50
- Page 2: symbols 51–100
- etc.

This keeps response sizes manageable and lets the frontend load data incrementally.

## Using curl

You can test the API from the command line:

```bash
# Get all functions
curl http://localhost:3000/api/symbols?kind=Function

# Get dependency subtree for node 1
curl http://localhost:3000/api/graph/subtree/1?max_depth=5

# Search for "parse"
curl http://localhost:3000/api/search?q=parse

# Get broken references
curl http://localhost:3000/api/broken-refs

# Pretty-print JSON (add | jq)
curl -s http://localhost:3000/api/symbols?kind=Function | jq '.data[0]'

# Check response headers
curl -I http://localhost:3000/api/symbols
```

**Tip**: `jq` is a command-line JSON processor. Install it with `brew install jq` (macOS) or `apt install jq` (Linux). It makes API responses human-readable.

## Key Terms

| Term | Meaning |
|------|---------|
| **API** | Application Programming Interface — way for programs to talk |
| **REST** | Architectural style for APIs (resources + verbs) |
| **Endpoint** | A specific URL you can request |
| **HTTP method** | GET (read), POST (create), PUT (update), DELETE (remove) |
| **JSON** | JavaScript Object Notation — data format |
| **Request** | What you send to the server |
| **Response** | What the server sends back |
| **Status code** | Number indicating success (200) or error (404, 500) |
| **Port** | Number identifying a specific service (3000 for Astera) |
| **Pagination** | Splitting large results into numbered pages |
| **CORS** | Cross-Origin Resource Sharing — security for cross-domain requests |
| **Middleware** | Code that runs before/after the handler (e.g., CORS, logging) |
