---
name: replify-response-wrapping
description: 'Enforces that Go functions with a result, a failure mode or a place on the response path return a *replify.R as their last output, carrying the status, message, body and error, and that error is never returned beside it because the envelope already wraps it. Void functions with nothing to report are exempt. Trigger: "every function must return *replify.R", "wrap output in replify.R", "add *replify.R to return values", "standardize function results with replify".'
metadata:
  category: ecosystem-replify
  tags: "replify, golang, response-wrapping, error-handling, refactoring"
---

# Replify: Functions That Report an Outcome Return `*replify.R`

## Purpose

Makes every function in scope that actually uses the envelope return a `*replify.R` as its LAST output. Void functions (no outputs, no `error`, cannot fail) do not need it: apply reasonable judgment (see "Which functions need the envelope"). The envelope already wraps the error (status, message, body, error chain, optional pagination/metadata), so an `error` output is folded into it and never returned beside it: `(T, error)` becomes `(T, *replify.R)`, never `(T, error, *replify.R)`. Functions whose signature is fixed by the language or a framework are not skipped: a thin forced shell delegates to a converted core that returns the envelope (see "Forced signatures: shell + core"). Responsibility boundary: edits the signatures, return statements and direct call sites of functions in the named scope; does NOT redesign option/setter APIs (`replify-go-api-design`), struct encapsulation (`replify-go-encapsulation`) or logging (`replify-slogger`).

## When to Use / When NOT to Use

- **Use**: Service, repository, usecase and handler-layer functions of a Go project that adopts `github.com/polarixa/replify`.
- **Use**: New code in such a project: every new function with outputs, or that can fail, includes a `*replify.R`.
- **NOT**: Void functions with nothing to report (no outputs, no `error`, cannot fail), and pure infallible trivial helpers whose envelope would always be the same empty success.
- **Use**: Functions with fixed signatures (`main`, `ServeHTTP`, gRPC/GraphQL/WebSocket handlers, `String`, ...): keep the shell, move the logic into a core function that returns `*replify.R`.
- **NOT**: Test functions (`TestXxx`, `BenchmarkXxx`, `FuzzXxx`, `ExampleXxx`) and `init`: the Go toolchain fixes them and they hold no reusable logic. Helpers they call are still converted.
- **NOT**: Performance-critical hot paths are still converted; if the extra allocation is measured as unacceptable, report the measurement and let the user decide.
- **NOT**: Choosing between functional options and setters (use `replify-go-api-design`).

## Prerequisites & Assumptions

- Go 1.24+ and `go get github.com/polarixa/replify@latest` (import path `github.com/polarixa/replify`).
- `replify.New()` returns an **unexported** `*wrapper`, so its type can never appear in a signature. The nameable envelope type is `replify.R`, and the pointer form `*replify.R` comes from `.ReplyPtr()`. Never write `var r *replify.R = replify.New()...` (it does not compile); end every chain with `.ReplyPtr()`.
- The body is stored as `any`; read it back with `r.Body()` or `r.JSONBodyCast(&v)`.

### Scope & Context Resolution

- **Supported scopes**: project/repository, package, file, function/method. Default when none is given: the function(s) or file the user names; if none is named, ask which scope to convert instead of rewriting the whole project.
- **Rule 1 - Explicit context in the prompt**: the user's stated requirements, constraints, versions, targets and scope are authoritative. Apply this skill strictly within them. MUST NOT add assumptions or expand beyond them. If a user instruction conflicts with a skill rule, follow the user and state the deviation in one line, EXCEPT security/data-loss rules (never leak internal error detail or secrets into the envelope), which stay mandatory: flag the conflict instead.
- **Rule 2 - No extra context**: use this skill's Purpose, workflow and rules as the sole context, at the default scope. MUST NOT import unrelated requirements or assumptions.
- **Rule 3 - Explicit scope**: operate ONLY inside the named scope. Out-of-scope files may be READ as evidence but MUST NOT be modified; report out-of-scope observations as notes, never as changes. Widening scope requires explicit user approval.
- **Mutation boundary**: edits limited to functions in scope, their tests, and the minimal call-site updates needed to compile. Call sites outside the scope MUST be listed and approved before editing.

## Step-by-Step Workflow

1. **Resolve scope and context**: state the resolved scope and mutation boundary in one line at the start of the output.
2. **Inventory**: list every function and method in scope with its current return signature. Classify each as _convert_, _already compliant_, _forced shell + core_ or _exempt_ (below). Record all call sites.
3. **Shape the signature**: keep every non-`error` output, fold any `error` output into the envelope, and append one `*replify.R` as the **last** output:
   - no outputs and cannot fail (exempt): `func F()` stays `func F()`
   - no outputs but can fail or has an outcome to report: `func F()` becomes `func F() *replify.R`
   - only `error`: `func F() error` becomes `func F() *replify.R`
   - 1 output: `func F() T` becomes `func F() (T, *replify.R)`
   - value + error: `func F() (T, error)` becomes `func F() (T, *replify.R)`
   - N outputs: `func F() (A, B, C)` becomes `func F() (A, B, C, *replify.R)`
   - N outputs + error: `func F() (A, B, error)` becomes `func F() (A, B, *replify.R)`

   Position is fixed: `*replify.R` is always the last element of the output list. A function never returns both an `error` and a `*replify.R`: the envelope carries the error (`r.IsError()`, `r.Error()`, `r.StatusCode()`), so a second error output is redundant and lets the two disagree.

4. **Wrap every return path**: every `return` supplies a non-nil `*replify.R` plus the other outputs.
   - Success with data: `replify.WrapOk("<message>", data).ReplyPtr()` or `replify.New().OK().WithBody(data).WithMessage("...").ReplyPtr()`, returned with the real values (envelope last).
   - Created / no content / accepted: `WrapCreated`, `WrapNoContent`, `WrapAccepted` (or `.Created()`, `.NoContent()`, `.Accepted()`), then `.ReplyPtr()`.
   - Failure: `replify.New().<Status>().WithErrorAck(err).WithMessage("...").ReplyPtr()`, with the status matching the cause (`BadRequest`, `NotFound`, `InternalServerError`, ...). Return the zero value for the other outputs. The original `err` lives only inside the envelope.
   - Converted functions with no data: return `replify.WrapNoContent("", nil).ReplyPtr()` or an `OK()` envelope so success is still observable. Exempt void functions are left unchanged.
   - Lists: add `WithPagination(replify.FromPages(total, perPage))` and `WithTotal(n)` when the data is paged.
5. **Keep outputs consistent with the envelope**: when the function returns both a value and the envelope, the value should equal `r.Body()` (or be what the body was built from); on failure the value is the zero value and `r.IsError()` is true.
6. **Propagate**: when function A calls function B (also compliant), check `r.IsError()` / `IsSuccess()` on B's envelope, then return B's `*replify.R` unchanged or re-wrap the original cause with `AppendError(cause, "context")`. Do not rebuild it from `errors.New(r.Error())`.
7. **Update tests and call sites**: replace every `if err != nil` on a converted function with `if r.IsError()`, destructure the new output (`user, r := FindUser(id)`) and assert on `r.IsSuccess()`, `r.StatusCode()`, `r.Body()` and `r.Error()` as well as the original values. Where a call site outside the envelope world needs a Go `error` (a fixed-signature shell), derive it from the envelope there, once, at the edge.
8. **Verify**: `gofmt -l`, `go build ./...`, `go vet ./...`, `go test` for the affected packages. Grep the scope for converted functions still missing `*replify.R` and for `return` statements passing `nil` as the envelope.

## Which functions need the envelope (exempt vs convert)

The envelope is for functions that report an outcome. Do not add it where it would carry nothing.

- **Convert**: the function returns an `error`, can fail, does I/O, changes shared state a caller may need to confirm, returns a result, or sits on the request/response path.
- **Exempt**: the function is void (no outputs, no `error`) with no outcome worth reporting, or is a pure, infallible, trivial helper/accessor whose envelope would always be the same success with nothing to say. Keep its signature and give a one-line reason in the inventory.
- A void function that can fail is NOT exempt: `func F()` becomes `func F() *replify.R`.
- When in doubt, convert. "It is trivial" alone is not a reason to exempt a function that can fail or returns a result.

## Forced signatures: shell + core (no function is skipped)

Coverage target is 100% of the functions that need the envelope: each is converted or is a forced shell around a converted core.

- **Only two kinds of function keep their signature untouched**: the Go-toolchain-fixed `init`, `TestXxx`, `BenchmarkXxx`, `FuzzXxx`, `ExampleXxx` (they hold no reusable logic; call converted helpers and assert on the envelope), and the **forced shells** below.
- **Forced shell**: a function whose signature is dictated by the language, an interface or a framework: `main`, `String`, `Error`, `Write`, `Read`, `Close`, `ServeHTTP`, `Less/Len/Swap`, `MarshalJSON`/`UnmarshalJSON`, `Scan`/`Value`, middleware, framework handlers (`gin.HandlerFunc`), gRPC/GraphQL/WebSocket handlers, library callbacks, function literals passed to such callbacks.
- **Pattern**: extract the logic into a core function that returns `*replify.R` (unexported name, e.g. `run`, `serve`, `marshal`), and let the shell only adapt:
  - `main`: `func main() { if r := run(); r.IsError() { fmt.Fprintln(os.Stderr, r.Error()); os.Exit(1) } }`
  - `ServeHTTP`: `func (h H) ServeHTTP(w http.ResponseWriter, req *http.Request) { h.serve(req).Write(w) }`
  - `MarshalJSON() ([]byte, error)`: the core returns `([]byte, *replify.R)`; the shell turns `r.IsError()` into the `error` the interface demands.
  - gRPC/GraphQL: the core returns `(Resp, *replify.R)`; the shell maps `r.StatusCode()` to the protocol's status and returns `Resp`.
- A shell contains no business logic, only adaptation. It is the single place where an envelope is turned back into a protocol-fixed output (`error`, HTTP write, exit code).
- Constructors/factories and trivial accessors are converted too: `NewX() *X` becomes `NewX() (*X, *replify.R)`; a getter becomes `(T, *replify.R)`.
- If the interface being satisfied is itself in scope (declared in the scope), convert the interface and all its implementations together instead of using shells.

## Enterprise Rules & Standards (MUST / SHOULD / MUST NOT)

- **MUST**: Stay within the resolved scope; MUST NOT modify or expand beyond it without explicit user approval.
- **MUST**: 100% of in-scope functions that use the envelope return exactly one `*replify.R` as their last output, on every code path including early returns and recovered panics, or are a forced shell delegating to a converted core.
- **MUST NOT**: Add `*replify.R` to a void function with nothing to report; record it as exempt with a reason instead.
- **MUST**: Preserve every original non-`error` output (type, order, meaning); fold `error` into the envelope and append the envelope as the last output.
- **MUST NOT**: Return an `error` output together with a `*replify.R`; no signature in scope may contain both.
- **MUST**: Build the envelope through `.ReplyPtr()`; MUST NOT declare variables as the unexported wrapper type.
- **MUST**: Return a non-nil `*replify.R` on every path, including failures.
- **MUST**: Set a status that reflects the outcome (2xx success, 4xx caller faults, 5xx server faults); MUST NOT return an error envelope with status 200.
- **MUST**: Attach errors with `WithErrorAck`/`WithErrorAckf`/`AppendError*` so the cause chain and stack trace survive.
- **MUST**: Preserve behaviour: same data, same error causes, same side effects and ordering.
- **SHOULD**: Give every envelope a short, human-readable `WithMessage`.
- **SHOULD**: Use one message/status convention across the scope.
- **MUST NOT**: Return `nil`, a zero `replify.R{}` or a bare `replify.New()` envelope (`Processing` status) as the envelope.
- **MUST NOT**: Let the envelope and the other outputs disagree (error envelope with a non-zero value output, or success envelope with a zero value output that was meant to carry data).
- **MUST NOT**: Put secrets, raw SQL, internal paths or stack traces in the client-facing `message`; keep detail in the error chain/debugging fields and expose it only in non-production builds (`WithDebugging*`).
- **MUST NOT**: Panic to signal failure in converted functions.
- **MUST NOT**: Change exported function names, or edit call sites outside the scope without approval.
- **MUST**: Return `*replify.R` directly at each return site, built inline with replify's own builders (`replify.WrapOk(...)`, `replify.New().NotFound().WithErrorAck(err).WithMessage("...").ReplyPtr()`).
- **MUST NOT**: Create an envelope helper file or layer (`envelope.go`, `response.go`) or per-package wrapper functions such as `okEnvelope`, `doneEnvelope`, `badRequestEnvelope`, `internalErrorEnvelope`, `unprocessableEnvelope`. They re-wrap what replify already provides, hide the status at the call site, and add an API surface nobody asked for. Likewise, no package-level "envelope conventions" comment block; put the one-line status/message choice next to the return that uses it, or in the report.
- **MUST NOT**: Leave logic inside a forced shell; move it to a core that returns `*replify.R`.

## Go Conventions for Converted Code

Converted code must stay idiomatic, simple and consistent with the repository (Google/Uber/stdlib style). The conversion changes the carrier only; it must not add style churn.

- **Simplicity**: return early, no `else` after `return`, no nesting added by the conversion; one clear responsibility per function. Do not add trivial helpers that wrap a single expression (this includes envelope builders, see the rule above).
- **Cores for shells**: name the core by its job and keep it unexported (`run`, `serve`, `marshal`), not `doXxx`/`xxxCore`/`xxxImpl`. Place it directly after its shell's receiver group or right below the shell; do not create a new file for it. Follow the file's existing ordering (types, constructors, exported methods, unexported methods, package functions) and keep related functions together.
- **No new package-level state**: no new global variables, constants files or `init()`. A status or message used once stays inline at its return; a message shared by several returns of one function may be a local `const`.
- **Messages**: short, client-safe, no trailing punctuation drift; reuse the wording and status mapping the project already uses.
- **Errors**: keep wrapping context with `%w` before handing the error to `WithErrorAck`, so `errors.Is` / `errors.As` still work on the cause. Never discard an error silently; an error ignored today stays ignored and is reported, not fixed.
- **Performance**: the envelope is one allocation per call; do not add reflection, goroutines, buffers or caching. If a hot path is measured as unacceptable, report the benchmark instead of optimizing blind.
- **Public API**: signature changes of exported functions are breaking changes; mark each one and list out-of-scope callers. Zero values stay usable.
- **Docs**: update the doc comment of every converted exported function so it states the envelope, its statuses and what the value output is on failure (zero value). Comments explain why, not what.
- **Tooling**: run `gofmt`/`goimports`, `go vet`, `go test` (plus `-race` when the scope uses concurrency) and the repository's `staticcheck`/`golangci-lint` config if present; do not add tools or dependencies.

## Examples (good vs. bad, with realistic code or output)

**Bad**: no envelope.

```go
func FindUser(id string) (*User, error) {
    u, err := repo.Get(id)
    if err != nil {
        return nil, err
    }
    return u, nil
}
```

**Good**: `(*User, error)` becomes `(*User, *replify.R)`; the error is inside the envelope.

```go
func FindUser(id string) (*User, *replify.R) {
    u, err := repo.Get(id)
    if err != nil {
        return nil, replify.New().
            NotFound().
            WithErrorAck(err).
            WithMessage("User not found").
            ReplyPtr()
    }
    return u, replify.WrapOk("User retrieved successfully", u).ReplyPtr()
}
```

**Bad**: error returned beside the envelope (redundant, can disagree).

```go
func FindUser(id string) (*User, error, *replify.R) { ... }
```

**Only `error`**:

```go
func Save(u *User) *replify.R {
    if err := repo.Save(u); err != nil {
        return replify.New().InternalServerError().WithErrorAck(err).WithMessage("Save failed").ReplyPtr()
    }
    return replify.WrapOk("Saved", nil).ReplyPtr()
}
```

**1 output**:

```go
func Count() (int, *replify.R) {
    n := repo.Count()
    return n, replify.WrapOk("Counted", n).ReplyPtr()
}
```

**N outputs**:

```go
func Stats() (int, float64, bool, *replify.R) {
    a, b, c := compute()
    return a, b, c, replify.WrapOk("Stats ready", map[string]any{"a": a, "b": b, "c": c}).ReplyPtr()
}
```

**No outputs**:

```go
func Purge(id string) *replify.R {
    if err := repo.Delete(id); err != nil {
        return replify.New().InternalServerError().WithErrorAck(err).WithMessage("Purge failed").ReplyPtr()
    }
    return replify.WrapNoContent("Purged", nil).ReplyPtr()
}
```

**Propagating**:

```go
func ShowProfile(id string) (*Profile, *replify.R) {
    u, r := FindUser(id)
    if r.IsError() {
        return nil, r // propagate unchanged
    }
    p := buildProfile(u)
    return p, replify.WrapOk("Profile ready", p).ReplyPtr()
}
```

**Bad**: success envelope with an error, nil envelope, wrong status.

```go
func Save(u *User) *replify.R {
    if err := repo.Save(u); err != nil {
        return replify.New().OK().WithErrorAck(err).ReplyPtr() // 200 with an error
    }
    return nil // nil envelope
}
```

**Forced shell + core**:

```go
// Core: all logic, returns the envelope.
func (h Handler) serve(req *http.Request) *replify.R {
    u, r := FindUser(req.URL.Query().Get("id"))
    if r.IsError() {
        return r
    }
    return replify.WrapOk("User retrieved successfully", u).ReplyPtr()
}

// Shell: signature fixed by http.Handler; adaptation only.
func (h Handler) ServeHTTP(w http.ResponseWriter, req *http.Request) {
    h.serve(req).Write(w)
}
```

**Scope handling**

- **Prompt**: "Convert only `internal/user/service.go`."
- **Good**: Converts every function in that file, updates its direct callers only if approved, and lists other packages' callers as notes.
- **Bad**: Converts the whole repository and rewrites all handlers.

**Bad**: a helper file that wraps replify's builders.

```go
// envelope.go
func okEnvelope(message string, body any) *replify.R {
    return replify.WrapOk(message, body).ReplyPtr()
}

func badRequestEnvelope(err error, message string) *replify.R {
    return replify.New().BadRequest().WithErrorAck(err).WithMessage(message).ReplyPtr()
}

// caller
return nil, badRequestEnvelope(err, "invalid image")
```

**Good**: the envelope is built where it is returned.

```go
return nil, replify.New().BadRequest().WithErrorAck(err).WithMessage("invalid image").ReplyPtr()
// success
return img, replify.WrapOk("Image decoded", img).ReplyPtr()
```

The only new file a conversion may add is a test file. A function that already exists in the scope may be reused for propagation (return the callee's `*replify.R`), but no new envelope-building helper is introduced.

## Checklist (verifiable, copy-pasteable)

- [ ] Scope and mutation boundary stated once.
- [ ] Inventory table lists every in-scope function: converted, already compliant, forced shell with its core, or exempt with a reason.
- [ ] Coverage is 100% of functions that need the envelope: none lacks `*replify.R` except toolchain-fixed `init`/tests, forced shells and listed exempt void/trivial functions.
- [ ] Every converted function has exactly one `*replify.R` as its LAST output; all non-`error` outputs preserved in order.
- [ ] No signature in scope has both `error` and `*replify.R`.
- [ ] No new envelope helper file or helper functions; every return site builds or propagates `*replify.R` directly.
- [ ] Every return path supplies a non-nil `*replify.R` built with `.ReplyPtr()`.
- [ ] Error envelopes carry a matching 4xx/5xx status and `WithErrorAck`/`AppendError*`; success envelopes use 2xx.
- [ ] Failure paths return zero values plus an error envelope; success paths return the value that built the body.
- [ ] No sensitive detail in client-facing messages.
- [ ] Nested calls propagate the inner envelope instead of rebuilding it from a string.
- [ ] Tests and call sites updated to destructure and assert on the envelope.
- [ ] `gofmt -l`, `go build ./...`, `go vet ./...` and `go test` pass for affected packages.
- [ ] Forced shells contain no logic and each names its core; out-of-scope callers listed in the report.

## Common Pitfalls

- Writing `*replify.R` while building with `replify.New()...` and no `.ReplyPtr()`: a compile error, since `New()` returns an unexported type.
- Adding `envelope.go` with `okEnvelope`/`badRequestEnvelope`-style helpers: use replify's builders directly at the return site.
- Returning `nil` as the envelope on a failure path, so callers panic on `r.IsError()`.
- Returning `replify.New().ReplyPtr()` for success: the default status is `Processing`, not `OK`.
- Returning `error` beside `*replify.R`, leaving callers unsure which to trust.
- Skipping a function because "it is just a getter/constructor/handler": convert it or give it a core. Only void or pure infallible helpers with nothing to report may be exempt, with a stated reason.
- Adding `*replify.R` to a void function that cannot fail, producing an envelope no caller reads.
- Putting business logic in a forced shell (`ServeHTTP`, `main`) instead of a core that returns `*replify.R`.
- Using `WithError(err.Error())` instead of `WithErrorAck(err)`, losing the cause chain.
- Calling `AppendError(nil, msg)`: it overwrites the envelope's error, dropping the cause.
- Changing the signature of an interface-bound method (`ServeHTTP`, `String`, `Close`) directly and breaking interface satisfaction: use shell + core.
- Placing `*replify.R` anywhere but last, or mixing positions across a package.
- Reading `r.Body()` without a nil/type check; prefer `JSONBodyCast(&v)` or check `IsBodyPresent()` first.

## References (official docs, standards)

- [replify repository and README](https://github.com/polarixa/replify)
- [replify on pkg.go.dev](https://pkg.go.dev/github.com/polarixa/replify)
- [Effective Go: Multiple return values](https://go.dev/doc/effective_go#multiple-returns)
- [Go blog: Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors)
- [RFC 9110: HTTP Semantics, status codes](https://www.rfc-editor.org/rfc/rfc9110#name-status-codes)
