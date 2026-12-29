---
description: "Go coding style and idioms for mainvec repositories: formatting, error handling, context propagation, function sizing, concurrency, and testing."
applyTo: "**/*.go"
---

# Go Style Guidelines

- **Formatting & vet:** Always format modified files with `gofmt -w` and verify `go vet ./...` passes before committing.
- **Small, cohesive functions:** Keep functions focused and easy to follow; use early returns to avoid deep nesting.
- **Error handling:** Handle every error explicitly. Wrap errors with context using `fmt.Errorf("pkg: action: %w", err)`; never silently discard errors except documented best-effort cleanup.
- **Context first:** Pass `ctx context.Context` as the first parameter for I/O, network, database, and cancellable work; never store `context.Context` inside a struct.
- **Modern Go idioms:** Prefer `any` over `interface{}`, standard library helpers (`slices`, `maps`, `errors.Is`/`errors.As`), and explicit constructors over `init()` side effects.
- **Concurrency & lifecycle:** Every spawned goroutine must have a clear exit path (`ctx.Done()`, closed channel, or `WaitGroup`); run `go test -race -short ./...` on concurrent code.
- **Testing:** Write table-driven tests next to the implementation (`foo_test.go`), use `t.Parallel()` when safe, and follow `test-first` for new behavior and bug fixes.
- **Dependencies:** Prefer the Go standard library; ask for explicit user approval before adding any new module to `go.mod`.
