# What Is Tokio?

## The Problem: Rust Has No Built-in Async Runtime

Most languages ship with a built-in event loop:

| Language | Built-in async? | How it works |
|----------|----------------|--------------|
| **JavaScript/Node.js** | Yes | Single-threaded event loop baked into the engine |
| **Go** | Yes | Goroutines + scheduler built into the language runtime |
| **Python** | Yes (since 3.5) | `asyncio` event loop ships with the standard library |
| **Rust** | **No** | The `async`/`await` syntax is in the language, but there's no executor, no scheduler, no event loop — you must choose one |

This is a deliberate design choice. Rust doesn't include a runtime because different applications need different runtimes:

- A web server needs **many concurrent connections** (tens of thousands)
- A game engine needs **precise frame timing**
- A CLI tool needs **no async at all** most of the time

By not bundling a runtime, Rust lets you pick the right tool for the job. For Astera, that tool is **Tokio**.

## What Is Async/Await?

Before diving into Tokio, let's understand the problem async/await solves.

### The Restaurant Analogy: Synchronous vs Asynchronous

Imagine a restaurant with **one waiter**.

**Synchronous (one task at a time):**
```
1. Take order from Table 1         ← waiter is busy
2. Wait for kitchen to cook...     ← waiter stands idle for 5 minutes
3. Deliver food to Table 1         ← waiter is busy
4. Take order from Table 2         ← Table 2 waited 5 minutes doing nothing
5. Wait for kitchen to cook...     ← waiter stands idle again
6. Deliver food to Table 2
```
Total time: 10+ minutes. Tables 2 and 3 are furious.

**Asynchronous (cooperative multitasking):**
```
1. Take order from Table 1         ← waiter is busy
2. Give order to kitchen           ← table is cooking (I/O waiting)
3. Take order from Table 2         ← TABLE 1 COOKS IN PARALLEL
4. Give order to kitchen           ← both tables cooking
5. Take order from Table 3         ← ALL THREE COOKING IN PARALLEL
6. Kitchen says Table 1 is done    ← deliver to Table 1
7. Kitchen says Table 3 is done    ← deliver to Table 3
8. Kitchen says Table 2 is done    ← deliver to Table 2
```
Total time: ~3 minutes. Everyone is happy.

The waiter never actually *cooked* — they just handed off the work and moved on. That's async I/O: you initiate an operation (read a file, query a database, accept a network connection) and instead of *blocking* while waiting, you yield control back to the runtime to do other work.

### The Code Equivalent

**Synchronous (blocking):**
```rust
// One connection at a time — terrible for a web server
fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 1024];
    stream.read(&mut buffer).unwrap();    // BLOCKS for 50ms — thread is idle
    // ... process request ...
    stream.write_all(response).unwrap(); // BLOCKS again
}
```

**Async (non-blocking):**
```rust
// Thousands of connections simultaneously
async fn handle_connection(mut stream: TcpStream) {
    let mut buffer = [0; 1024];
    stream.read(&mut buffer).await;    // YIELDS — other tasks run while we wait
    // ... process request ...
    stream.write_all(response).await;  // YIELDS again
}
```

The `async` keyword creates a function that returns a **Future** — a value that represents a computation that might not be ready yet. The `.await` keyword says: "If this is ready, give me the result. If not, pause this task and let the runtime do other work."

**Key insight:** `async`/`await` in Rust is just a way to write code that *looks* synchronous but *behaves* asynchronously. The magic is that multiple such futures can be interleaved on a single thread.

```mermaid
flowchart LR
    subgraph "Synchronous: One at a time"
        direction TB
        A1["Task A\nstart"] -->|"blocking ⏳"| A2["Task A\nfinish"]
        A2 --> B1["Task B\nstart"]
        B1 -->|"blocking ⏳"| B2["Task B\nfinish"]
        A2 -.->|"Thread idle\nwaiting"| B1
    end

    subgraph "Asynchronous: Interleaved"
        direction TB
        C1["Task A\nstart"] -->|"yield .await"| C2["Task B\nstart"]
        C2 -->|"yield .await"| C3["Task A\nresumes"]
        C3 -->|"yield .await"| C4["Task B\nresumes"]
    end

    style A1 fill:#e8f5e9,stroke:#4caf50,color:#000
    style A2 fill:#c8e6c9,stroke:#388e3c,color:#000
    style B1 fill:#fff3e0,stroke:#ff9800,color:#000
    style B2 fill:#ffe0b2,stroke:#ff9800,color:#000
    style C1 fill:#e8f5e9,stroke:#4caf50,color:#000
    style C2 fill:#fff3e0,stroke:#ff9800,color:#000
    style C3 fill:#e8f5e9,stroke:#4caf50,color:#000
    style C4 fill:#fff3e0,stroke:#ff9800,color:#000
```

## What Is a Runtime?

A runtime is the engine that actually *executes* async code. Without a runtime, an `async fn` in Rust does nothing — it's just a recipe. The runtime is the chef that follows the recipe.

A runtime has three components:

```mermaid
flowchart TB
    RUNTIME["🔧 Tokio Runtime"]
    EXECUTOR["📋 Executor\nPicks up futures and polls them\nuntil they complete"]
    REACTOR["📡 Reactor\nMonitors I/O events (files, sockets)\nWakes up tasks when data is ready"]
    SCHEDULER["⏱️ Scheduler\nDecides which task runs next\nDistributes work across threads"]

    RUNTIME --> EXECUTOR
    RUNTIME --> REACTOR
    RUNTIME --> SCHEDULER

    style RUNTIME fill:#e3f2fd,stroke:#2196f3,color:#000
    style EXECUTOR fill:#e8f5e9,stroke:#4caf50,color:#000
    style REACTOR fill:#fff3e0,stroke:#ff9800,color:#000
    style SCHEDULER fill:#f3e5f5,stroke:#9c27b0,color:#000
```

| Component | What it does | Restaurant analogy |
|-----------|-------------|-------------------|
| **Executor** | Takes futures (async tasks) and runs them by calling `.poll()` | The head chef who coordinates everything |
| **Reactor** | Monitors OS-level events (file reads, network packets) and notifies the executor | The expeditor who watches the kitchen and yells "Order up!" when food is ready |
| **Scheduler** | Decides which task to run next across available threads | The sous chef who分配s work to line cooks |

### Why Can't You Just Use Threads?

You *can* use threads for concurrency, but they have limitations:

```mermaid
flowchart TB
    subgraph "Threads: One thread per task"
        T1["Thread 1\n\nTask A (waiting for DB)"]
        T2["Thread 2\n\nTask B (waiting for network)"]
        T3["Thread 3\n\nTask C (waiting for file)"]
        T4["Thread 4\n\nIDLE 😴"]
        T5["Thread 5\n\nIDLE 😴"]
        T1 -.->|"Mostly sleeping\nwasting memory"| T4
        T2 -.->|"Mostly sleeping\nwasting memory"| T5
    end

    subgraph "Async Tasks: Many tasks per thread"
        TH1["Thread 1\n\nTask A (waiting) → Task B (waiting) → Task C"]
        TH2["Thread 2\n\nTask D (waiting) → Task E"]
        TH2 -.->|"10,000 concurrent\nconnections with\nonly 8 threads"| TH1
    end

    style T1 fill:#ffcdd2,stroke:#e53935,color:#000
    style T2 fill:#ffcdd2,stroke:#e53935,color:#000
    style T3 fill:#ffcdd2,stroke:#e53935,color:#000
    style T4 fill:#e0e0e0,stroke:#616161,color:#000
    style T5 fill:#e0e0e0,stroke:#616161,color:#000
    style TH1 fill:#c8e6c9,stroke:#388e3c,color:#000
    style TH2 fill:#c8e6c9,stroke:#388e3c,color:#000
```

| Approach | 10,000 connections | Memory | CPU usage |
|----------|-------------------|--------|-----------|
| **1 thread per connection** | 10,000 threads × ~1MB = ~10GB RAM | Huge | Most threads sleeping |
| **Async tasks on thread pool** | 10,000 tasks on 8 threads = ~8MB RAM | Tiny | Threads always busy |

Web servers like Astera's handle many simultaneous connections — each WebSocket client, each REST request, each file watcher event. Async tasks let you handle thousands of concurrent operations with only a handful of OS threads.

## How Tokio Works

Tokio is a **multi-threaded, work-stealing, timer-based** async runtime. Let's break that down.

### The Task Lifecycle

```mermaid
flowchart TD
    A["async fn called"] -->|"creates"| B["Future\n(a state machine)"]
    B -->|"tokio::spawn()"| C["Task\n放入队列"]
    C --> D["Executor polls\nthe Future"]
    D -->|"Returns Poll::Pending\n(I/O not ready)"| E["Reactor monitors\nthe I/O event"]
    E -->|"Event ready!\nWakes the task"| D
    D -->|"Returns Poll::Ready\n(computation done)"| F["Task complete\nresult returned"]

    style A fill:#e3f2fd,stroke:#2196f3,color:#000
    style B fill:#e8f5e9,stroke:#4caf50,color:#000
    style C fill:#fff3e0,stroke:#ff9800,color:#000
    style D fill:#f3e5f5,stroke:#9c27b0,color:#000
    style E fill:#ffcdd2,stroke:#e53935,color:#000
    style F fill:#c8e6c9,stroke:#388e3c,color:#000
```

1. **You call an `async fn`** — this doesn't execute anything. It returns a `Future`.
2. **You spawn the future as a task** with `tokio::spawn()` — this puts it in the executor's queue.
3. **The executor polls the future** — it calls `.poll()` to make progress.
4. **If the future returns `Pending`** (waiting for I/O), the reactor registers the interest and the executor moves on to other tasks.
5. **When the I/O is ready**, the reactor wakes the task, and the executor polls it again.
6. **When the future returns `Ready`**, the task is done.

### The Work-Stealing Scheduler

This is Tokio's secret weapon for performance.

```mermaid
flowchart TB
    subgraph "Tokio Runtime (8 worker threads)"
        Q1["Worker 1\nQueue: [Task A, Task B]\n🏃 running Task A"]
        Q2["Worker 2\nQueue: [Task C]\n🏃 running Task C"]
        Q3["Worker 3\nQueue: []\n😴 idle"]
        Q4["Worker 4\nQueue: [Task D, Task E, Task F]\n🏃 running Task D"]

        Q3 -->|"steals!\n📦 Task E"| Q4
        Q2 -->|"steals!\n📦 (none left)"| Q4
    end

    GLOBAL["Global Queue\n[Task G, Task H, Task I]"]
    GLOBAL -->|"distribute"| Q1
    GLOBAL -->|"distribute"| Q3

    style Q1 fill:#c8e6c9,stroke:#388e3c,color:#000
    style Q2 fill:#c8e6c9,stroke:#388e3c,color:#000
    style Q3 fill:#ffcdd2,stroke:#e53935,color:#000
    style Q4 fill:#fff3e0,stroke:#ff9800,color:#000
    style GLOBAL fill:#e3f2fd,stroke:#2196f3,color:#000
```

**How work-stealing works:**

1. **Global queue** — new tasks (from `tokio::spawn()`) go here first.
2. **Local queues** — each worker thread has its own queue of tasks.
3. **When a worker's queue is empty**, it *steals* a task from another worker's queue.
4. **This balances load** — no thread sits idle while another has a backlog.

The analogy: In a restaurant kitchen, each line cook (worker thread) has their own station (local queue). If the grill cook finishes early but the sauté cook is overwhelmed, the grill cook walks over and helps. No one stands around while someone else is buried.

### Why Work-Stealing Beats Simple Thread Pools

| Approach | Problem | Work-stealing advantage |
|----------|---------|------------------------|
| **1 thread per task** | Too many threads, context-switching overhead | Thousands of tasks on few threads |
| **Static thread pool** | One fast task blocks a thread, another thread sits idle | Idle threads steal from busy ones |
| **Work-stealing** | Slightly more complex | Automatic load balancing, near-perfect CPU utilization |

## Why Tokio Over Alternatives?

| Runtime | Pros | Cons |
|---------|------|------|
| **Tokio** | Battle-tested, largest ecosystem, work-stealing, timers, I/O | Larger dependency tree |
| **async-std** | API mirrors `std` library | Smaller ecosystem, less active maintenance |
| **smol** | Tiny (~1500 LOC), easy to understand | Fewer features, no built-in work-stealing |
| **blocking** (manual threads) | Simple mental model | Can't handle 10K+ concurrent connections |

Tokio has become the *de facto* standard for Rust async. The ecosystem has coalesced around it:

- **Axum** (HTTP framework) is built *on top of* Tokio
- **Hyper** (HTTP implementation) requires Tokio
- **Tonic** (gRPC) requires Tokio
- **Tower** (middleware) is designed for Tokio

If you use any major Rust web framework, you're using Tokio whether you know it or not.

## Astera's Usage of Tokio

Astera uses Tokio in three distinct ways:

### 1. The `#[tokio::main]` Macro — Starting the Runtime

Every async Rust program needs to create a runtime and block the main thread on it. The `#[tokio::main]` macro does this automatically:

```rust
// crates/astera/src/main.rs

#[tokio::main]   // ← Creates a Tokio runtime, starts worker threads, runs async fn main()
async fn main() -> Result<(), anyhow::Error> {
    tracing_subscriber::fmt::init();
    let cli = Cli::parse();

    match cli.command {
        Commands::Serve { port, web_dir } => {
            // This launches the Axum HTTP server (which runs on Tokio)
            astera_api::serve_with_static(&db_path, port, static_dir).await?;
        }
        Commands::Watch { path, port } => {
            // Spawns the API server as a Tokio task
            let api_handle = tokio::spawn(async move {
                astera_api::serve_with_broadcast(&api_db_path, port, event_tx, None).await
            });
            // Uses tokio::select! to wait for multiple futures
            tokio::select! {
                _ = api_handle => {},
            }
        }
        // ... other commands are synchronous (no .await needed)
    }
}
```

**Key insight:** Not every command uses async. `astera index`, `astera query`, `astera stats` — all synchronous. But `astera serve` and `astera watch` need async because they handle network connections and file system events concurrently.

### 2. The Axum HTTP Server — Handling Requests Concurrently

When you run `astera serve`, Tokio handles thousands of concurrent HTTP connections:

```rust
// crates/astera-api/src/lib.rs

pub async fn serve_with_broadcast(
    db_path: &Path,
    port: u16,
    event_tx: broadcast::Sender<String>,
    static_dir: Option<PathBuf>,
) -> anyhow::Result<()> {
    let router = Router::new()
        .route("/api/stats", get(routes::stats))      // Each route is an async handler
        .route("/api/files", get(routes::list_files))
        .route("/api/symbols", get(routes::list_symbols))
        .route("/api/events", get(ws::ws_handler))    // WebSocket handler
        // ... 14 more routes ...

    // Tokio creates a TCP listener and accepts connections concurrently
    let listener = tokio::net::TcpListener::bind(format!("0.0.0.0:{}", port)).await?;
    axum::serve(listener, router).await?;  // ← Tokio event loop runs here
    Ok(())
}
```

Behind the scenes, `axum::serve()` spawns a Tokio task for each incoming connection. If 50 people load the web UI simultaneously, 50 tasks handle those connections concurrently — all on Tokio's thread pool.

### 3. The Watch Command — Bridging Sync and Async

The `watch` command is the most complex usage. It combines a synchronous file watcher with an async HTTP server:

```rust
// crates/astera/src/main.rs (simplified)

Commands::Watch { path, port } => {
    // Broadcast channel connects the sync watcher → async API
    let (event_tx, _) = tokio::sync::broadcast::channel::<String>(64);

    // File watcher runs in a STANDARD OS thread (not a Tokio task)
    let watcher_handle = std::thread::spawn(move || {
        let watcher = astera_watcher::FileWatcher::new(watcher_root, watcher_db);
        let (update_tx, update_rx) = std::sync::mpsc::channel();
        // Spawn the actual watch loop
        let watch_handle = std::thread::spawn(move || {
            watcher.watch(update_tx)  // Blocking loop — fine in std::thread
        });
        // Relay watcher events → broadcast channel → WebSocket clients
        while let Ok(result) = update_rx.recv() {
            astera_api::ws::broadcast_event(&watcher_event_tx, &event);
        }
    });

    // API server runs on Tokio (async)
    let api_handle = tokio::spawn(async move {
        astera_api::serve_with_broadcast(&api_db_path, port, event_tx, None).await
    });

    tokio::select! {
        _ = api_handle => {},
    }
    watcher_handle.join().unwrap();
}
```

This pattern — **blocking work in `std::thread`, async work in Tokio tasks, bridged by channels** — is idiomatic Rust. The file watcher uses `notify` (a synchronous crate), so it runs in a standard thread. Tokio's broadcast channel carries events from the watcher to WebSocket clients without blocking the async runtime.

```mermaid
flowchart LR
    subgraph "Standard Threads (blocking I/O)"
        W["📁 File Watcher\n(notify crate)"]
        W -->|"mpsc channel"| RELAY["🔄 Relay Thread"]
    end

    subgraph "Tokio Runtime (async I/O)"
        BROADCAST["📡 broadcast::channel"]
        RELAY -->|"broadcast_event()"| BROADCAST
        BROADCAST -->|"WebSocket\npush"| WS1["👤 Client 1"]
        BROADCAST -->|"WebSocket\npush"| WS2["👤 Client 2"]
        BROADCAST -->|"WebSocket\npush"| WS3["👤 Client 3"]
        HTTP["🌐 HTTP API\nREST endpoints"]
    end

    style W fill:#fff3e0,stroke:#ff9800,color:#000
    style RELAY fill:#fff3e0,stroke:#ff9800,color:#000
    style BROADCAST fill:#e3f2fd,stroke:#2196f3,color:#000
    style WS1 fill:#e8f5e9,stroke:#4caf50,color:#000
    style WS2 fill:#e8f5e9,stroke:#4caf50,color:#000
    style WS3 fill:#e8f5e9,stroke:#4caf50,color:#000
    style HTTP fill:#e3f2fd,stroke:#2196f3,color:#000
```

## The Restaurant Kitchen Analogy (Complete)

A Tokio runtime is like a professional restaurant kitchen:

| Kitchen Element | Tokio Equivalent |
|----------------|------------------|
| **The kitchen** | Tokio runtime — the entire execution environment |
| **Line cooks** | Worker threads (one per CPU core, typically) |
| **Order tickets** | Futures / async tasks |
| **Head chef** | Executor — decides what each cook works on |
| **Expeditor** | Reactor — watches the kitchen, signals when things are ready |
| **Station assignments** | Local task queues — each cook has their own queue |
| **Helping a busy station** | Work-stealing — idle cooks take tasks from busy ones |
| **The menu** | Your `Router::new().route(...)` — defines what can be ordered |
| **A table's order** | An HTTP request |
| **Cooking time** | I/O wait (database query, file read, network call) |
| **"Behind!" (shouting)** | `.await` — yielding control while waiting |

**The key insight:** One line cook can prepare appetizers for Table 1, while the soup is cooking (and they're not needed), then start the salad for Table 2. They never stand idle — they switch tasks when one task needs to wait. That's async on a single thread. Multiply that by 8 cooks, and you have Tokio's multi-threaded runtime.

## Key Terms

| Term | Meaning |
|------|---------|
| **Async/Await** | Language syntax for writing non-blocking code; creates futures that can be paused and resumed |
| **Future** | A value that represents an asynchronous computation (not ready yet) |
| **Runtime** | The engine that executes async code (executor + reactor + scheduler) |
| **Executor** | Component that polls futures to make them progress |
| **Reactor** | Component that monitors I/O events (epoll/kqueue/IOCP) and wakes tasks |
| **Scheduler** | Component that decides which task runs on which thread |
| **Task** | A spawned future that the executor manages |
| **Work-stealing** | When an idle thread takes a task from a busy thread's queue |
| **Poll** | The method the executor calls on a future to check if it's done |
| **`Pending`** | Future says "I'm not ready yet, come back later" |
| **`Ready`** | Future says "Here's the result" |
| **`.await`** | Pauses the current task until the future is ready, yielding to the runtime |
| **`tokio::spawn`** | Submit a future to the executor to run concurrently |
| **`tokio::select!`** | Wait for the first of several futures to complete |
| **`#[tokio::main]`** | Macro that creates a Tokio runtime and runs the async main function |
| **Broadcast channel** | A multi-producer, multi-consumer channel where every receiver gets every message |
| **Thread** | An OS-level execution context (heavier than a Tokio task) |
| **I/O event** | An OS notification that data is available (socket received data, file read complete) |
