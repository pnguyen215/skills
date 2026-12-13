---
name: golang-engineering-standards
description: 'Senior/Staff-level Go engineering standards for writing, reviewing and refactoring production Go libraries, SDKs and services: simple idiomatic code, function design, naming, file and declaration organization, library API design, error handling, evidence-based performance, concurrency, testing and tooling. Trigger: "Go coding conventions", "review this Go code like a staff engineer", "idiomatic Go architecture", "optimize Go memory allocations", "Go library design standards", "organize Go files and declarations".'
metadata:
  category: language-specific
  tags: "golang, conventions, architecture, performance, library-design, code-review, clean-code"
---

# Go Engineering Standards

## Purpose

Applies the practices of Google, Uber, the Go standard library and mature open-source Go projects so the code is simple, idiomatic, maintainable, efficient by evidence, and safe for library consumers. Responsibility boundary: writes, reviews and refactors Go code inside the named scope. It does NOT run dedicated security, cross-platform or GoDoc audits, and does NOT rewrite working code only because another implementation is possible.

Golden rule: write Go that is easy to read, easy to maintain, correct by design and efficient by evidence. Prefer boring, straightforward, idiomatic Go over clever solutions.

## When to Use / When NOT to Use

- **Use**: Writing new Go packages or libraries, reviewing Go changes, deciding file/declaration layout, designing public APIs, removing needless abstraction, reducing allocations with evidence.
- **NOT**: Enterprise baseline (modules, `slog`, context propagation) only: use `golang`.
- **NOT**: Vulnerability audits (`golang-audit-security`), cross-platform audits (`golang-audit-cross-platform`), GoDoc coverage (`golang-audit-godoc-coverage`, `golang-godoc-engineer`).
- **NOT**: Profiling or benchmark methodology in depth (`performance-profiling`, `performance-benchmarking`).
- **NOT**: Renaming only (`code-quality-function-renamer`).

## Prerequisites & Assumptions

- Treat the repository as a reusable Go library unless the project says otherwise.
- Scope is the file, package or change the user names; default to the code under discussion. Out-of-scope files may be read as evidence but MUST NOT be modified.
- Explicit user instructions and the project's own conventions, Go version, dependencies and lint config win over this skill, except correctness and security rules (flag the conflict instead of silently following).
- A review request is analysis-only and MUST NOT edit code.

## Step-by-Step Workflow

1. **Inspect before changing**: repository structure, package responsibilities, naming and organization conventions, architectural patterns, Go version (`go.mod`), dependencies, existing tests and tooling (`Makefile`, `.golangci.yml`), public APIs and compatibility constraints.
2. **State the scope** in one line: files in scope and whether the task is edit or review-only.
3. **Evaluate** against the priority order: correctness, clarity, simplicity, concision, maintainability, performance, consistency. A higher priority always beats a lower one.
4. **Check each dimension**: responsibility of every function; unnecessary complexity or redundant logic; function boundaries and naming; file and declaration organization; error handling and edge cases; memory, CPU and concurrency risks; API usability and backward compatibility.
5. **Make incremental, focused changes** that preserve behavior. No unrelated refactoring, no abstraction added only to satisfy a style preference.
6. **Prove it**: `gofmt`/`goimports`, `go vet`, `go test`, `go test -race` for concurrent code, `staticcheck` or `golangci-lint` when the project uses them. Benchmark before and after any performance claim.
7. **Report**, grouping review findings by severity: (1) critical correctness or security, (2) performance, (3) maintainability, (4) style and consistency, (5) optional refactors. Explain significant architectural or performance decisions.

## Enterprise Rules & Standards (MUST / SHOULD / MUST NOT)

### Function design

- **MUST**: One clear responsibility per function, understandable without reading unrelated functions.
- **MUST**: Return early to reduce nesting; no `else` after a `return`.
- **SHOULD**: Keep variable scope small, parameters few and state dependencies minimal.
- **SHOULD**: Extract a helper only when it improves readability, reuse or separation of concerns.
- **MUST NOT**: Create trivial helpers that wrap one expression, or premature generic abstractions to remove small duplication.
- **MUST NOT**: Prefer clever control flow over explicit, straightforward flow.

### Naming

- **MUST**: `MixedCaps`/`mixedCaps`; never snake_case for normal identifiers.
- **MUST**: Names state intent, not implementation; drop words repeating the package or receiver (`user.UserService` becomes `user.Service`).
- **SHOULD**: Short names in small scopes, descriptive names in wide scopes; receivers of one or two characters, consistent per type.
- **MUST NOT**: Name packages `common`, `util` or `helpers`.
- **MUST**: Export only intentional public API, and document every exported package, type, function and constant.

### File and declaration organization

- **MUST**: Organize files by responsibility and domain concept, not by declaration kind.
- **MUST NOT**: Create a global `constants.go` by reflex; keep constants and package-level variables next to the code that uses them, grouped in `const (...)` blocks when related. A dedicated file is fine for genuinely shared declarations that aid discoverability.
- **MUST NOT**: Use mutable global state, needless package-level variables, or side effects in `init()`. Keep files small enough to navigate.
- **SHOULD**: Define small, focused interfaces near their consumer; add an interface only when there is a real need.
- **SHOULD**: Order each file as: types, constructors (`New...`), exported methods, unexported methods, exported package functions, unexported helpers. Group methods by receiver, keep constructors beside their type, order by call flow with primary operations before supporting details. This is a convention: readability and logical grouping win.

### Package and library design

- **MUST**: Design APIs from the consumer's view: minimal, intuitive, predictable; hide internals.
- **MUST**: Keep backward compatibility of existing public APIs unless a break is explicitly requested.
- **MUST**: Keep packages cohesive with no import cycles; prefer the standard library over a new dependency for small utilities.
- **SHOULD**: Make zero values useful and safe; use functional options only when they give real benefit.
- **MUST NOT**: Add configuration surface, tools or dependencies without a clear justification.

### Error handling

- **MUST**: Handle every error explicitly; never discard one without a documented reason.
- **MUST**: Return errors for expected failures; reserve `panic` for programmer error.
- **MUST**: Add context with `%w`, check with `errors.Is`/`errors.As`, and avoid redundant wrapping.
- **SHOULD**: Messages are clear, concise and actionable.
- **MUST NOT**: Use errors as normal control flow.

### Performance

- **MUST**: Optimize only against requirements or a measured bottleneck; no performance claim without a benchmark or `pprof` evidence, and compare implementations before adding complexity.
- **SHOULD**: Preallocate slices and maps of known size; avoid needless copies of slices, maps and large structs; avoid repeated `string`/`[]byte` conversions; use `strconv` over `fmt` for simple conversions; hoist loop-invariant work.
- **SHOULD**: Avoid reflection and avoid retaining large objects longer than needed.
- **MUST**: Reuse buffers (`sync.Pool`, shared `bytes.Buffer`) only when ownership and concurrency semantics are clear.
- **MUST NOT**: Trade readability for unmeasured speed.

### Concurrency

- **MUST**: Every goroutine has an owner and a defined exit; honor `context` cancellation and deadlines; no goroutine leaks.
- **MUST**: Protect shared mutable state; use channels, mutexes and atomics for their intended cases.
- **MUST NOT**: Introduce concurrency without measurable benefit or add unnecessary synchronization.
- **SHOULD**: Keep concurrent behavior predictable and testable.

### Testing

- **MUST**: Test meaningful behavior, error paths, boundaries and nil inputs; keep tests deterministic and independent.
- **SHOULD**: Table-driven tests when they clarify; `t.Parallel()` only when provably safe; benchmarks for performance-critical code.
- **MUST NOT**: Write brittle tests tied to implementation details or mock more than necessary.

### Documentation and comments

- **MUST**: Comments explain why, not what; update docs when behavior or public API changes.
- **SHOULD**: Add examples for non-obvious public APIs.

## Examples (good vs. bad, with realistic code or output)

Early return and error context:

```go
// Bad: nested, else after return, error discarded.
func Load(path string) *Config {
	data, err := os.ReadFile(path)
	if err == nil {
		var c Config
		json.Unmarshal(data, &c)
		return &c
	} else {
		return nil
	}
}

// Good: flat, explicit, wrapped.
func Load(path string) (*Config, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, fmt.Errorf("read config %q: %w", path, err)
	}
	var c Config
	if err := json.Unmarshal(data, &c); err != nil {
		return nil, fmt.Errorf("decode config %q: %w", path, err)
	}
	return &c, nil
}
```

Preallocation and cheap conversion:

```go
// Bad
var out []string
for _, id := range ids {
	out = append(out, fmt.Sprintf("%d", id))
}

// Good
out := make([]string, 0, len(ids))
for _, id := range ids {
	out = append(out, strconv.Itoa(id))
}
```

Review output shape:

```text
Scope: store/cache.go (review only)
[Critical]    cache.go:88  error from Close() discarded; wrap and return.
[Performance] cache.go:41  map grown in loop; len(keys) known, preallocate (confirm with BenchmarkFill).
[Style]       cache.go:12  receiver `cache` vs `c` used elsewhere in file.
[Optional]    cache.go:60  trivial helper isEmpty(s) wraps len(s)==0.
```

## Checklist (verifiable, copy-pasteable)

- [ ] Repository, Go version, conventions and tooling inspected before changes.
- [ ] Scope stated; nothing outside it modified.
- [ ] Every function has one clear purpose; no trivial wrappers or premature abstractions.
- [ ] Names are idiomatic, concise and not stuttering; no `util`/`common`/`helpers` packages.
- [ ] Constants and variables live near their users; no reflex `constants.go`; no mutable globals.
- [ ] Declarations ordered consistently (types, constructors, exported, unexported, helpers).
- [ ] Public API minimal, backward compatible, zero value safe.
- [ ] Every error handled, wrapped with `%w`, checked with `errors.Is`/`As`.
- [ ] Performance claims backed by a benchmark or `pprof`.
- [ ] Goroutines have owners, exits and context cancellation; `go test -race` clean.
- [ ] `gofmt`, `go vet`, `go test` (and the project linter) pass.
- [ ] Review findings grouped by severity; no rewrite of working code without value.

## Common Pitfalls

- Rewriting working code because another implementation is possible.
- Adding interfaces, options or generics "for flexibility" with no second user.
- Centralizing every constant in one file, or splitting one concept across many tiny files.
- Optimizing without a benchmark, or with `sync.Pool` where ownership is unclear.
- Starting goroutines without a way to stop them.
- Breaking an exported signature while "cleaning up".
- Applying the function-ordering convention so rigidly that related code is separated.

## References (official docs, standards)

- [Effective Go](https://go.dev/doc/effective_go)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Google Go Style Guide](https://google.github.io/styleguide/go/)
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)
- [Organizing a Go module](https://go.dev/doc/modules/layout)
- [Profiling Go Programs](https://go.dev/blog/pprof)
