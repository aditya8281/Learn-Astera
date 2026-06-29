# astera-watcher — File Watching & Incremental Updates

## What Does This Crate Do?

`astera-watcher` monitors the filesystem for changes and triggers incremental re-indexing. Instead of re-indexing the entire repository every time a file changes, it detects exactly which files changed and only re-processes those.

## The Problem

Without a file watcher, you'd have to run `astera index` manually every time you make a change. With thousands of files, re-indexing everything takes minutes. Most changes only affect 1-2 files — re-processing the other 999 is waste.

## How File Watching Works

```mermaid
flowchart TD
    FS["Filesystem<br/>(OS kernel events)"] --> Notify["notify crate<br/>(cross-platform watcher)"]
    Notify --> Debounce["Debouncer<br/>(500ms window)"]
    Debounce --> Collect["Collect changed paths"]
    Collect --> Hash["Hash comparison<br/>(did file actually change?)"]
    Hash -->|"Hash changed"| Parse["Re-parse changed files"]
    Hash -->|"Hash unchanged"| Skip["Skip — no work needed"]
    Parse --> Diff["Diff old vs new symbols"]
    Diff --> Remove["Remove stale nodes/edges"]
    Remove --> Insert["Insert new nodes/edges"]
    Insert --> Resolve["Re-resolve cross-file references"]
    Resolve --> Metrics["Recompute affected metrics"]
    Metrics --> Broadcast["WebSocket broadcast<br/>to connected clients"]

    style FS fill:#1C1C1C,color:#E8E8E8
    style Broadcast fill:#FF6B00,color:#000
```

## The Debouncer

When you run `git pull`, hundreds of files change in milliseconds. Without debouncing, Astera would try to re-index each file individually — hundreds of redundant index operations.

**Debouncing** collects all changes within a 500ms window, then processes them as a single batch:

```mermaid
sequenceDiagram
    participant FS as Filesystem
    participant Debounce as Debouncer
    participant Indexer as Indexer

    FS->>Debounce: file1.ts changed
    FS->>Debounce: file2.ts changed
    FS->>Debounce: file3.ts changed
    FS->>Debounce: file4.ts changed

    Note over Debounce: Wait 500ms for more changes...

    Debounce->>Indexer: Batch: [file1.ts, file2.ts, file3.ts, file4.ts]
    Indexer->>Indexer: Re-parse 4 files (not 4 separate operations)
```

## Hash Comparison

Not every file system event means the file actually changed. Editors often "touch" files (update timestamp) without modifying content. Hash comparison detects this:

1. Read the file
2. Compute SHA-256 hash
3. Compare with stored hash from last index
4. Only re-parse if hash differs

This eliminates false positives — no wasted work on unchanged files.

## Deletion Detection

The watcher handles all file operations:

| Event | Action |
|-------|--------|
| **Created** | Parse new file, add nodes/edges |
| **Modified** | Re-parse, diff old vs new, update graph |
| **Renamed** | Update file paths, preserve node relationships |
| **Deleted** | Remove all nodes/edges from that file |

Deletion is critical — without it, deleted files would leave orphaned nodes in the graph forever.

## Incremental Update Strategy

```mermaid
flowchart TD
    A["File changed"] --> B["Re-parse file<br/>(tree-sitter)"]
    B --> C["New symbol set<br/>(functions, classes, etc.)"]
    C --> D["Compare with old symbol set"]
    D --> E["Removed symbols?<br/>Delete their nodes/edges"]
    D --> F["Added symbols?<br/>Insert new nodes/edges"]
    D --> G["Modified symbols?<br/>Update node properties"]
    E --> H["Cross-file references?<br/>Re-resolve imports"]
    F --> H
    G --> H
    H --> I["Recompute metrics<br/>for affected modules"]
    I --> J["WebSocket: index_completed"]

    style A fill:#FF6B00,color:#000
    style J fill:#00E5CC,color:#000
```

## Daemon Mode

When you run `astera watch`, Astera enters daemon mode:

1. Full index (initial build)
2. Start file watcher
3. Serve API + frontend
4. Re-index on file changes
5. Broadcast progress via WebSocket

This means the index is always up-to-date — open the web UI and it reflects the current state of your code.

## Key Terms

| Term | Meaning |
|------|---------|
| **File watcher** | System that monitors filesystem for changes |
| **Debouncing** | Delaying action until rapid changes stop |
| **Incremental update** | Re-processing only changed files, not everything |
| **Hash comparison** | Detecting actual content changes vs timestamp touches |
| **SHA-256** | Cryptographic hash function — same input always produces same output |
| **notify** | Rust crate for cross-platform file system events |
| **Daemon** | Long-running background process |
| **Orphaned nodes** | Nodes left in graph after their source file is deleted |
| **Batch processing** | Handling multiple changes as a single operation |
