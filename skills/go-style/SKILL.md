---
name: go-style
description: "Use when writing, refactoring, or reviewing Go code in mainvec repositories: enforces gofmt, go vet, idiomatic error wrapping, context propagation, concise readable functions, safe concurrency, and table-driven tests."
---

# Go Style Guidelines

Apply these conventions whenever writing or reviewing `.go` files:

- **Formatting & vet:** Run `gofmt -w` on all modified `.go` files and ensure `go vet ./...` passes before committing.
- **Small, cohesive functions:** Keep functions concise and readable on one screen; use early returns to flatten control flow and extract named helpers when branches grow.
- **Error handling:** Handle every error explicitly. Wrap errors with operational context using `fmt.Errorf("pkg: action: %w", err)`; never swallow errors silently.
- **Context first:** Accept `ctx context.Context` as the first parameter for I/O, DB, RPC, and cancellable work; never store `context.Context` in a struct.
- **Modern Go idioms:** Use `any` over `interface{}`, stdlib helpers (`slices`, `maps`, `errors.Is`/`errors.As`), and explicit constructors over `init()` side effects.
- **Safe concurrency:** Every goroutine must have an explicit shutdown/cancellation path and be verified under `go test -race -short ./...`.
- **Tests:** Write table-driven tests in `*_test.go`, call `t.Parallel()` where isolated, and follow `test-first` for new behavior and bug fixes.
- **Dependencies:** Prefer stdlib; obtain explicit user approval before adding any new module to `go.mod`.
