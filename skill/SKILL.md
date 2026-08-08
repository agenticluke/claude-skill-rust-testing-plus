---
name: rust-testing
description: Rust testing patterns for unit, integration, async, property-based, and mock-driven tests, plus coverage and TDD workflows.
origin: ECC
---

# Rust Testing Patterns

Based on the original ECC skill. Credit: **ECC**.

Write focused, reliable Rust tests using test-first development. Prefer observable behavior over implementation details, keep tests deterministic, and isolate external effects.

## When to Use

- Adding or changing functions, methods, traits, or modules
- Increasing confidence in existing behavior before refactoring
- Testing async code, error paths, retries, or timeouts
- Validating invariants across many generated inputs
- Isolating infrastructure dependencies with trait-based mocks
- Measuring coverage after meaningful tests exist

## Core Workflow

1. Define one observable behavior and its expected outcome.
2. Write the smallest test that demonstrates the behavior is missing or broken.
3. Run the narrowest relevant command and confirm the expected failure.
4. Implement the minimum production code needed to pass.
5. Refactor production and test code while tests remain green.
6. Add boundary cases, error cases, and regression cases.
7. Run the full test suite before finishing.
8. Inspect coverage to find untested risk, not as a substitute for good assertions.

Do not write tests that depend on execution order, wall-clock timing, network access, shared mutable state, or files outside a temporary test directory.

## Concrete Example

A small TDD cycle for validating an email address:

```rust
pub fn validate_email(email: &str) -> Result<(), &'static str> {
    if email.contains('@') {
        Ok(())
    } else {
        Err("email must contain @")
    }
}

#[cfg(test)]
mod tests {
    use super::validate_email;

    #[test]
    fn accepts_email_with_at_sign() {
        assert_eq!(validate_email("alice@example.com"), Ok(()));
    }

    #[test]
    fn rejects_email_without_at_sign() {
        assert_eq!(
            validate_email("alice.example.com"),
            Err("email must contain @")
        );
    }
}
```

Run the focused test while iterating:

```bash
cargo test validate_email
```

Then run the full suite:

```bash
cargo test
```

## Unit Tests

Place unit tests in the same module as the code under test. This permits testing private implementation details when necessary, but prefer testing the public behavior of the module.

```rust
// src/user.rs
pub struct User {
    pub name: String,
    pub email: String,
}

impl User {
    pub fn new(name: impl Into<String>, email: impl Into<String>) -> Result<Self, String> {
        let email = email.into();

        if !email.contains('@') {
            return Err(format!("invalid email: {email}"));
        }

        Ok(Self {
            name: name.into(),
            email,
        })
    }

    pub fn display_name(&self) -> &str {
        &self.name
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn creates_user_with_valid_email() {
        let user = User::new("Alice", "alice@example.com").unwrap();

        assert_eq!(user.display_name(), "Alice");
        assert_eq!(user.email, "alice@example.com");
    }

    #[test]
    fn rejects_invalid_email() {
        let error = User::new("Bob", "not-an-email").unwrap_err();

        assert!(error.contains("invalid email"));
    }
}
```

Use descriptive test names that state the behavior and condition, such as `rejects_empty_name` or `returns_cached_value_when_present`.

## Assertions

```rust
assert_eq!(2 + 2, 4);
assert_ne!(2 + 2, 5);
assert!(vec![1, 2, 3].contains(&2));
assert_eq!(value, 42, "expected 42 but got {value}");
assert!((0.1_f64 + 0.2 - 0.3).abs() < 1e-12);
```

For floating-point values, use an explicit tolerance appropriate to the domain. `f64::EPSILON` is usually too strict for calculations involving multiple operations.

## Errors and Panics

Test error variants or error content that callers can rely on. Avoid asserting the entire formatted error string unless that string is part of the public contract.

```rust
#[test]
fn parse_returns_parse_error_for_invalid_input() {
    let error = parse_config("}{invalid").unwrap_err();

    assert!(matches!(error, ConfigError::ParseError(_)));
}

#[test]
fn parse_succeeds_for_valid_input() -> Result<(), Box<dyn std::error::Error>> {
    let config = parse_config(r#"{"port": 8080}"#)?;

    assert_eq!(config.port, 8080);
    Ok(())
}
```

Use `#[should_panic]` only when panicking is intentional API behavior. Prefer testing a `Result` for recoverable invalid input.

```rust
#[test]
#[should_panic(expected = "capacity must be positive")]
fn panics_for_zero_capacity() {
    let _ = Buffer::new(0);
}
```

## Integration Tests

Put black-box tests in `tests/`. Each top-level Rust file is compiled as a separate test crate and can only access the library's public API.

```text
my_crate/
├── src/
│   └── lib.rs
└── tests/
    ├── api_test.rs
    └── common/
        └── mod.rs
```

```rust
// tests/api_test.rs
use my_crate::{App, Config};

#[test]
fn completes_health_check_request() {
    let app = App::new(Config::test_default());

    let response = app.handle_request("/health");

    assert_eq!(response.status, 200);
    assert_eq!(response.body, "OK");
}
```

If the crate is binary-only, extract reusable logic into `src/lib.rs` so integration tests can import it.

## Async Tests

Use the test macro for the runtime your project already uses. Configure timeouts around operations that could otherwise hang.

```rust
#[tokio::test]
async fn fetches_data_successfully() {
    let client = TestClient::new().await;

    let result = client.get("/data").await.unwrap();

    assert_eq!(result.items.len(), 3);
}

#[tokio::test]
async fn times_out_slow_operation() {
    use std::time::Duration;

    let result = tokio::time::timeout(
        Duration::from_millis(100),
        slow_operation(),
    )
    .await;

    assert!(result.is_err(), "slow operation should time out");
}
```

Avoid real sleeps in tests when possible. Prefer injected clocks, paused Tokio time, deterministic channels, or controllable fakes.

## Parameterized Tests with `rstest`

Use parameterized tests for the same behavior across a concise set of meaningful cases.

```rust
use rstest::{fixture, rstest};

#[rstest]
#[case("hello", 5)]
#[case("", 0)]
#[case("rust", 4)]
fn string_length_matches_byte_length(#[case] input: &str, #[case] expected: usize) {
    assert_eq!(input.len(), expected);
}

#[fixture]
fn test_db() -> TestDb {
    TestDb::new_in_memory()
}

#[rstest]
fn inserts_and_reads_value(test_db: TestDb) {
    test_db.insert("key", "value");

    assert_eq!(test_db.get("key"), Some("value".into()));
}
```

Remember that `str::len()` returns bytes, not user-perceived character count. Use `.chars().count()` when that is the intended behavior.

## Property-Based Testing with `proptest`

Use property-based tests for invariants, parsers, encoders, and input-heavy logic. Constrain generators to valid domains when testing valid-input behavior, and add separate tests for invalid input.

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn encode_decode_roundtrip(input in ".*") {
        let encoded = encode(&input);
        let decoded = decode(&encoded).unwrap();

        prop_assert_eq!(input, decoded);
    }

    #[test]
    fn sorting_preserves_length(
        mut values in prop::collection::vec(any::<i32>(), 0..100)
    ) {
        let original_length = values.len();

        values.sort();

        prop_assert_eq!(values.len(), original_length);
    }

    #[test]
    fn sorting_produces_non_decreasing_values(
        mut values in prop::collection::vec(any::<i32>(), 0..100)
    ) {
        values.sort();

        for pair in values.windows(2) {
            prop_assert!(pair[0] <= pair[1]);
        }
    }
}
```

When a generated failure occurs, keep the minimized regression case. Do not weaken a property merely to make random failures disappear.

## Mocking with `mockall`

Mock behavior at boundaries such as databases, HTTP clients, clocks, queues, and external services. Prefer small traits owned by your crate so they represent the dependency your code actually needs.

```rust
use mockall::{automock, predicate::eq};

#[automock]
trait UserRepository {
    fn find_by_id(&self, id: u64) -> Option<User>;
    fn save(&self, user: &User) -> Result<(), StorageError>;
}

#[test]
fn returns_user_when_repository_finds_one() {
    let mut repository = MockUserRepository::new();
    repository
        .expect_find_by_id()
        .with(eq(42))
        .times(1)
        .returning(|_| Some(User {
            id: 42,
            name: "Alice".into(),
        }));

    let service = UserService::new(Box::new(repository));

    assert_eq!(service.get_user(42).unwrap().name, "Alice");
}

#[test]
fn returns_none_when_repository_has_no_user() {
    let mut repository = MockUserRepository::new();
    repository
        .expect_find_by_id()
        .with(eq(99))
        .times(1)
        .returning(|_| None);

    let service = UserService::new(Box::new(repository));

    assert!(service.get_user(99).is_none());
}
```

Do not mock simple value objects or pure functions. Prefer a real in-memory implementation when it is simpler and better reflects production behavior.

## Test Helpers and Isolation

Keep helpers local to the test module unless multiple test crates genuinely need them.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    fn make_user(name: &str) -> User {
        User::new(name, format!("{name}@test.example")).unwrap()
    }

    #[test]
    fn displays_user_name() {
        let user = make_user("alice");

        assert_eq!(user.display_name(), "alice");
    }
}
```

Each test should create and clean up its own state. For file-system tests, use a temporary directory. For environment variables, restore the previous value and avoid parallel mutation. For databases, use isolated transactions, schemas, or test instances.

## Coverage and Test Commands

Run focused tests during development:

```bash
cargo test module_or_test_name
```

Run all tests:

```bash
cargo test
```

Run tests with output shown:

```bash
cargo test -- --nocapture
```

Measure coverage when `cargo-llvm-cov` is available:

```bash
cargo llvm-cov --all-features --workspace
```

Treat an 80% coverage target as a signal, not a guarantee. Prioritize important branches, failure modes, boundaries, and public behavior over raw percentage.