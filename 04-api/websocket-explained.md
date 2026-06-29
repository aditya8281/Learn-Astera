# WebSocket Explained

## The Problem with HTTP

HTTP is **request-response**: you ask, server answers, connection closes. This is great for fetching data, but terrible for *live updates*.

Imagine you're watching a file get indexed. With HTTP, you'd have to keep asking:

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    loop Every 500ms (polling)
        Browser->>Server: GET /api/status
        Server-->>Browser: { progress: 0.3 }
        Note over Browser,Server: Connection closes. Open a new one...
        Browser->>Server: GET /api/status
        Server-->>Browser: { progress: 0.5 }
        Note over Browser,Server: Connection closes. Open a new one...
        Browser->>Server: GET /api/status
        Server-->>Browser: { progress: 0.8 }
        Note over Browser,Server: Connection closes. Open a new one...
        Browser->>Server: GET /api/status
        Server-->>Browser: { progress: 1.0 }
    end

    Note over Browser,Server: Problems:<br/>1. Wasteful — most responses say "no change yet"<br/>2. Slow — new TCP connection each time<br/>3. Wastes bandwidth on repeated headers<br/>4. Server can't push — client must ask
```

This is called **polling** — wasteful and slow. Every request opens a new TCP connection, sends full HTTP headers (which are often 800+ bytes), and the server has to process the request even when nothing has changed.

## WebSocket: Persistent Connection

WebSocket opens a **persistent bidirectional connection** — one handshake, then both sides can send messages freely:

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Note over Browser,Server: Step 1: HTTP Upgrade Handshake
    Browser->>Server: Upgrade: websocket (HTTP GET)
    Server-->>Browser: 101 Switching Protocols

    Note over Browser,Server: Step 2: Bidirectional Messages
    Server-->>Browser: { "event": "index_started" }
    Server-->>Browser: { "event": "index_progress", "progress": 0.3 }
    Browser-->>Server: { "action": "ping" }
    Server-->>Browser: { "action": "pong" }
    Server-->>Browser: { "event": "index_progress", "progress": 0.7 }
    Server-->>Browser: { "event": "index_completed", "stats": {...} }

    Note over Browser,Server: Step 3: Clean Disconnect
    Browser->>Server: Close frame
    Server-->>Browser: Close acknowledgment
```

The key insight: after the initial HTTP handshake, the connection stays open. The server can push updates whenever they happen — no polling needed, no repeated handshakes, no wasted bandwidth.

## How It Works

### 1. The Upgrade Handshake

WebSocket starts as a regular HTTP request, then "upgrades" to a persistent connection:

```
Browser: "Hey server, I want to switch from HTTP to WebSocket"
Server:  "101 Switching Protocols — OK, we're speaking WebSocket now"
```

This is why WebSocket URLs start with `ws://` instead of `http://` — though the initial handshake is still HTTP.

### 2. Bidirectional Messages

After the upgrade, either side can send messages at any time — no request/response pairing needed:

```
Server → Browser: { "event": "index_started" }
Server → Browser: { "event": "index_progress", "progress": 0.5 }
Browser → Server: { "action": "subscribe", "topic": "indexing" }
Server → Browser: { "event": "index_completed", "stats": { "files": 1247 } }
```

This is fundamentally different from HTTP where only the client can initiate communication.

### 3. Clean Disconnection

Either side can close the connection gracefully:

```
Browser: (sends close frame)
Server: (acknowledges, cleans up resources)
```

## Astera's WebSocket Events

When the file watcher detects changes and re-indexes, the server broadcasts events through the WebSocket:

```mermaid
sequenceDiagram
    participant Watcher as File Watcher
    participant Server as Axum Server
    participant WS as WebSocket
    participant Frontend as React Frontend

    Watcher->>Server: File changed: src/parser.ts
    Server->>Server: Debounce (500ms) — collecting changes...
    Server->>Server: Hash comparison — this file actually changed

    Server->>WS: { "event": "index_started" }
    WS-->>Frontend: Show progress bar

    Server->>Server: Phase 1: Discovery (scan files)
    Server->>WS: { "event": "index_progress", "progress": 0.25, "message": "Discovering files..." }
    WS-->>Frontend: Update progress: 25%

    Server->>Server: Phase 2: Parsing (tree-sitter)
    Server->>WS: { "event": "index_progress", "progress": 0.50, "message": "Parsing..." }
    WS-->>Frontend: Update progress: 50%

    Server->>Server: Phase 3: Resolution (match references)
    Server->>WS: { "event": "index_progress", "progress": 0.75, "message": "Resolving..." }
    WS-->>Frontend: Update progress: 75%

    Server->>Server: Phase 4: Storage (SQLite insert)
    Server->>WS: { "event": "index_progress", "progress": 0.90, "message": "Storing..." }
    WS-->>Frontend: Update progress: 90%

    Server->>WS: { "event": "index_completed", "stats": { "files": 1247, "nodes": 8432, "edges": 12891 } }
    WS-->>Frontend: Hide progress bar, refresh data
```

The frontend subscribes to these events and updates the UI in real-time. Without WebSocket, you'd have to poll the server every second to check if indexing is done.

## Reconnection Logic

Real-world networks are unreliable. What happens if the WebSocket connection drops?

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Browser->>Server: WebSocket connected
    Server-->>Browser: { "event": "index_progress", "progress": 0.3 }

    Note over Browser,Server: Network hiccup! Connection lost.

    Browser->>Browser: Detect disconnect (onclose event)
    Browser->>Browser: Start reconnection timer (exponential backoff)
    Browser->>Server: Reconnect attempt 1 (after 1s)
    Server-->>Browser: Connection refused (still busy)

    Browser->>Server: Reconnect attempt 2 (after 2s)
    Server-->>Browser: Connection accepted!
    Server-->>Browser: { "event": "index_progress", "progress": 0.8 }
    Note over Browser,Server: Back where we left off!
```

**Exponential backoff** means waiting longer between each retry: 1s, 2s, 4s, 8s, etc. This prevents hammering the server when it's down and gives it time to recover.

The frontend implements this pattern:
```typescript
// Simplified reconnection logic
function connect() {
    const ws = new WebSocket('ws://localhost:3000/api/ws');

    ws.onclose = () => {
        // Exponential backoff: 1s, 2s, 4s, 8s, max 30s
        setTimeout(connect, Math.min(retryDelay * 2, 30000));
        retryDelay *= 2;
    };

    ws.onmessage = (event) => {
        const data = JSON.parse(event.data);
        handleEvent(data);
        retryDelay = 1000; // Reset on successful message
    };
}
```

## Heartbeat (Keep-Alive)

To detect dead connections before they cause problems, WebSocket connections use heartbeats — regular ping/pong messages:

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Note over Browser,Server: Connection established

    loop Every 30 seconds
        Server->>Browser: { "action": "ping" }
        Browser-->>Server: { "action": "pong" }
        Note over Browser,Server: Connection is alive
    end

    Note over Browser,Server: If no pong received within 10s →
    Browser->>Browser: Assume connection is dead
    Browser->>Browser: Trigger reconnection
```

This is like calling a friend and asking "are you still there?" every few minutes. If they don't answer, you know to hang up and redial.

## WebSocket vs HTTP

| Feature | HTTP | WebSocket |
|---------|------|-----------|
| Direction | Client → Server only | Bidirectional |
| Connection | Closes after each request | Persistent |
| Updates | Client must poll | Server pushes |
| Latency | Higher (new connection each time) | Lower (already connected) |
| Bandwidth | Higher (headers repeated) | Lower (minimal overhead) |
| Use case | Reading data | Live updates, chat, real-time |
| Complexity | Simple | Slightly more complex |

**Rule of thumb**: If the server needs to *push* data to the client (real-time updates, live progress, chat), use WebSocket. If the client just needs to *fetch* data (load a page, get search results), use HTTP.

## Error Handling

WebSocket connections can fail for many reasons. Here's how to handle them gracefully:

| Error | Cause | Recovery |
|-------|-------|----------|
| `1006` Abnormal Closure | Network dropped | Auto-reconnect with backoff |
| `1001` Going Away | Server shutting down | Wait, then reconnect |
| `1003` Unsupported Data | Bad message format | Log error, continue |
| `1008` Policy Violation | Auth failed | Redirect to login |
| `1011` Unexpected Error | Server error | Reconnect, report |

**Key principle**: Never assume the connection is permanent. Always handle disconnections gracefully and reconnect automatically.

## Key Terms

| Term | Meaning |
|------|---------|
| **WebSocket** | Persistent bidirectional protocol over TCP |
| **HTTP** | Request-response protocol |
| **Polling** | Repeatedly asking for updates at fixed intervals |
| **Push** | Server sends updates automatically |
| **Upgrade** | HTTP connection converted to WebSocket |
| **Bidirectional** | Both sides can send messages independently |
| **Persistent** | Connection stays open until explicitly closed |
| **Exponential backoff** | Increasing wait time between reconnection attempts |
| **Heartbeat** | Regular ping/pong to detect dead connections |
| **Close frame** | Graceful disconnection signal |
