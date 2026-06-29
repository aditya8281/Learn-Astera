# Unit Tests Explained

## What Is a Unit Test?

A **unit test** checks that a small piece of code (a function, a method, a module) does what it's supposed to do.

Think of it like a fact-checker: you write a claim ("this function adds two numbers correctly"), and the test verifies it.

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_addition() {
        assert_eq!(add(2, 3), 5);  // Claim: add(2,3) = 5
    }                              // Test verifies: ✓ pass or ✗ fail
}
```

## Why Unit Tests?

| Without Tests | With Tests |
|---------------|-----------|
| Change code, hope nothing breaks | Change code, run tests, know nothing broke |
| Bug found by user in production | Bug found by test in development |
| Fear of refactoring | Confidence to refactor |
| "It works on my machine" | "It works everywhere" |
| Debug for hours finding where the bug is | Test tells you exactly what broke and where |

## The Test Lifecycle

Here's the workflow for writing and maintaining tests:

```mermaid
flowchart TD
    A["Write code"] --> B["Write test<br/>(assert expected behavior)"]
    B --> C["Run test<br/>(cargo test)"]
    C --> D{"Pass or fail?"}
    D -->|"✅ Pass"| E["Commit<br/>with confidence"]
    D -->|"❌ Fail"| F["Read failure message"]
    F --> G["Fix the code"]
    G --> C
    E --> H["Later: refactor code"]
    H --> C
    I["New feature"] --> A

    style A fill:#FF6B00,color:#000
    style E fill:#00E5CC,color:#000
    style F fill:#FF4444,color:#FFF
```

The cycle is: write → test → pass/fail → fix → commit. Every time you change code, you run the tests again. If a test breaks, you know exactly what changed.

## Astera's Test Structure

Every Rust file has a `#[cfg(test)]` module at the bottom:

```rust
// crates/astera-parser/src/lib.rs

pub fn parse(source: &[u8], language: &str) -> Result<ParsedFile> {
    // ... actual code ...
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_rust_function() {
        let source = b"fn main() { }";
        let result = parse(source, "rust").unwrap();
        assert_eq!(result.nodes.len(), 1);
        assert_eq!(result.nodes[0].name, "main");
    }

    #[test]
    fn test_parse_empty_file() {
        let source = b"";
        let result = parse(source, "rust").unwrap();
        assert_eq!(result.nodes.len(), 0);
    }
}
```

## Key Concepts

### #[cfg(test)]

This attribute means "only compile this code when running tests." The test code isn't included in the final binary — it's only for development. This means:
- Your release binary stays small
- Test dependencies don't bloat production builds
- You can test without affecting performance

### #[test]

Marks a function as a test. When you run `cargo test`, Rust finds all functions with `#[test]` and runs them.

### assert_eq!

Checks that two values are equal. If not, the test fails:

```rust
assert_eq!(actual, expected);
// If actual ≠ expected → test FAILS with message:
// "assertion failed: left == right"
// left: 4
// right: 5
```

### Other Assertions

```rust
assert!(condition);           // Assert condition is true
assert_ne!(a, b);            // Assert a ≠ b
assert!(result.is_ok());     // Assert result is Ok
assert!(error.is_err());     // Assert result is Err
```

## Running Tests

```bash
# Run all tests
cargo test

# Run tests in a specific crate
cargo test -p astera-parser

# Run a specific test
cargo test -p astera-parser -- test_parse_rust_function

# Run tests matching a pattern
cargo test -- test_parse

# Show test output (println! statements)
cargo test -- --nocapture

# Run tests in parallel (default)
cargo test -- --test-threads=4

# List all tests without running them
cargo test -- --list
```

## Test Output

```
running 3 tests
test tests::test_parse_rust_function ... ok
test tests::test_parse_empty_file ... ok
test tests::test_parse_broken_code ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

- `ok` = test passed ✓
- `FAILED` = test failed ✗
- `ignored` = test skipped (marked with `#[ignore]`)

## Astera's Test Coverage

Astera has **154+ tests** across all crates:

```mermaid
graph LR
    subgraph "Layer 0: Foundation"
        Core["astera-core<br/>config, types"]
    end
    subgraph "Layer 1: Infrastructure"
        Discovery["astera-discovery<br/>file walk, gitignore"]
        Storage["astera-storage<br/>SQLite, FTS5"]
    end
    subgraph "Layer 2: Analysis"
        Parser["astera-parser<br/>8 languages"]
        Resolver["astera-resolver<br/>reference resolution"]
        Metrics["astera-metrics<br/>complexity, coupling"]
        Impact["astera-impact<br/>BFS analysis"]
    end
    subgraph "Layer 3: Delivery"
        API["astera-api<br/>HTTP + WebSocket"]
        Export["astera-export<br/>JSON, CSV, DOT"]
        Watcher["astera-watcher<br/>file watching"]
    end

    Core --> Discovery
    Core --> Storage
    Discovery --> Parser
    Storage --> Resolver
    Parser --> Metrics
    Resolver --> Impact
    Metrics --> API
    Impact --> API
    Storage --> API
    Parser --> Export
    Storage --> Watcher

    style Parser fill:#FF6B00,color:#000
    style Storage fill:#FF6B00,color:#000
    style Resolver fill:#FF6B00,color:#000
```

| Crate | What's Tested | Test Count |
|-------|--------------|------------|
| astera-parser | Parsing 8 languages, extracting symbols, handling errors | 40+ |
| astera-storage | Database operations, queries, FTS5 search, broken_refs table | 30+ |
| astera-resolver | Reference resolution, broken reference detection | 25+ |
| astera-metrics | Complexity, coupling, importance scoring | 20+ |
| astera-impact | BFS impact analysis, critical path, cycle detection | 15+ |
| astera-discovery | File finding, language classification, gitignore | 10+ |
| astera-watcher | File watching, debouncing, deletion detection | 8+ |

## Test Patterns

### Happy Path Test

Tests that everything works correctly:

```rust
#[test]
fn test_insert_and_query_node() {
    let db = Database::in_memory().unwrap();
    let node = Node { name: "main".into(), .. };
    db.insert_node(&node).unwrap();

    let results = db.query_nodes_by_kind(NodeKind::Function).unwrap();
    assert_eq!(results.len(), 1);
    assert_eq!(results[0].name, "main");
}
```

### Edge Case Tests

Tests that handle unusual inputs:

```rust
#[test]
fn test_empty_file() {
    let result = parse(b"", "rust").unwrap();
    assert_eq!(result.nodes.len(), 0);
}

#[test]
fn test_broken_syntax() {
    let source = b"fn broken() {";
    let result = parse(source, "rust").unwrap();
    // Should still extract what it can
    assert!(!result.nodes.is_empty());
}
```

### Error Tests

Tests that errors are handled properly:

```rust
#[test]
fn test_invalid_language() {
    let result = parse(b"code", "invalidlang");
    assert!(result.is_err());
}
```

### Integration Tests

Integration tests verify that multiple components work together:

```rust
// tests/integration_test.rs
use astera_parser::parse;
use astera_storage::Database;
use astera_resolver::resolve_references;

#[test]
fn test_full_pipeline() {
    // 1. Parse
    let source = b"fn main() { helper(); } fn helper() {}";
    let parsed = parse(source, "rust").unwrap();

    // 2. Store
    let db = Database::in_memory().unwrap();
    for node in &parsed.nodes {
        db.insert_node(node).unwrap();
    }

    // 3. Resolve
    let resolved = resolve_references(&db).unwrap();

    // 4. Verify
    assert_eq!(resolved.broken_refs.len(), 0); // No broken references
}
```

### Test Fixtures

For complex test data, use helper functions:

```rust
// Helper to create test database with sample data
fn setup_test_db() -> Database {
    let db = Database::in_memory().unwrap();

    // Insert sample nodes
    let main = Node {
        id: 1,
        name: "main".into(),
        kind: NodeKind::Function,
        ..Default::default()
    };
    let helper = Node {
        id: 2,
        name: "helper".into(),
        kind: NodeKind::Function,
        ..Default::default()
    };

    db.insert_node(&main).unwrap();
    db.insert_node(&helper).unwrap();

    // Insert edge: main calls helper
    let edge = Edge {
        source_id: 1,
        target_id: 2,
        kind: EdgeKind::Calls,
    };
    db.insert_edge(&edge).unwrap();

    db
}

#[test]
fn test_with_fixture() {
    let db = setup_test_db();
    let callees = db.get_callees(1).unwrap();
    assert_eq!(callees.len(), 1);
    assert_eq!(callees[0].name, "helper");
}
```

### Ignoring Slow Tests

```rust
#[test]
#[ignore] // Skipped by default (too slow for CI)
fn test_large_codebase_parsing() {
    let huge_source = include_bytes!("fixtures/huge_file.rs");
    let result = parse(huge_source, "rust").unwrap();
    assert!(!result.nodes.is_empty());
}

// Run ignored tests with:
// cargo test -- --ignored
```

## Key Terms

| Term | Meaning |
|------|---------|
| **Unit test** | Tests a single function/module in isolation |
| **Integration test** | Tests multiple components working together |
| **Assertion** | A claim about what the code should do |
| **Test coverage** | Percentage of code covered by tests |
| **Test fixture** | Reusable test data and setup code |
| **#[cfg(test)]** | Only compile when running tests |
| **#[test]** | Marks a function as a test |
| **assert_eq!** | Check two values are equal |
| **#[ignore]** | Skip this test by default |
| **Pass** | Test verified the claim is correct |
| **Fail** | Test found the claim is wrong |
| **Test pattern** | Matching test names (e.g., `-- test_parse`) |
