# Clippy and Code Formatting

## What Is Clippy?

**Clippy** is Rust's linter — it finds code that could be better, even if it's not wrong. It's like a spell-checker for code: your code might work perfectly, but Clippy suggests ways to make it more idiomatic, more efficient, or easier to read.

```rust
// Clippy warns: "this could be simplified"
if condition == true {
    do_something();
}

// Clippy suggests:
if condition {
    do_something();
}
```

The first version isn't wrong — it works fine. But the second version is more idiomatic Rust, and Clippy catches thousands of patterns like this.

## The CI Quality Gate

Every code change in Astera must pass through a series of quality checks before it can be merged:

```mermaid
flowchart TD
    A["Code change<br/>(your commit)"] --> B["cargo fmt --check<br/>Is code formatted?"]
    B -->|"❌ Not formatted"| C["cargo fmt<br/>Auto-format all code"]
    C --> B
    B -->|"✅ Formatted"| D["cargo clippy --workspace -- -D warnings<br/>Any lint warnings?"]
    D -->|"❌ Warnings found"| E["Fix warnings in code"]
    E --> D
    D -->|"✅ Zero warnings"| F["cargo test<br/>All 154 tests pass?"]
    F -->|"❌ Tests fail"| G["Fix failing tests"]
    G --> F
    F -->|"✅ All pass"| H["cargo build<br/>Builds successfully?"]
    H -->|"❌ Build error"| I["Fix compilation errors"]
    I --> H
    H -->|"✅ Clean build"| J["Merge to main"]

    style A fill:#FF6B00,color:#000
    style J fill:#00E5CC,color:#000
    style C fill:#FFAA00,color:#000
    style E fill:#FFAA00,color:#000
    style G fill:#FF4444,color:#FFF
    style I fill:#FF4444,color:#FFF
```

This gate runs in CI (Continuous Integration) on every push. If any check fails, the build fails and the code can't be merged.

## The Pre-commit Hook

Before you even push, Astera's pre-commit hook catches issues locally:

```mermaid
flowchart TD
    A["git commit"] --> B["Pre-commit hook runs"]
    B --> C["cargo fmt --check"]
    C -->|"Not formatted"| D["❌ Commit blocked<br/>Run: cargo fmt"]
    C -->|"Formatted"| E["cargo clippy --workspace -- -D warnings"]
    E -->|"Warnings"| F["❌ Commit blocked<br/>Fix warnings first"]
    E -->|"Clean"| G["cargo test"]
    G -->|"Tests fail"| H["❌ Commit blocked<br/>Fix tests first"]
    G -->|"All pass"| I["✅ Commit accepted"]

    style A fill:#FF6B00,color:#000
    style I fill:#00E5CC,color:#000
    style D fill:#FF4444,color:#FFF
    style F fill:#FF4444,color:#FFF
    style H fill:#FF4444,color:#FFF
```

This catches formatting and lint issues *before* they reach CI, saving time and keeping the commit history clean.

## Running Clippy

```bash
# Check for warnings
cargo clippy

# Treat warnings as errors (CI mode)
cargo clippy --workspace -- -D warnings

# Fix some warnings automatically
cargo clippy --fix

# Check specific crate
cargo clippy -p astera-parser

# Verbose output (see what Clippy is checking)
cargo clippy --workspace -- -D warnings -W clippy::pedantic
```

## Common Clippy Warnings

### 1. Unnecessary Clone

```rust
// ❌ Bad: clones data unnecessarily
let name = user.name.clone();
println!("{}", name);

// ✅ Good: borrows instead
println!("{}", user.name);
```

Cloning creates a new copy of the data. If you only need to read it, borrowing (`&`) is free and doesn't allocate memory.

### 2. Redundant Closure

```rust
// ❌ Bad: unnecessary closure wrapper
let doubles: Vec<i32> = numbers.iter().map(|x| double(*x)).collect();

// ✅ Good: direct function reference
let doubles: Vec<i32> = numbers.iter().map(double).collect();
```

The closure `|x| double(*x)` is doing nothing that `double` doesn't already do. Less code = less to maintain.

### 3. Useless Rotation

```rust
// ❌ Bad: rotating a vector by its length (does nothing)
let v = vec![1, 2, 3];
v.rotate_left(v.len());

// ✅ Good: just don't rotate
```

This is a common mistake where someone thinks `rotate_left(len)` shifts elements, but it actually returns the vector to its original position.

### 4. Manual Implementation

```rust
// ❌ Bad: manually implementing what std provides
let max = if a > b { a } else { b };

// ✅ Good: use std
let max = a.max(b);
```

Rust's standard library has well-tested, optimized implementations. Use them.

### 5. Needless Borrow

```rust
// ❌ Bad: borrowing when not needed
let len = &string.len();

// ✅ Good: just use the value
let len = string.len();
```

`string.len()` already returns a `usize`. Taking a reference adds complexity without benefit.

### 6. Single Match to If-Let

```rust
// ❌ Bad: match with only one meaningful arm
match value {
    Some(x) => process(x),
    _ => {},
}

// ✅ Good: if-let is cleaner
if let Some(x) = value {
    process(x);
}
```

## Clippy Lint Categories

Clippy organizes its lints into categories:

| Category | What It Catches | Severity |
|----------|----------------|----------|
| **correctness** | Likely bugs (wrong logic) | ❌ Error-level |
| **suspicious** | Very suspicious code | ⚠️ Warning |
| **style** | Non-idiomatic Rust style | 💡 Suggestion |
| **complexity** | Code that can be simplified | 🔧 Refactor |
| **perf** | Performance improvements | ⚡ Optimization |
| **pedantic** | Extra-strict lints (opt-in) | 📏 Strict |

Astera uses the default set plus some pedantic lints for extra code quality.

## What Is rustfmt?

**rustfmt** is Rust's code formatter — it makes all code look the same. Like a spell-checker but for style.

```rust
// Before formatting
fn   add(a:i32,b:i32)->i32{a+b}

// After formatting
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

The formatted version is easier to read, easier to diff, and follows the same style as every other Rust project.

## Running rustfmt

```bash
# Check if code is formatted (CI mode)
cargo fmt --check

# Format all code
cargo fmt

# Format specific crate
cargo fmt -p astera-parser

# Check what would change (dry run)
cargo fmt -- --check --diff
```

## rustfmt Configuration

Astera uses the default rustfmt settings, defined in `rustfmt.toml`:

```toml
# Default settings (no file needed — these are the defaults)
edition = "2021"
max_width = 100
tab_spaces = 4
use_small_heuristics = "Default"
```

You can customize these if needed, but the Rust community generally uses defaults for consistency.

## Why Formatting Matters

1. **Consistency** — everyone's code looks the same, regardless of who wrote it
2. **Readability** — easier to read when style is uniform
3. **Diff readability** — formatting changes don't clutter git diffs
4. **Review focus** — reviewers focus on logic, not style debates
5. **Onboarding** — new contributors don't have to learn your style guide

## The Problem Without Formatting

Without a formatter, you get "formatting wars":

```
Developer A: Uses 2-space indent
Developer B: Uses 4-space indent
Developer C: Uses tabs
Developer A: Puts opening brace on same line
Developer B: Puts opening brace on new line
```

Git diffs become impossible to read because every commit mixes logic changes with style changes. The formatter eliminates this entire category of noise.

## Astera's Policy

Astera enforces:
- **Zero clippy warnings** (`cargo clippy --workspace -- -D warnings`)
- **All code formatted** (`cargo fmt --check`)
- **154+ tests passing** (`cargo test`)

This is enforced in CI — if either fails, the build fails. No exceptions.

## Key Terms

| Term | Meaning |
|------|---------|
| **Clippy** | Rust linter that finds code improvements |
| **rustfmt** | Rust code formatter |
| **Linting** | Analyzing code for potential issues |
| **Formatting** | Making code style consistent |
| **Warning** | Code that could be better (but works) |
| **Error** | Code that won't compile |
| **CI** | Continuous Integration — automated testing on every commit |
| **Pre-commit hook** | Script that runs before every git commit |
| **Idiomatic** | Following the standard style of the language |
| **Pedantic** | Extra-strict linting rules (opt-in) |
