# What Is Rust?

## The Problem Rust Solves

Before Rust, programmers had a dilemma:

| Language | Speed | Safety | Trade-off |
|----------|-------|--------|-----------|
| **C/C++** | Blazing fast | Memory bugs (crashes, security holes) | Fast but dangerous |
| **Python/Java** | Slow | Memory-safe (garbage collector) | Safe but slow |

Rust chose a third path: **fast AND safe, with no garbage collector**.

## How Rust Achieves Safety Without a Garbage Collector

### The Ownership System

Every piece of data in Rust has exactly **one owner**. When the owner goes out of scope, the data is automatically freed.

```rust
{
    let s = String::from("hello");  // s owns the string
    println!("{}", s);               // s is used here
}   // ← s goes out of scope, string is freed automatically
```

No `malloc`, no `free`, no garbage collector. The compiler tracks ownership at compile time and inserts the cleanup code for you.

### The Library Book Analogy

Ownership works like a library book checkout system:

| Library Concept | Rust Equivalent |
|---|---|
| **Book on the shelf** | Data in memory, not yet owned by anyone |
| **Checking out a book** | `let s2 = s1;` — ownership transfers to `s2` |
| **Reading the book without checking it out** | `&s` — a shared reference (borrow) |
| **Taking the book home to write notes in it** | `&mut s` — a mutable reference (exclusive borrow) |
| **Returning the book** | Variable goes out of scope, memory is freed |
| **Only one person can check out a book** | Only one owner at a time |
| **Multiple people can read in the library** | Multiple shared references (`&`) are fine |
| **Only one person can write notes** | Only one mutable reference (`&mut`) at a time |

The key rule: **you can't check out a book someone else already has checked out**. If `s1` gives its data to `s2`, then `s1` can no longer use it. This prevents a class of bugs called "use-after-free" — where you try to use data that's already been cleaned up.

```rust
let s1 = String::from("hello");
let s2 = s1;          // Ownership moves from s1 to s2

// println!("{}", s1);  // ❌ COMPILE ERROR: s1 no longer owns the data
println!("{}", s2);     // ✅ s2 is the owner now
```

### Ownership Transfer in Action

```mermaid
flowchart TD
    A["let s1 = String::from('hello');"] --> B["s1 owns 'hello'\n📌 s1 → data"]
    B -->|"let s2 = s1;\n(moves ownership)"| C["s2 owns 'hello'\n📌 s2 → data\n❌ s1 invalid"]
    C -->|"s2 goes out of scope\n(freed automatically)"| D["Memory released\n🧹 Cleaned up"]

    style A fill:#e8f5e9,stroke:#4caf50,color:#000
    style B fill:#c8e6c9,stroke:#388e3c,color:#000
    style C fill:#ffcdd2,stroke:#e53935,color:#000
    style D fill:#e0e0e0,stroke:#616161,color:#000
```

### Borrowing

You can let other functions USE your data without giving them ownership:

```rust
fn print_length(s: &String) {       // Borrows s (reads it, doesn't take ownership)
    println!("Length: {}", s.len());
}

let name = String::from("Astera");
print_length(&name);                 // Pass a reference (borrow)
// name is still usable here — we only borrowed it
```

### Shared vs. Mutable Borrowing

Rust enforces two borrowing rules, visualized here:

```mermaid
flowchart TD
    subgraph "✅ ALLOWED: Multiple Shared References"
        direction LR
        DATA1["📦 Data"] --> REF1["&data\nReference A"]
        DATA1 --> REF2["&data\nReference B"]
        DATA1 --> REF3["&data\nReference C"]
        NOTE1["Multiple readers\nNo one can modify"]
    end

    subgraph "✅ ALLOWED: One Mutable Reference"
        direction LR
        DATA2["📦 Data"] --> MUT["&mut data\nSole mutable ref"]
        NOTE2["One writer\nExclusive access"]
    end

    subgraph "❌ FORBIDDEN: Mixed References"
        direction LR
        DATA3["📦 Data"] --> REF4["&data\nShared ref"]
        DATA3 --> MUT2["&mut data\nMutable ref"]
        NOTE3["Reader + Writer\nConflict! Compile error"]
    end

    style DATA1 fill:#e3f2fd,stroke:#2196f3,color:#000
    style DATA2 fill:#e3f2fd,stroke:#2196f3,color:#000
    style DATA3 fill:#ffcdd2,stroke:#e53935,color:#000
    style NOTE1 fill:#e8f5e9,stroke:#4caf50,color:#000
    style NOTE2 fill:#e8f5e9,stroke:#4caf50,color:#000
    style NOTE3 fill:#ffebee,stroke:#e53935,color:#000
```

```rust
// ✅ Multiple readers — fine!
let mut data = vec![1, 2, 3];
let r1 = &data;
let r2 = &data;
println!("{:?} {:?}", r1, r2);  // Both read, no conflict

// ✅ One writer — fine!
let r3 = &mut data;
r3.push(4);  // Exclusive access, safe to modify

// ❌ Reader + Writer at the same time — compiler error!
let r4 = &data;
let r5 = &mut data;
// println!("{}", r4);  // ❌ Can't read while someone is writing
// r5.push(5);
```

This rule prevents **data races** — the most common class of concurrency bugs in C/C++. The Rust compiler catches them at compile time, not at runtime when they're hard to debug.

### Why This Matters for Astera

Asta parses millions of lines of code. Using C would risk memory bugs. Using Python would be too slow. Rust gives both speed and safety.

**Real example from Astera's parser:**

```rust
// astera-parser/src/lib.rs
pub fn parse(source: &[u8], language: &str) -> Result<ParsedFile, anyhow::Error> {
    // 'source' is borrowed — we read it but don't take ownership
    // The caller still owns the data and can reuse it
}
```

## Rust's Key Features

### 1. Type System with Inference

```rust
let x = 5;           // Compiler infers: x is i32
let y: f64 = 3.14;   // You can specify the type explicitly
```

The compiler figures out types most of the time, but you can be explicit when needed. This is like a detective figuring out "this person is a teacher" from context, without being told directly.

### 2. Pattern Matching

```rust
match node.kind {
    NodeKind::Function => println!("It's a function"),
    NodeKind::Class => println!("It's a class"),
    _ => println!("Something else"),
}
```

Asta uses this extensively for handling different node and edge kinds. Pattern matching is like a switch statement on steroids — Rust **requires** you to handle every possible case, so you can't accidentally miss one.

### 3. Error Handling with Result

```rust
fn parse_file(path: &str) -> Result<AST, ParseError> {
    // If parsing succeeds → Ok(ast)
    // If parsing fails → Err(error)
}

// Calling code MUST handle both cases:
match parse_file("main.rs") {
    Ok(ast) => println!("Parsed successfully"),
    Err(e) => println!("Parse failed: {}", e),
}
```

No exceptions, no null pointers. Errors are values you must explicitly handle. This is like a mail delivery system where every package either arrives (`Ok`) or comes back with a return label (`Err`) — there's no "package vanished into thin air" scenario.

### 4. Traits (Like Interfaces in Other Languages)

```rust
trait Drawable {
    fn draw(&self);
}

struct Circle { radius: f64 }
struct Square { side: f64 }

impl Drawable for Circle {
    fn draw(&self) { /* draw circle */ }
}

impl Drawable for Square {
    fn draw(&self) { /* draw square */ }
}
```

Asta's Plugin system uses traits — any type that implements the `Plugin` trait can be loaded as a plugin. Think of traits like contracts: "If you want to be a Plugin, you must implement these methods."

### 5. Zero-Cost Abstractions

```rust
// This high-level code...
let total: i32 = numbers.iter().filter(|&&x| x > 0).sum();

// ...compiles to the same machine code as a hand-written loop
```

You write clean, readable code. The compiler optimizes it to be as fast as hand-written low-level code. It's like writing in English but having a translator who produces assembly-level efficient machine code.

## Common Rust Patterns in Astera

### Iterating with Ownership Awareness

```rust
let names = vec!["Alice", "Bob", "Charlie"];

// borrows each element — names is still usable after
for name in &names {
    println!("Hello, {}!", name);
}
// names is still available here ✅

// moves each element — names is consumed
for name in names {
    println!("Hello, {}!", name);
}
// names is no longer usable ❌
```

### Option: Rust's "Maybe" Type

Instead of `null`, Rust uses `Option<T>` — a value that might or might not exist:

```rust
fn find_function(nodes: &[Node], name: &str) -> Option<&Node> {
    nodes.iter().find(|n| n.name == name)
    // Returns Some(node) if found, None if not
}

match find_function(&nodes, "main") {
    Some(func) => println!("Found: {}", func.name),
    None => println!("Function not found"),
}
```

This eliminates the "null pointer exception" — you **must** handle the case where the value doesn't exist.

### `?` Operator: Clean Error Propagation

```rust
fn process_file(path: &str) -> Result<String, Error> {
    let content = std::fs::read_to_string(path)?;  // ? = "return Err if this fails"
    let parsed = parse(&content)?;                  // ? = "return Err if this fails"
    Ok(format!("Processed {} lines", parsed.lines.len()))
}
```

The `?` operator says: "If this operation failed, stop and return the error. Otherwise, unwrap the success value." It keeps error handling concise without hiding errors.

## Rust vs. Other Languages in Astera

| Why not C? | Memory safety — no buffer overflows, no use-after-free |
|---|---|
| **Why not C++?** | Simpler mental model, no undefined behavior, better error handling |
| **Why not Python?** | 10-100x faster for parsing and graph operations |
| **Why not Go?** | Tree-sitter has native Rust bindings (best integration), no GC pauses |
| **Why not Java?** | No JVM overhead, smaller binary, better tree-sitter integration |

## Key Terms

| Term | Meaning |
|------|---------|
| **Ownership** | Every value has exactly one owner; freed when owner goes out of scope |
| **Borrowing** | Using a value without taking ownership (via references `&`) |
| **Shared reference (`&T`)** | Read-only access; multiple can exist simultaneously |
| **Mutable reference (`&mut T`)** | Exclusive write access; only one at a time |
| **Lifetime** | How long a reference is valid (the compiler tracks this) |
| **Trait** | A set of methods a type must implement (like an interface) |
| **Enum** | A type that can be one of several variants |
| **Pattern matching** | Matching a value against patterns and running different code |
| **Result** | A type that's either `Ok(success)` or `Err(failure)` |
| **Option** | A type that's either `Some(value)` or `None` — replaces null |
| **Zero-cost abstraction** | High-level code that compiles to the same speed as low-level code |
| **Cargo** | Rust's build tool and package manager |
| **Crate** | A Rust package |
| **Data race** | When two threads access the same memory and at least one writes, causing undefined behavior |
| **Use-after-free** | Bug where code accesses memory that's already been freed |
