---
name: replify-library-migration
description: 'Researches an existing Go library, SDK or project for ad-hoc cases and defects, proposes a fix plan, then after approval rewrites it into a new release with every planned issue fixed, *replify.R as the result carrier and no dependencies beyond the Go standard library and replify. Envelope messages are human-readable; Go errors carry technical detail for developers. Covers release versioning, public error contract and consumer migration guide. Trigger: "audit and rewrite this library with replify", "rewrite this SDK with zero dependencies", "find all problems in this Go project and fix them", "migrate this library to replify".'
metadata:
  category: ecosystem-replify
  tags: "replify, golang, sdk, library-design, response-wrapping, refactoring"
---

# Replify: Research, Fix and Rewrite a Go Library or SDK

## Purpose

Takes an existing Go library, SDK or project and delivers its next release in three stages: **research** every ad-hoc case and problem with evidence, **plan** the fixes and get them approved, then **rewrite** so the planned issues are fixed, every function that reports an outcome returns a `*replify.R` as its LAST output (`(T, error)` becomes `(T, *replify.R)`, never both), and the module depends only on the Go standard library and `github.com/polarixa/replify`. Responsibility boundary: changes what the approved plan names, plus the envelope conversion and what those force (call sites, tests, examples, docs); does NOT add features, or change behavior that no finding covers.

## When to Use / When NOT to Use

- **Use**: An existing Go module is to be audited, repaired and rebuilt on replify with no other third-party dependency.
- **NOT**: Converting a few functions of an application (use `replify-response-wrapping`).
- **NOT**: Finding bugs without changing code (use `code-quality-bug-detection`).
- **NOT**: A new library with no existing code, or non-Go code.

## Prerequisites & Assumptions

- A Go module with Go 1.24+. Raising the `go` directive raises the floor for every consumer: report it.
- `go get github.com/polarixa/replify@latest`, then record the pinned version. Every consumer inherits it.
- `replify.New()` returns an **unexported** `*wrapper`; the nameable type is `*replify.R`, so every chain ends with `.ReplyPtr()`.
- Verify replify behavior against the pinned version, not memory. In v1.0.62:
  - `r.Error()` returns a `string`, scrubbed by default.
  - `r.Cause()` returns the **innermost** error, unscrubbed. A single `%w` or `AppendError` context above it is dropped; an error wrapping two or more (`%w: %w`) stays whole.
  - `JSON()` and `Write()` emit the error text as `issue.message`, beside the human `message`.
  - The envelope has no `Unwrap`, so `errors.Is(r, target)` is always false.
  - `*replify.R` itself satisfies `error`, so a **successful** envelope assigned to an `error` variable is non-nil.
- replify ships `pkg/slogger`, `pkg/strutil` and `pkg/strchain`; they may replace logging and string dependencies.

### Scope & Context Resolution

- **Supported scopes**: repository/module (default), package, file.
- **Rule 1 - Explicit context in the prompt**: the user's stated requirements, constraints, versions, targets and scope are authoritative. Apply this skill strictly within them. If a user instruction conflicts with a skill rule, follow the user and state the deviation in one line, EXCEPT security/data-loss rules (never leak internal error detail or secrets into the envelope), which stay mandatory: flag the conflict instead.
- **Rule 2 - No extra context**: use this skill's Purpose, workflow and rules as the sole context, at the default scope. MUST NOT import unrelated requirements or assumptions.
- **Rule 3 - Explicit scope**: operate ONLY inside the named scope. Out-of-scope files may be READ as evidence but MUST NOT be modified. Widening scope requires explicit user approval.
- **Mutation boundary**: nothing is edited before the plan is approved. After that: the scope's code, tests, examples, docs, `go.mod`/`go.sum` and changelog, in place on a new branch unless the user names an output directory.

## Step-by-Step Workflow

**Stage 1 - Research (read-only)**

1. **Resolve scope** and state it with the mutation boundary in one line.
2. **Baseline**: `go build ./...`, `go vet ./...`, `go test -race -cover ./...`; record results, failures included. Save `go doc -all` of each package outside the repository.
3. **Read every file in scope** and follow callers, goroutines and resource lifetimes.
4. **Find problems** across every category below, recording each in the findings register.
5. **Map dependencies**: each non-stdlib import other than replify, including test-only and nested modules (`go list -m all`, `go list -deps -test ./...`), with the symbols used and its replacement.
6. **Map the error contract**: exported sentinels, error types, `errors.Is`/`errors.As` behavior and matched error strings.

**Stage 2 - Plan (stop for approval)**

7. **Propose the plan** (see "Fix plan") and wait. No edits before the user answers.

**Stage 3 - Rewrite**

8. **Safety net**: characterization tests for behavior that must survive (they pass on the old code), and one reproducing test per confirmed defect (it fails on the old code).
9. **Rewrite** leaf-first, one package at a time: replace dependencies, fix that package's findings, convert signatures. Build and test stay green after each package.
10. **Consumers**: update `examples/`, `README`, package docs; write the migration guide and changelog.
11. **Verify and close**: run the checks, re-audit the new code with the same categories, and mark each finding fixed (with its test), deferred (with a reason) or disproved.

## Research: what to look for

| Category     | Ad-hoc cases and problems                                                                                                                                   |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Correctness  | Edge cases (nil, empty, zero, overflow, unicode), one-off special cases, wrong defaults, unreachable code                                                   |
| Errors       | Vague or leaking messages, errors without context, ignored or swallowed errors, lost causes, string matching, panics, `log.Fatal`/`os.Exit` in library code |
| Concurrency  | Data races, goroutine leaks, missing cancellation, unsynchronized globals, `context` stored or ignored                                                      |
| Resources    | Unclosed bodies, files and rows, timers, missing timeouts, unbounded reads and growth                                                                       |
| Security     | Injection, weak randomness or crypto, secrets in code or logs, path traversal, disabled TLS verification                                                    |
| Design       | Duplicated logic, hardcoded values, hidden global state, `init` side effects, inconsistent naming and shape                                                 |
| Performance  | Allocations in hot paths, quadratic work, needless copies (claim only with a benchmark)                                                                     |
| Portability  | OS-specific paths, signals or file modes                                                                                                                    |
| Tests, docs  | Untested public behavior, flaky tests, stale or wrong documentation, `TODO`/`FIXME`/`HACK`                                                                  |
| Dependencies | Every third-party import, and what it pulls in                                                                                                              |

Run `staticcheck`, `govulncheck` or `golangci-lint` if already installed; say which were not.

**Findings register**: `ID | Category | Severity | file:line | Evidence | Proposed fix | Breaking`. Severity is Critical, High, Medium or Low. Evidence is **confirmed** (reproduced, or unambiguous from the code with the failing input stated) or **suspected** (say what would prove it). Never report an unchecked guess as a defect, and list any file not read.

## Fix plan

The plan presented for approval contains:

1. Findings ordered by severity, each with its fix and whether it changes behavior or public API.
2. Dependency table: dependency, symbols used, replacement (stdlib, replify, or own code with estimated size).
3. Lost error behaviors (see "Public error contract") and breaking changes.
4. Package order and phases, smallest reviewable steps first.
5. Release strategy: `v1+` takes a new `/vN` module path; `v0` or unreleased breaks in place.
6. Open decisions for the user, each with a recommendation.

## Zero dependencies

Only the standard library, `github.com/polarixa/replify` and the module itself may be imported, in code, tests and examples.

- Prefer stdlib (`net/http`, `log/slog`, `encoding/json`, `errors`, `slices`, `maps`, `testing`), then replify's packages, then a small internal implementation of only the symbols actually used.
- Copied code keeps its license and notice; a license that forbids that is a blocker.
- **Ask, never improvise**, when no safe replacement exists: database drivers, gRPC and protobuf, cloud provider SDKs, `golang.org/x/...`, cryptography, and complex formats such as YAML. Options: keep it as a named exception, move it behind an interface the consumer implements, move it to a separate module, or drop the feature.
- MUST NOT hand-roll cryptography, authentication or token verification primitives.
- Proof: `go list -deps -test -f '{{if not .Standard}}{{.ImportPath}}{{end}}' ./...` prints only this module and replify.

## Envelope conversion

| Original                            | Converted                                |
| ----------------------------------- | ---------------------------------------- |
| `func F() error`                    | `func F() *replify.R`                    |
| `func F() (T, error)`               | `func F() (T, *replify.R)`               |
| `func F() (A, B, error)`            | `func F() (A, B, *replify.R)`            |
| `func F() T` (not exempt)           | `func F() (T, *replify.R)`               |
| `func F() (T, bool)`                | `func F() (T, bool, *replify.R)`         |
| `type Handler func(ctx, Msg) error` | `type Handler func(ctx, Msg) *replify.R` |
| `func(*Config) error` (option)      | `func(*Config) *replify.R`               |
| `iter.Seq2[T, error]`               | `iter.Seq2[T, *replify.R]`               |
| `<-chan error`                      | `<-chan *replify.R`                      |

- **Exempt**, with a one-line reason: void with nothing to report, and pure infallible trivial helpers, accessors, fluent setters and `func(*Config)` options. A function that can fail is never exempt.
- **Declared in scope** (your interfaces and function types): convert the type and all implementations together.
- **Declared outside** (`io.Reader`, `io.Closer`, `http.Handler`, `json.Marshaler`, `sql.Scanner`, gRPC services, `main`): keep a thin shell over an unexported core that returns `*replify.R`. `init` and test functions keep their signatures. Never hand-edit generated files.
- A shell returning `error` returns `nil` on success and `r.Cause()` on failure, never `r`. Re-add lost context there: `fmt.Errorf("decode user: %w", r.Cause())`.

## Messages and errors

Every envelope carries two texts for two readers. Write both on purpose.

|         | `WithMessage` (every envelope)                                   | Go error (failures)                                 |
| ------- | ---------------------------------------------------------------- | --------------------------------------------------- |
| Reader  | End user or API consumer                                         | Developer debugging                                 |
| Style   | Plain, professional sentence: capital first letter, final period | Go style: lowercase, no final punctuation           |
| Content | What happened and, on failure, what to do next                   | Package, operation, subject, offending value, cause |
| Never   | Error strings, type or function names, jargon, internals         | Secrets, tokens, passwords, personal data           |

- Success messages say what was done: `"The user was retrieved successfully."`, not `"ok"` or `"success"`.
- Failure messages are specific and actionable: `"The user ID is required."`, not `"Something went wrong."` or `"bad request"`.
- Use one term per concept across the module. Follow the project's language and localization.
- Never `WithMessage(err.Error())`.
- Error format: `<package>: <operation> <subject>: <detail or cause>`, for example `users: get user "42": remote returned status 503`.

**Keep the detail visible through `r.Cause()`** (check on the pinned version, and pin it with a test):

- Kind plus cause: `fmt.Errorf("users: decode user %q: %w: %w", id, ErrDecode, err)`. The full text survives, and `errors.Is`/`errors.As` reach both.
- One sentinel or none, with detail: `fmt.Errorf` without `%w` when nothing must match, otherwise a small exported error type with fields, an `Is` method and no `Unwrap`.
- `io.EOF` and other identity-compared errors are returned bare.

**Public HTTP or RPC boundary**: a server must not send the technical text to clients. Log `r.Cause()`, then send only status and message, inline in the shell: `replify.New().WithStatusCode(r.StatusCode()).WithMessage(r.Message()).Write(w)`. `ReleaseIssue` does not remove the text in v1.0.62.

## Public error contract

Callers read `r.Cause()`, the innermost error only.

| Contract                                                         | Through the envelope                                 |
| ---------------------------------------------------------------- | ---------------------------------------------------- |
| Sentinel or error type at the bottom of the chain (no `Unwrap`)  | Survives                                             |
| Error wrapping two or more with `%w: %w`                         | Survives whole, `errors.Is` and `errors.As` included |
| Error type with a single `Unwrap` (`*APIError`, `*fs.PathError`) | **Lost**: `errors.As` fails                          |
| Sentinel or context added with a single `%w` or `AppendError`    | **Lost**                                             |

Keep a lost item by rewrapping it as `%w: %w` with a kind sentinel, or by giving the type an `Is` method and no `Unwrap`. Where neither works, ask the user; keeping that function on `error` is a recorded deviation.

## Enterprise Rules & Standards (MUST / SHOULD / MUST NOT)

- **MUST**: Finish research and get the plan approved before editing.
- **MUST**: Trace every behavior change to a finding ID; a problem found mid-rewrite is added to the register and, if breaking or risky, approved first.
- **MUST**: Fix every approved finding with a test that failed before; say so where no test is possible.
- **MUST**: Return a non-nil `*replify.R` on every path, built inline with `.ReplyPtr()`, and propagate a callee's envelope unchanged.
- **MUST**: Preserve behavior no finding covers, including partial results (bytes read, items processed) and `io.EOF`.
- **MUST**: Set a status matching the cause (4xx caller, 5xx server; an HTTP client keeps the remote status; a timeout is `GatewayTimeout`) and attach the cause with `WithErrorAck` (not `AppendError`, which drops its text from `r.Cause()`).
- **MUST**: Give every envelope a human-readable `WithMessage` and every failure a technical, developer-readable error (see "Messages and errors").
- **MUST NOT**: Send the error text to clients of a public boundary, or put it in the message.
- **MUST**: Fix root causes, not symptoms, and remove the special case the old code added around them.
- **SHOULD**: Choose the simplest design that fixes the finding.
- **MUST NOT**: Claim "all issues fixed" while any finding is deferred or unverified; report the counts.
- **MUST NOT**: Create envelope helper files or wrappers (`envelope.go`, `okEnvelope`), or call `Release` on a returned envelope.
- **MUST NOT**: Add features, delete or weaken tests, or put secrets, SQL, internal paths or stack traces in envelope messages.
- **MUST NOT**: Tag, publish or push a release.

## Go Conventions for Rewritten Code

- Early returns, no `else` after `return`, no new package-level state or `init()`.
- Name cores by job (`run`, `serve`, `read`), unexported, next to their shell.
- Accept a `context.Context` first where work can block; every goroutine has an owner and an exit.
- Doc comments on exported symbols state statuses, values on failure and what `r.Cause()` yields.
- The envelope allocates: benchmark hot paths before and after and report the numbers.

## Examples (good vs. bad, with realistic code or output)

**Findings register**

| ID  | Category    | Severity | Location       | Evidence                                             | Fix                           | Breaking |
| --- | ----------- | -------- | -------------- | ---------------------------------------------------- | ----------------------------- | -------- |
| F01 | Resources   | High     | `client.go:88` | confirmed: body not closed on non-200                | `defer` close after the check | no       |
| F02 | Concurrency | High     | `cache.go:31`  | suspected: map read without lock; needs `-race` test | guard with `sync.RWMutex`     | no       |

**Bad**: "The code has some error handling issues. I rewrote it and fixed everything."

**Good**: "31 findings: 27 fixed with tests, 3 deferred (F12, F19, F30: need your decision), 1 disproved. `pkg/legacy` was not read."

**Fix plus conversion**

```go
// before: F01, body leaks on failure
func (c *Client) GetUser(ctx context.Context, id string) (*User, error) {
    res, err := c.do(ctx, "/users/"+id)
    if err != nil {
        return nil, err
    }
    if res.StatusCode != http.StatusOK {
        return nil, ErrRequest
    }
    defer res.Body.Close()
    return decodeUser(res.Body)
}

// after
func (c *Client) GetUser(ctx context.Context, id string) (*User, *replify.R) {
    res, r := c.do(ctx, "/users/"+url.PathEscape(id)) // F02: unescaped id
    if r.IsError() {
        return nil, r
    }
    defer res.Body.Close() // F01
    if res.StatusCode != http.StatusOK {
        return nil, replify.New().WithStatusCode(res.StatusCode).WithErrorAck(fmt.Errorf("users: get user %q: remote returned status %d: %w: %w", id, res.StatusCode, ErrRequest, ErrRemote)).WithMessage("The user could not be retrieved. Please try again later.").ReplyPtr()
    }
    var u User
    if err := json.NewDecoder(res.Body).Decode(&u); err != nil {
        return nil, replify.New().BadGateway().WithErrorAck(fmt.Errorf("users: decode user %q: %w: %w", id, ErrDecode, err)).
            WithMessage("The user service returned an unreadable response.").ReplyPtr()
    }
    return &u, replify.WrapOk("The user was retrieved successfully.", &u).ReplyPtr()
}
```

**Messages and errors**

```go
// Bad: technical text shown to people, no context for developers
replify.New().NotFound().WithErrorAck(errors.New("error")).WithMessage(err.Error()).ReplyPtr()

// Good: a sentence for people, a diagnosis for developers
replify.New().NotFound().
    WithErrorAck(fmt.Errorf("users: get user %q: %w: %w", id, ErrNotFound, err)).
    WithMessage("No user was found with this ID.").
    ReplyPtr()
```

**Scope handling**

- **Prompt**: "Audit and rewrite only the `auth` package."
- **Good**: Researches and rewrites `auth`; reports problems seen elsewhere as notes and lists callers that would break.
- **Bad**: Rewrites the whole module.

## Checklist (verifiable, copy-pasteable)

- [ ] Scope stated; baseline recorded; unread files listed.
- [ ] Findings register has severity and evidence for each entry.
- [ ] Dependency table and lost error behaviors presented; plan approved before edits.
- [ ] Each fixed finding has a test that failed before and passes now.
- [ ] No behavior change without a finding ID.
- [ ] Dependency proof prints only this module and replify (plus approved exceptions); `go mod tidy` run.
- [ ] Every converted function returns one non-nil `*replify.R`, last, with no `error` beside it.
- [ ] Every message is a clear, human-readable sentence; every error names operation, subject and cause, with no secrets.
- [ ] Tests assert that `r.Cause().Error()` keeps the context; public boundaries send no error text.
- [ ] No envelope helper files; no `*replify.R` returned as `error`.
- [ ] Examples, docs, migration guide and changelog updated.
- [ ] `gofmt -l`, `go build ./...`, `go vet ./...`, `go test -race ./...` pass.
- [ ] Every finding closed as fixed, deferred or disproved, with counts.

## Common Pitfalls

- Editing while still researching, so the plan describes code that already changed.
- Reporting style preferences as defects, or guesses as confirmed.
- Rewriting from scratch and silently losing edge-case behavior that no test covered.
- Replacing a mature dependency with a subtly wrong homemade one.
- Missing dependencies hidden in tests, examples or nested modules.
- `return r` where `error` is expected: a success envelope is a non-nil error.
- Assuming `errors.As` still finds a wrapping error type through `r.Cause()`.
- `AppendError(cause, "context")`: the context never reaches `r.Cause()`.
- Writing a server's envelope straight to clients and exposing hostnames or queries in `issue.message`.
- Editing before the `/vN` decision, then redoing every import path.

## References (official docs, standards)

- [replify repository and README](https://github.com/polarixa/replify)
- [replify on pkg.go.dev](https://pkg.go.dev/github.com/polarixa/replify)
- [Go Modules: major version suffixes](https://go.dev/ref/mod#major-version-suffixes)
- [Go blog: Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Go data race detector](https://go.dev/doc/articles/race_detector)
