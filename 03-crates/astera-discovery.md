# astera-discovery: Finding Files

## What It Does

**astera-discovery** walks the filesystem, finds source files, and classifies them by language. It's the "mailroom" — it finds and delivers files to the parser.

Think of it like a librarian cataloging a new donation of books. They walk through the boxes (directory tree), check which shelf each book belongs on (language classification), skip the magazines and newspapers (ignored files), and produce a catalog (file list) that the rest of the library can use.

## The Discovery Pipeline

```mermaid
flowchart LR
    ROOT["📁 Project Root<br/><i>/path/to/repo</i>"]
    WALK["🚶 Walk Directory<br/><i>ignore::WalkBuilder<br/>Respects .gitignore</i>"]
    FILTER{"🚫 Apply Ignore Rules<br/><i>.gitignore + .asteraignore<br/>+ default excludes</i>"}
    CLASSIFY["🏷️ Classify Language<br/><i>Map file extension<br/>→ language name</i>"]
    COMPUTE["🔢 Compute Metadata<br/><i>SHA-256 hash, line count,<br/>file size, mtime</i>"]
    OUTPUT["📋 File List<br/><i>Vec of FileInfo structs<br/>ready for parsing</i>"]

    ROOT --> WALK --> FILTER --> CLASSIFY --> COMPUTE --> OUTPUT
```

## How It Works

### Step 1: Walk Directory Tree

The `FileWalker` uses the `ignore` crate (same library that ripgrep uses) to walk the directory tree efficiently:

```rust
pub struct FileWalker {
    root: String,
    exclude_patterns: Vec<String>,
    _language_map: HashMap<String, &'static str>,
}

impl FileWalker {
    pub fn walk(&self) -> Vec<FileInfo> {
        let mut walker = WalkBuilder::new(&root_path);
        walker.standard_filters(true);  // Use .gitignore
        walker.hidden(true);            // Skip hidden files

        // Custom filter for additional excludes
        walker.filter_entry(move |entry| {
            let name = entry.file_name().to_str().unwrap_or("");
            if name.starts_with('.') { return false; }
            // Check exclude patterns
            // ...
        });

        for result in walker.build() {
            // Process each entry...
        }
    }
}
```

**Why `ignore` crate?** It's battle-tested (used by ripgrep), handles edge cases (symlinks, permissions, .gitignore parsing), and is fast (parallel walking).

### Step 2: Apply Ignore Rules

Three layers of ignore rules prevent unnecessary files from being indexed:

```mermaid
flowchart TD
    FILE["📄 File on Disk"]

    GITIGNORE{"📋 .gitignore<br/><i>Git's ignore rules</i>"}
    ASTERAIGNORE{"📋 .asteraignore<br/><i>Astera-specific ignores</i>"}
    DEFAULTS{"📋 Default Excludes<br/><i>Built-in skip list</i>"}

    SKIP1["⏭️ Skip"]
    SKIP2["⏭️ Skip"]
    SKIP3["⏭️ Skip"]
    INDEX["✅ Index This File"]

    FILE --> GITIGNORE
    GITIGNORE -->|"ignored"| SKIP1
    GITIGNORE -->|"not ignored"| ASTERAIGNORE
    ASTERAIGNORE -->|"ignored"| SKIP2
    ASTERAIGNORE -->|"not ignored"| DEFAULTS
    DEFAULTS -->|"excluded"| SKIP3
    DEFAULTS -->|"not excluded"| INDEX
```

**Default excludes** (always skipped):
```
.git/           ← Git metadata (huge, not source code)
node_modules/   ← npm dependencies (thousands of files)
target/         ← Rust build artifacts
build/          ← Java/C build outputs
dist/           ← Bundled frontend assets
.astera/        ← Astera's own database
.claude/        ← AI assistant files
```

**Custom ignores** (`.asteraignore` file):
```
# Add your own patterns
*.generated.rs
tests/fixtures/
docs/
```

**Why three layers?** Each serves a different purpose:
- `.gitignore` is universal — every developer already has one
- `.asteraignore` is Astera-specific — you might want to index files that git tracks but Astera shouldn't analyze
- Default excludes cover the common case — you almost never want to index `node_modules/`

### Step 3: Classify by Language

Extension → language mapping:

```mermaid
flowchart LR
    subgraph Rust[".rs"]
        RS["Rust"]
    end

    subgraph Python[".py"]
        PY["Python"]
    end

    subgraph TypeScript[".ts", ".tsx"]
        TS["TypeScript"]
    end

    subgraph JavaScript[".js", ".jsx", ".mjs", ".cjs"]
        JS["JavaScript"]
    end

    subgraph Go[".go"]
        GO["Go"]
    end

    subgraph C[".c", ".h"]
        C_LANG["C"]
    end

    subgraph Cpp[".cpp", ".hpp", ".cc", ".hh", ".cxx", ".hxx"]
        CPP["C++"]
    end

    subgraph Java[".java"]
        JAVA["Java"]
    end

    RS --> PARSE["🌲 tree-sitter<br/>grammar"]
    PY --> PARSE
    TS --> PARSE
    JS --> PARSE
    GO --> PARSE
    C_LANG --> PARSE
    CPP --> PARSE
    JAVA --> PARSE
```

| Extension | Language | Tree-sitter Grammar |
|-----------|----------|-------------------|
| `.rs` | Rust | `tree_sitter_rust` |
| `.py` | Python | `tree_sitter_python` |
| `.ts` | TypeScript | `tree_sitter_typescript` |
| `.tsx` | TypeScript (JSX) | `tree_sitter_typescript` (TSX mode) |
| `.js`, `.jsx`, `.mjs`, `.cjs` | JavaScript | `tree_sitter_javascript` |
| `.go` | Go | `tree_sitter_go` |
| `.c`, `.h` | C | `tree_sitter_c` |
| `.cpp`, `.hpp`, `.cc`, `.hh`, `.cxx`, `.hxx` | C++ | `tree_sitter_cpp` |
| `.java` | Java | `tree_sitter_java` |

**What about unknown extensions?** They're silently skipped. The `classify_language()` function returns `None` for unrecognized extensions, and the walker continues to the next file.

### Step 4: Compute Metadata

For each file, discovery computes:

```rust
FileInfo {
    id: None,                          // Set later by storage
    repo_root: self.root.clone(),
    relative_path: "src/main.rs".into(),
    language: "rust".into(),
    hash: compute_hash(&content),      // SHA-256 for change detection
    size: content.len() as u64,        // Bytes
    line_count: count_lines(&content), // Number of newlines
    indexed_at: None,                  // Set by storage
    last_modified: modified,           // File mtime (RFC 3339)
}
```

**Why compute SHA-256?** It's used for **incremental re-indexing**. When `astera watch` detects a file change, it compares the new hash with the stored hash. If they match, the file is skipped — no re-parsing needed. This makes re-indexing fast because unchanged files are never touched.

### Step 5: Return File List

The walker returns a `Vec<FileInfo>` — all discovered files with metadata, ready for parsing.

## Error Handling

Discovery is resilient to filesystem errors:

```rust
for result in walker.build() {
    let entry = match result {
        Ok(e) => e,
        Err(e) => {
            warn!("Walk error: {}", e);  // Log and skip
            continue;
        }
    };

    let content = match std::fs::read(&path) {
        Ok(c) => c,
        Err(e) => {
            warn!("Failed to read {:?}: {}", path, e);  // Log and skip
            continue;
        }
    };
}
```

**Philosophy**: A single unreadable file shouldn't crash the entire index. Discovery logs warnings and continues. This is important because:
- Repos often have files with weird permissions
- Symbolic links might point to non-existent targets
- Race conditions: files might be deleted between discovery and reading

## Why Separate?

Discovery is independent of parsing. You might want to:
- **List files without parsing them**: `astera stats` shows file counts
- **Count files by language**: "How many TypeScript files do we have?"
- **Check which files would be indexed**: Preview before committing to a full index
- **Filter files for specific purposes**: "Show me all Python files modified this week"

Keeping discovery separate means you can use it for these purposes without invoking the parser.

## Performance

Discovery is fast because of three optimizations:

### 1. Respects .gitignore

The `ignore` crate parses `.gitignore` and prunes entire directories before entering them. For a typical JavaScript project:
- `node_modules/` (10,000+ files) → **skipped entirely** (0ms)
- `.git/` (thousands of objects) → **skipped entirely** (0ms)
- Only actual source files are visited

### 2. Parallel Walking

`WalkBuilder` uses multiple threads to walk the directory tree in parallel. On a fast SSD, this can process 10,000+ files per second.

### 3. Early Filtering

Non-source files (images, binaries, configs) are filtered out by extension matching before any I/O:

```
README.md    → skipped (not a source extension)
package.json → skipped (not a source extension)
image.png    → skipped (not a source extension)
main.rs      → classified as Rust → indexed
```

**Typical performance**:
- Small project (100 files): < 10ms
- Medium project (1,000 files): ~50ms
- Large project (10,000 files): ~500ms
- Monorepo (100,000 files): ~5s

The bottleneck is filesystem I/O (stat calls, reading file contents for hashing). On fast SSDs, discovery is rarely the bottleneck — parsing is.

## Key Terms

| Term | Meaning |
|------|---------|
| **Filesystem walk** | Recursively visiting all files in a directory tree |
| **Ignore rules** | Patterns that tell which files/directories to skip |
| **Language classification** | Determining which programming language a file uses (by extension) |
| **Extension mapping** | File extension → language name mapping |
| **SHA-256 hash** | Cryptographic hash used for change detection (same content = same hash) |
| **Incremental indexing** | Only re-indexing files that have changed since last index |
| **WalkBuilder** | Builder pattern from the `ignore` crate for configuring directory walks |
| **Early filtering** | Skipping non-source files before doing expensive I/O |
| **FileInfo** | Struct containing all metadata about a discovered file |
