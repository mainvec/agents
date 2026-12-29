---
name: test-first
description: >-
  Use when adding a new Go feature, exported function, command, driver, code path,
  or bug fix in mainvec repositories: enforces test-first development by writing and
  running a failing test before implementing production code.
---

# Test-First Development

For **any new feature or behavior change**, write and run a failing test **before** writing the production code that implements it.

## Hard Rules

- **No production code without a failing test first.** The first edit for a new feature or bug fix must be a new `*_test.go` test (or a new case in an existing test) that fails for the expected reason.
- **Run the test and confirm it fails** before implementing production code.
- **Implement the minimum production code** needed to make the test pass.
- **Re-run the test and the package suite** (`go test ./<pkg>/`) to confirm no regressions.

## What Requires a Test First

- Any new exported function, method, type, or interface
- Any new CLI command or MVEP handler (`*_impl.go`)
- Any new driver, transport, storage store, or registry entry
- Any new code path, branch, or option flag
- Any bug fix (write a regression test reproducing the bug first)

Pure refactors with no behavior change are exempt, provided existing tests continue to pass.

## Test Placement & Style

- Place unit tests next to the implementation: `pkg/foo.go` → `pkg/foo_test.go`.
- Follow neighboring `*_test.go` conventions and test helpers.
- Prefer table-driven tests for multiple cases and use `t.Parallel()` when tests do not share mutable global state.
- If a change touches generated MVEP code, edit the spec and re-run code generation rather than hand-editing generated files.

## Workflow Per Change

1. Restate the expected observable behavior in one sentence.
2. Add the test (`TestXxx`) and run `go test -run TestXxx ./<pkg>/` to confirm it fails.
3. Implement the minimal production code to pass.
4. Re-run `go test -run TestXxx ./<pkg>/` and `go test -race -short ./<pkg>/`.
