# claude-skill-rust-testing-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Works with Claude Code](https://img.shields.io/badge/works_with-Claude_Code-orange) ![Skill v1.0](https://img.shields.io/badge/skill-v1.0-blue) ![Rust](https://img.shields.io/badge/language-Rust-orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (238,779 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**A Claude Code skill for writing focused, deterministic, behavior-first Rust tests across unit, integration, async, property, and mock-driven workflows.**

## 🎯 Why

Rust tests should prove behavior, not mirror implementation details.

This skill helps Claude keep TDD cycles small and assertions meaningful.

It covers async operations, timeouts, retries, errors, integration boundaries, and trait-based mocks.

It also guards against flaky tests caused by timing, network access, shared state, execution order, or non-temporary files.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/rust-testing-plus && curl -fsSL https://raw.githubusercontent.com/<OWNER>/claude-skill-rust-testing-plus/main/SKILL.md -o ~/.claude/skills/rust-testing-plus/SKILL.md
```

Replace `<OWNER>` with the GitHub account or organization that hosts this repository.

## 🧪 Usage

Ask Claude Code to apply the skill while changing Rust behavior:

```text
Use the rust-testing-plus skill to add TDD coverage for validate_email.
Start with focused tests, include invalid input, and run only the relevant test first.
```

The skill guides Claude toward a small observable contract:

```rust
#[test]
fn rejects_email_without_at_sign() {
    assert_eq!(
        validate_email("alice.example.com"),
        Err("email must contain @")
    );
}
```

Run the focused test during the edit:

```bash
cargo test validate_email
```

Expected output:

```text
test tests::rejects_email_without_at_sign ... ok
```

Then validate the full crate:

```bash
cargo test
```

## 🔍 What it covers

- Unit tests close to the code under test
- Black-box integration tests in `tests/`
- Async tests using your existing runtime
- Timeouts around operations that could hang
- Error and panic contracts
- Property-based invariants
- Trait-based mocks for infrastructure boundaries
- Coverage as a signal for untested risk, not a replacement for assertions

## 🧱 Principles

1. Test observable behavior first.
2. Make every test deterministic and isolated.
3. Run the narrowest useful command while iterating.
4. Refactor only with green tests.
5. Use assertions that communicate the real contract.

For floating-point checks, use a domain-appropriate tolerance. Avoid `f64::EPSILON` for calculations involving multiple operations.

## ✨ What we changed vs upstream

- Reframed the introduction and workflow around observable, deterministic, behavior-focused tests.
- Expanded usage guidance to cover async behavior, retries/timeouts, refactoring confidence, and trait-based infrastructure mocks.
- Replaced the abstract `add` TDD example with an executable email-validation example and focused/full test commands.
- Added explicit guidance against order-, timing-, network-, shared-state-, and non-temporary-file-dependent tests.
- Improved assertion guidance, notably recommending domain-appropriate floating-point tolerances over `f64::EPSILON`.

## 📄 License

MIT. The upstream ECC license is preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).