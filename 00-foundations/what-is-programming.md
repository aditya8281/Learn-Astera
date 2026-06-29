# What Is Programming?

## The Absolute Basics

Programming is giving instructions to a computer. A computer is a machine that only understands one language: **machine code** — strings of 0s and 1s like `01001000 01100101 01101100 01101100 01101111`.

Nobody writes in 0s and 1s. So we use **programming languages** — human-readable text that other programs translate into machine code.

### The Core Loop: Input → Process → Output

Every program, from a tiny script to Astera itself, follows the same fundamental pattern:

1. **Input** — receive data (user typing, files on disk, network requests, sensor readings)
2. **Process** — transform that data according to rules (calculations, comparisons, lookups)
3. **Output** — produce a result (text on screen, file written, response sent back)

```mermaid
flowchart LR
    I[📥 Input\nData from outside] --> P[⚙️ Process\nTransform data] --> O[📤 Output\nResult produced]

    style I fill:#e8f5e9,stroke:#4caf50,color:#000
    style P fill:#fff3e0,stroke:#ff9800,color:#000
    style O fill:#e3f2fd,stroke:#2196f3,color:#000
```

This isn't just a computer concept — it's how everything works. A toaster takes in bread (input), heats it (process), and produces toast (output). A car's GPS takes your destination (input), calculates the route (process), and shows you directions (output). Every program you'll ever encounter does some version of this.

### What Happens When You Write Code

When you write a line of code like `let x = 5 + 3;`, several things happen in sequence:

```mermaid
flowchart TD
    A["🧑 You write: let x = 5 + 3;"] --> B["📝 Compiler\nReads your human-readable text"]
    B --> C["🔄 Translator\nConverts to machine instructions"]
    C --> D["💾 CPU Executes\nAdds 5 + 3 → result: 8"]
    D --> E["🧠 Memory\nStores 8 at variable x"]

    style A fill:#e8f5e9,stroke:#4caf50,color:#000
    style B fill:#f3e5f5,stroke:#9c27b0,color:#000
    style C fill:#fff3e0,stroke:#ff9800,color:#000
    style D fill:#ffebee,stroke:#f44336,color:#000
    style E fill:#e3f2fd,stroke:#2196f3,color:#000
```

The **translator** is called a **compiler** (translates everything at once) or an **interpreter** (translates line by line). Astera uses a compiler.

### The Recipe Analogy

Programming is a lot like writing a recipe:

| Recipe Concept | Programming Equivalent | Example |
|---|---|---|
| **Recipe** | Program | `main.rs` — the full set of instructions |
| **Ingredients list** | Variables | `let eggs = 4;` — data the program uses |
| **Step-by-step instructions** | Statements / control flow | `if oven_ready { bake(); }` |
| **Reusable technique** | Function | `fn whisk(eggs, speed)` — a named procedure you can call |
| **Cook** | Computer | Follows instructions exactly, never improvises |
| **Measuring cups, oven, bowls** | Functions from libraries | Pre-built tools you use but didn't make yourself |

The critical difference: a human cook uses judgment ("add a pinch of salt"). A computer follows instructions literally. If you tell it to divide by zero, it doesn't gracefully handle it — it crashes. That's why programming requires precision: every edge case, every possibility, must be explicitly handled.

### What Is a Program?

A program is a file containing instructions. For example, `main.rs` might contain:

```rust
fn main() {
    println!("Hello, Astera!");
}
```

Breaking this down:
- `fn main()` — "Define a function called main. This is where the program starts."
- `println!("Hello, Astera!")` — "Print the text Hello, Astera! to the screen."

That's it. The computer reads this, translates it, and follows it step by step.

### Variables and Types

```rust
let name = "Astera";     // A text value (string)
let count = 42;           // A whole number (integer)
let rate = 3.14;          // A decimal number (float)
let is_ready = true;      // A true/false value (boolean)
```

A **variable** is a named container that holds data. A **type** describes what kind of data it holds. The computer needs to know the type because storing text requires different memory than storing numbers.

Think of variables like labeled boxes:
- A box labeled `name` holds text — you put `"Astera"` inside
- A box labeled `count` holds whole numbers — you put `42` inside
- You can't put text in a number box, and you can't put a number in a text box (the compiler enforces this)

### Functions

```rust
fn add(a: i32, b: i32) -> i32 {
    return a + b;
}
```

- `fn` — keyword meaning "function" (a reusable block of code)
- `add` — the function's name
- `a: i32` — parameter named `a` of type `i32` (32-bit integer)
- `-> i32` — the function returns an `i32`
- `return a + b` — the actual instruction

Functions are like recipes within recipes — a named procedure you can call over and over with different inputs:

```rust
let sum1 = add(5, 3);    // Returns 8
let sum2 = add(10, 20);  // Returns 30
let sum3 = add(0, 0);    // Returns 0
```

The same function, different inputs, different outputs. This is the power of abstraction — write once, use many times.

### Control Flow

```rust
if count > 10 {
    println!("Large");
} else {
    println!("Small");
}

for i in 0..5 {
    println!("Number: {}", i);
}
```

- `if/else` — choose different paths based on conditions (branching)
- `for` — repeat something multiple times (looping)

This is how programs make decisions and repeat work. Without control flow, programs would be just a straight list of instructions. With it, programs can adapt to different situations.

### Putting It All Together

Here's a small but complete program that ties everything together:

```rust
fn classify_size(n: i32) -> &'static str {
    if n > 100 { "huge" }
    else if n > 10 { "large" }
    else { "small" }
}

fn main() {
    let values = vec![3, 15, 200];

    for v in values {
        let label = classify_size(v);
        println!("{} is {}", v, label);
    }
    // Prints:
    // 3 is small
    // 15 is large
    // 200 is huge
}
```

This program:
1. **Input**: creates a list of values (`vec![3, 15, 200]`)
2. **Process**: for each value, calls a function that decides its size category
3. **Output**: prints a formatted result to the screen

### Why Does Any of This Matter for Astera?

Astera is a program that reads other programs. To understand what Astera does, you must first understand that **code is just text** — structured text with rules (a **syntax**), but ultimately text files on a disk. Astera reads these text files, understands their structure, and builds a graph of relationships.

Everything Astera does follows the same pattern:
- **Input**: source code files on disk
- **Process**: parse, analyze, build a graph
- **Output**: queryable index, web UI, exports

## Key Terms

| Term | Meaning |
|------|---------|
| **Source code** | The text files programmers write |
| **Compiler** | Translates source code into machine code all at once |
| **Interpreter** | Translates source code line by line as it runs |
| **Binary** | The compiled machine code that computers run |
| **Function** | A named block of reusable code |
| **Variable** | A named container for data |
| **Type** | Describes what kind of data something is |
| **Syntax** | The rules for how code must be written |
| **Control flow** | How a program decides which path to take (if/else, loops) |
| **Abstraction** | Hiding complexity behind a simple interface (like a function name) |
