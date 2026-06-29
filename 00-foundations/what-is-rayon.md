# What Is Rayon?

## The Problem: Parsing Thousands of Files Is Slow

Astera indexes entire repositories. A medium-sized project might have:

- **2,000 source files** across TypeScript, Python, Rust, Go, C, C++, Java
- **Each file** needs to be parsed by tree-sitter, then symbols extracted
- **Sequential processing** (one file at a time) takes seconds for large repos
- **Users expect** near-instant indexing — they want to see results immediately

The question: how do you make parsing thousands of files as fast as possible?

## Parallelism vs Concurrency

These terms are often confused. Here's the precise distinction:

| Concept | What it means | Restaurant analogy |
|---------|--------------|-------------------|
| **Concurrency** | Multiple tasks making progress during overlapping time periods | One waiter serving multiple tables — switching between them |
| **Parallelism** | Multiple tasks executing *at the exact same time* on different cores | Multiple chefs cooking *different dishes simultaneously* |

```mermaid
flowchart LR
    subgraph "Concurrency (1 chef, 3 orders)"
        direction TB
        CC1["Chef starts\nAppetizer"] -->|"switch!"| CC2["Chef starts\nMain Course"]
        CC2 -->|"switch!"| CC3["Chef starts\nDessert"]
        CC3 -->|"switch!"| CC4["Chef finishes\nAppetizer"]
        CC4 -->|"switch!"| CC5["Chef finishes\nMain Course"]
        CC5 -->|"switch!"| CC6["Chef finishes\nDessert"]
    end

    subgraph "Parallelism (3 chefs, 3 orders)"
        direction TB
        PC1["Chef 1:\nAppetizer"] ~~~ PC2["Chef 2:\nMain Course"]
        PC2 ~~~ PC3["Chef 3:\nDessert"]
        PC1 --> PF1["All done!\n~same time"]
        PC2 --> PF1
        PC3 --> PF1
    end

    style CC1 fill:#fff3e0,stroke:#ff9800,color:#000
    style CC2 fill:#fff3e0,stroke:#ff9800,color:#000
    style CC3 fill:#fff3e0,stroke:#ff9800,color:#000
    style CC4 fill:#fff3e0,stroke:#ff9800,color:#000
    style CC5 fill:#fff3e0,stroke:#ff9800,color:#000
    style CC6 fill:#fff3e0,stroke:#ff9800,color:#000
    style PC1 fill:#c8e6c9,stroke:#388e3c,color:#000
    style PC2 fill:#e3f2fd,stroke:#2196f3,color:#000
    style PC3 fill:#f3e5f5,stroke:#9c27b0,color:#000
    style PF1 fill:#c8e6c9,stroke:#388e3c,color:#000
```

For Astera, we want **parallelism**: parse 50 files simultaneously on 8 CPU cores, not parse them one at a time.

## The Naive Approach: Manual Threads

The obvious approach is to use OS threads directly:

```rust
use std::thread;

fn parse_files_parallel(files: Vec<(String, Vec<u8>)>) {
    let mut handles = vec![];

    for (path, content) in files {
        let handle = thread::spawn(move || {
            // Parse one file
            parse(&content, &language)
        });
        handles.push(handle);
    }

    // Collect results
    let results: Vec<_> = handles.into_iter()
        .map(|h| h.join().unwrap())
        .collect();
}
```

This works, but has serious problems:

| Problem | What happens |
|---------|-------------|
| **Thread explosion** | 2,000 files → 2,000 threads → each thread uses ~1MB stack → 2GB RAM wasted |
| **No work balancing** | Thread 1 gets a tiny 50-line file, Thread 2 gets a 5,000-line monster — Thread 1 finishes and sits idle |
| **Creation overhead** | Creating/destroying thousands of OS threads is expensive |
| **No data safety** | Threads share nothing by default; passing data between them requires synchronization |

## How Rayon Works

Rayon solves all of these problems with a simple API: **parallel iterators**.

### The Core Idea: `.par_iter()` Instead of `.iter()`

```rust
// Sequential — one file at a time
let results: Vec<_> = files.iter()
    .map(|(path, lang, content, hash)| parse_and_extract(content, lang))
    .collect();

// Parallel — all files at once, using all CPU cores
let results: Vec<_> = files.par_iter()
    .map(|(path, lang, content, hash)| parse_and_extract(content, lang))
    .collect();
```

That's it. You change `.iter()` to `.par_iter()` and Rayon handles everything else:

1. **Creates a thread pool** (one thread per CPU core, by default)
2. **Divides the work** into chunks (not one thread per item)
3. **Distributes chunks** to worker threads
4. **Balances load** automatically via work-stealing
5. **Collects results** in order (preserving the original sequence)

### Rayon's Work-Stealing Thread Pool

```mermaid
flowchart TB
    subgraph "Rayon Thread Pool (4 worker threads)"
        W1["Worker 1\nChunk: files[0..500]\nParsing file 247..."]
        W2["Worker 2\nChunk: files[500..1000]\nParsing file 831..."]
        W3["Worker 3\nChunk: files[1000..1500]\nParsing file 1422...\n(stuck on a big file)"]
        W4["Worker 4\nChunk: files[1500..2000]\nParsing file 1999...\n(done early!)"]

        W4 -->|"steals chunk\nfrom Worker 3"| W3
    end

    ITERATOR["par_iter() on\n2,000 files"]
    ITERATOR -->|"divides into\nchunks"| W1
    ITERATOR -->|"divides into\nchunks"| W2
    ITERATOR -->|"divides into\nchunks"| W3
    ITERATOR -->|"divides into\nchunks"| W4

    style ITERATOR fill:#e3f2fd,stroke:#2196f3,color:#000
    style W1 fill:#c8e6c9,stroke:#388e3c,color:#000
    style W2 fill:#c8e6c9,stroke:#388e3c,color:#000
    style W3 fill:#fff3e0,stroke:#ff9800,color:#000
    style W4 fill:#ffcdd2,stroke:#e53935,color:#000
```

**How it works step by step:**

1. `par_iter()` creates a **ParallelIterator** — it knows the total number of items but hasn't started yet.
2. When `.collect()` is called, Rayon creates a thread pool (or reuses an existing one).
3. The iterator is split into **chunks** using a `split()` method — each chunk is a sub-range of the original iterator.
4. Chunks are distributed to workers. If a worker finishes its chunk early, it **steals** from a busier worker's queue.
5. Results are collected in the **original order** — guaranteed.

### The Split Strategy

Rayon doesn't just blindly split in half. It uses a recursive split strategy:

```mermaid
flowchart TB
    ROOT["2,000 files"] -->|"split"| L["Files 0..1000"]
    ROOT -->|"split"| R["Files 1000..2000"]
    L -->|"split"| LL["Files 0..500"]
    L -->|"split"| LR["Files 500..1000"]
    R -->|"split"| RL["Files 1000..1500"]
    R -->|"split"| RR["Files 1500..2000"]

    LL --> W1["Worker 1\n0..500"]
    LR --> W2["Worker 2\n500..1000"]
    RL --> W3["Worker 3\n1000..1500"]
    RR --> W4["Worker 4\n1500..2000"]

    style ROOT fill:#e3f2fd,stroke:#2196f3,color:#000
    style L fill:#e8f5e9,stroke:#4caf50,color:#000
    style R fill:#e8f5e9,stroke:#4caf50,color:#000
    style LL fill:#c8e6c9,stroke:#388e3c,color:#000
    style LR fill:#c8e6c9,stroke:#388e3c,color:#000
    style RL fill:#c8e6c9,stroke:#388e3c,color:#000
    style RR fill:#c8e6c9,stroke:#388e3c,color:#000
    style W1 fill:#fff3e0,stroke:#ff9800,color:#000
    style W2 fill:#fff3e0,stroke:#ff9800,color:#000
    style W3 fill:#fff3e0,stroke:#ff9800,color:#000
    style W4 fill:#fff3e0,stroke:#ff9800,color:#000
```

This recursive splitting means each worker gets a **balanced amount of work**, and the granularity adapts to the data size.

## Why Rayon Over Manual Threads?

| Criteria | Manual Threads | Rayon |
|----------|---------------|-------|
| **Code change** | Major rewrite (spawn, join, channels) | Change `.iter()` → `.par_iter()` |
| **Thread management** | Manual (create, join, handle panics) | Automatic (pool is created once, reused) |
| **Load balancing** | None (static assignment) | Work-stealing (dynamic rebalancing) |
| **Memory** | 1 thread = ~1MB stack | Pool of N threads, shared work queues |
| **Ordering** | Manual (need channels or mutexes) | Guaranteed (results in original order) |
| **Safety** | Easy to introduce data races | Iterator adapters are safe by construction |
| **Performance** | Depends on your implementation | Highly optimized (benchmarked against hand-written) |

The Restaurant Analogy:

Imagine you run a restaurant with a kitchen. You could:

1. **Manual threads approach:** Hire a new cook for every order. When the restaurant has 200 orders, you have 200 cooks crammed into the kitchen. Most of them are standing around doing nothing because the kitchen has limited counter space.

2. **Rayon approach:** Hire 8 skilled cooks (one per CPU core). Give them a stack of order tickets. When a cook finishes their stack, they walk over and take tickets from whoever has the most left. No wasted cooks, no idle time, perfectly balanced workload.

## The Restaurant Kitchen Analogy (Complete)

| Kitchen Element | Rayon Equivalent |
|----------------|------------------|
| **The kitchen** | Rayon's thread pool |
| **Line cooks** | Worker threads (one per CPU core) |
| **Order tickets** | Items in the iterator (source files to parse) |
| **Stack of tickets** | A chunk of work (a range of the iterator) |
| **"I'm done with my stack!"** | Worker finishes its chunk |
| **Walking to another station** | Work-stealing |
| **The head chef** | Rayon's internal scheduler (coordinates splitting and distribution) |
| **Each cook working independently** | No shared mutable state — each task is self-contained |

## Astera's Usage of Rayon

Astera uses Rayon in two critical paths:

### 1. Parallel File Parsing (The Main Index)

When you run `astera index`, Astera discovers all source files and parses them in parallel:

```rust
// crates/astera/src/main.rs

use rayon::prelude::*;

// Phase 1: Collect all files that need indexing (sequential — DB writes)
let mut parse_tasks = Vec::with_capacity(total_files);
for (rel_path, language, content, hash) in &files {
    let needs_index = match db.file_has_changed(rel_path, hash) {
        Ok(true) | Err(_) => true,
        Ok(false) => false,
    };
    if !needs_index {
        continue;
    }
    parse_tasks.push((rel_path.clone(), language.clone(), file_id, content.clone()));
}

// Phase 2: Parse EVERYTHING in parallel ← THIS IS THE RAYON PART
let parse_results: Vec<Option<(String, i64, ParseOutput)>> = parse_tasks
    .par_iter()     // ← .par_iter() instead of .iter()
    .map(|(rel_path, language, file_id, content)| {
        let mut parsed = match parse(content, language) {
            Ok(p) => p,
            Err(e) => {
                tracing::warn!("Parse failed for {}: {}", rel_path, e);
                return None;
            }
        };
        parsed.file_id = *file_id;
        let output = Extractor::extract(&parsed);
        if output.nodes.is_empty() && output.edges.is_empty() {
            return None;
        }
        Some((rel_path.clone(), *file_id, output))
    })
    .collect();

// Phase 3: Store results in DB (sequential — DB writes)
for result in parse_results.iter().flatten() {
    // ... insert nodes and edges ...
}
```

**What happens behind the scenes:**

```mermaid
flowchart LR
    subgraph "Phase 1: Sequential"
        S1["Walk filesystem"] --> S2["Insert files\ninto DB"]
        S2 --> S3["Build parse_tasks\nVec"]
    end

    subgraph "Phase 2: Parallel (Rayon)"
        P1["parse_tasks\n(par_iter)"] --> P2["Worker 1:\nparse file 1-500"]
        P1 --> P3["Worker 2:\nparse file 501-1000"]
        P1 --> P4["Worker 3:\nparse file 1001-1500"]
        P1 --> P5["Worker 4:\nparse file 1501-2000"]
        P2 --> COLLECT["collect()\nResults in order"]
        P3 --> COLLECT
        P4 --> COLLECT
        P5 --> COLLECT
    end

    subgraph "Phase 3: Sequential"
        COLLECT --> D1["Insert nodes\ninto DB"]
        D1 --> D2["Insert edges\ninto DB"]
    end

    style S1 fill:#e8f5e9,stroke:#4caf50,color:#000
    style S2 fill:#e8f5e9,stroke:#4caf50,color:#000
    style S3 fill:#e8f5e9,stroke:#4caf50,color:#000
    style P1 fill:#e3f2fd,stroke:#2196f3,color:#000
    style P2 fill:#e3f2fd,stroke:#2196f3,color:#000
    style P3 fill:#e3f2fd,stroke:#2196f3,color:#000
    style P4 fill:#e3f2fd,stroke:#2196f3,color:#000
    style P5 fill:#e3f2fd,stroke:#2196f3,color:#000
    style COLLECT fill:#f3e5f5,stroke:#9c27b0,color:#000
    style D1 fill:#fff3e0,stroke:#ff9800,color:#000
    style D2 fill:#fff3e0,stroke:#ff9800,color:#000
```

**Why the three phases?**

- **Phase 1 (sequential):** Database writes must be serialized — SQLite doesn't handle concurrent writes well. So we build the task list first.
- **Phase 2 (parallel):** Parsing is pure computation — no shared state, no I/O contention. This is where Rayon shines. Each file is parsed independently.
- **Phase 3 (sequential):** Again, database writes. We batch them for efficiency.

### 2. Parallel Workspace Indexing

The workspace command indexes multiple repositories. Same pattern, different scale:

```rust
// crates/astera/src/main.rs (workspace_index)

use rayon::prelude::*;

for repo in &config.repos {
    // Phase 2: Parse files in parallel
    let parse_results: Vec<Option<(String, i64, ParseOutput)>> = parse_tasks
        .par_iter()
        .map(|(rel_path, language, file_id, content)| {
            let mut parsed = match parse(content, language) {
                Ok(p) => p,
                Err(_) => return None,
            };
            parsed.file_id = *file_id;
            let output = Extractor::extract(&parsed);
            if output.nodes.is_empty() && output.edges.is_empty() {
                return None;
            }
            Some((rel_path.clone(), *file_id, output))
        })
        .collect();
}
```

### 3. Why NOT Parallelize Database Writes?

You might wonder: "Why not also parallelize Phase 3?"

The answer is SQLite's write model:

```mermaid
flowchart LR
    subgraph "SQLite Write Lock"
        W1["Thread 1\nINSERT nodes"] -->|"holds lock"| DB[("index.db")]
        W2["Thread 2\nINSERT nodes"] -->|"must wait ⏳"| DB
        W3["Thread 3\nINSERT nodes"] -->|"must wait ⏳"| DB
    end

    style W1 fill:#c8e6c9,stroke:#388e3c,color:#000
    style W2 fill:#ffcdd2,stroke:#e53935,color:#000
    style W3 fill:#ffcdd2,stroke:#e53935,color:#000
    style DB fill:#e3f2fd,stroke:#2196f3,color:#000
```

SQLite uses file-level locking for writes. If three threads try to write simultaneously, two will block waiting for the lock. This adds contention overhead without any benefit — you'd be slower than sequential.

So Astera's strategy is: **parallelize the CPU-bound work (parsing), serialize the I/O-bound work (database writes)**. This is the optimal split for most applications.

## Performance Impact

Let's estimate the speedup from parallelization. On a typical laptop with 8 CPU cores:

| Phase | Sequential (1 core) | Parallel (8 cores) | Speedup |
|-------|--------------------|--------------------|---------|
| **Parsing 2,000 files** | 2,000 × 5ms = 10s | ~10s / 8 = 1.25s | **8x** |
| **Database writes** | 2,000 × 1ms = 2s | 2s (unchanged) | 1x |
| **Total** | **12s** | **~3.25s** | **~3.7x** |

The overall speedup isn't 8x because the database writes are sequential — but the parsing (which is the bottleneck) gets the full 8x speedup.

The Restaurant Analogy: If your bottleneck is the oven (sequential I/O), adding more chefs (CPU cores) doesn't make the oven cook faster. But if the bottleneck is the prep work (CPU-bound parsing), more chefs means dramatically faster prep. Rayon helps with the prep work.

## Rayon's Key Abstractions

### Parallel Iterators

Rayon extends Rust's iterator trait with parallel versions:

```rust
use rayon::prelude::*;

// parallel iterator over a slice
let sum: i32 = (1..=1000).into_par_iter().sum();

// parallel iterator over a Vec
let doubled: Vec<i32> = numbers.par_iter().map(|x| x * 2).collect();

// parallel filter
let long_files: Vec<_> = files.par_iter()
    .filter(|(_, _, content, _)| content.len() > 10_000)
    .collect();

// parallel fold (reduction)
let total_lines: usize = files.par_iter()
    .map(|(_, _, content, _)| content.iter().filter(|&&b| b == b'\n').count())
    .sum();
```

### Parallel Bridge (from sync to parallel)

If you need to parallelize a sync closure:

```rust
use rayon::prelude::*;

let results: Vec<_> = (0..1000)
    .into_par_iter()           // Create parallel iterator from range
    .map(|i| {
        // This closure runs in parallel — no shared mutable state!
        let result = heavy_computation(i);
        result
    })
    .collect();
```

### Key Safety Property: No Shared Mutable State

Rayon's iterator adapters enforce that each closure gets **exclusive access** to its data. This means:

- **No data races** — each worker operates on different elements
- **No locks needed** — no contention, no deadlocks
- **Compiler-enforced** — Rust's ownership system prevents you from accidentally sharing mutable state

```rust
// ✅ Safe — each closure gets exclusive access to its element
let results: Vec<_> = files.par_iter()
    .map(|file| parse(file))    // Each thread gets a different file
    .collect();

// ❌ Compile error — can't mutate shared state
let count = AtomicUsize::new(0);
files.par_iter().for_each(|file| {
    count.fetch_add(1, Ordering::SeqCst);  // Not how Rayon is meant to be used
    parse(file);
});
// Use .count() instead — Rayon handles the aggregation internally
let count = files.par_iter().count();
```

## Rayon vs Tokio: Different Tools for Different Jobs

| Dimension | Rayon | Tokio |
|-----------|-------|-------|
| **Purpose** | CPU-bound parallelism | I/O-bound concurrency |
| **When to use** | Parsing, computation, data processing | Network I/O, file I/O, database queries |
| **Thread count** | One per CPU core (maximizes CPU usage) | One per core + tasks (maximizes I/O throughput) |
| **Work distribution** | Split data into chunks, distribute evenly | Schedule tasks, wake on I/O completion |
| **Blocking is OK?** | Yes — that's the whole point | No — blocking one task blocks the whole thread |
| **Astera usage** | `par_iter()` in `index_command` | `#[tokio::main]` in `serve` and `watch` |

**They're complementary.** Astera uses Rayon for the heavy CPU work (parsing 2,000 files across 8 language grammars) and Tokio for the network I/O (handling HTTP requests and WebSocket connections). Using both together gives you the best of both worlds.

## Key Terms

| Term | Meaning |
|------|---------|
| **Parallelism** | Multiple tasks executing simultaneously on different CPU cores |
| **Concurrency** | Multiple tasks making progress during overlapping time periods (not necessarily at the same instant) |
| **Thread pool** | A fixed set of threads that execute tasks from a shared queue |
| **Work-stealing** | When an idle thread takes a task from a busy thread's queue |
| **Parallel iterator** | An iterator that can process elements in parallel across multiple threads |
| **`par_iter()`** | Create a parallel iterator over a collection (Rayon's core API) |
| **Split strategy** | How Rayon divides work into chunks for distribution |
| **Data race** | When two threads access the same memory and at least one writes, causing undefined behavior (prevented by Rayon's design) |
| **CPU-bound** | Work limited by CPU speed (parsing, computation, encryption) |
| **I/O-bound** | Work limited by external operations (network, disk, database) |
| **Chunk** | A subset of the iterator's elements assigned to one worker thread |
| **Rayon** | A data parallelism library for Rust (by Niko Matsakis, Rust language team member) |
| **`IntoParallelIterator`** | Trait that converts a type into a parallel iterator |
| **`ParallelIterator`** | Trait providing parallel adapter methods (`.map()`, `.filter()`, `.collect()`) |
| **Atomic** | A type that can be safely shared between threads (used for counters, flags) |
