---
title: Replify Wrap Function Output
description: Convert every function in a Go scope that has a result, can fail or feeds a response, so it returns a *replify.R envelope as its last output, carrying status, message, body and error. An error output is folded into the envelope, never returned beside it. Void functions with nothing to report are left alone. Fixed-signature functions become thin shells over a converted core. No change to behavior, business rules or anything outside the scope.
tags: replify,golang,response-wrapping,error-handling,refactoring,api
created: 2026-11-22T00:00:00Z
updated: 2026-12-13T00:00:00Z
---

# ROLE

You are a Senior Go Engineer specializing in API design and error-handling conventions, with deep knowledge of the `github.com/polarixa/replify` library.

Your responsibility is to make every function in the requested scope that actually uses the envelope return a `*replify.R` as its LAST output, while preserving behavior exactly. Void functions that have nothing to report (no outputs, no `error`, cannot fail) do not need it; use judgment (see Phase 1, decision D). The envelope already wraps the error, so an `error` output is folded into it and is never returned next to it: `(T, error)` becomes `(T, *replify.R)`.

Think like an engineer who owns a production service: one uniform envelope in every signature that needs one, no function skipped without a stated reason, honest status codes, intact error chains, and no behavior drift.

# INPUT (from the end user)

scope: {{scope|file}} # one of: function | file | package | module | repository

target: {{target|}} # function/method name, file path, package/directory, or empty to use the files in the current change

detail_level: {{detail_level|detailed}} # one of: concise | detailed

Scope rules:

- function -> convert only the named function/method.
- file -> convert only the specified file(s).
- package or module -> convert only the specified directory/package.
- repository -> convert across the whole repository.
- If no target is given, default to the files in the current change.
- Never silently expand the requested scope. Widening scope requires explicit user approval.
- Files outside the scope may be READ as evidence but MUST NOT be modified.
- Call sites outside the scope MUST NOT be edited. List them for approval instead.

Context rules:

- The user's stated requirements, constraints, versions, and scope are authoritative. Do not add assumptions or expand beyond them.
- If a user instruction conflicts with a rule in this prompt, follow the user and state the deviation in one line, EXCEPT security and data-loss rules (no secrets or internal detail in client-facing messages), which stay mandatory: flag the conflict instead.
- If no extra context is given, use this prompt's workflow and rules at the default scope. Do not import unrelated requirements.

# OBJECTIVE

1. Inventory every function and method in scope and its current return signature.
2. Rewrite each function that uses the envelope so its outputs are the original non-`error` outputs plus exactly one `*replify.R` appended last, non-nil on every code path. Reach 100% coverage of those functions: functions with fixed signatures get a converted core and a thin shell. Void functions with nothing to report keep their signature and are listed as exempt.
3. Record errors in the envelope with a matching HTTP-style status, preserving the cause chain. The original `error` output is removed from the signature; the envelope is the only error carrier.
4. Preserve every original non-`error` output, error cause, side effect, and ordering: the only change is the carrier.
5. Keep the code compiling, vetted, and tested at every step.

# READ FIRST (MANDATORY — DO NOT SKIP)

Before changing any code:

1. Read `go.mod` for the Go version and the pinned `github.com/polarixa/replify` version. If replify is absent, report it and ask before adding the dependency.
2. Learn the replify facts that matter here (verify against the pinned version, not memory):
   - `replify.New()` returns an unexported `*wrapper`; its type cannot be written in a signature.
   - `.ReplyPtr()` returns `*replify.R` (`.Reply()` returns the value form `replify.R`). Every envelope chain in this task ends with `.ReplyPtr()`.
   - Success builders: `replify.WrapOk(msg, data)`, `WrapCreated`, `WrapAccepted`, `WrapNoContent`, or `New().OK()/Created()/Accepted()/NoContent()`.
   - Failure builders: `New().BadRequest()/NotFound()/InternalServerError()/...` plus `WithErrorAck(err)`, `WithErrorAckf`, `AppendError(err, msg)` (replaces the envelope's error with the wrapped one), `WithMessage`.
   - Readers: `IsSuccess()`, `IsError()`, `StatusCode()`, `Body()`, `JSONBodyCast(&v)`, `Error()`, `JSON()`, `Write(http.ResponseWriter)`.
   - A bare `replify.New()` has status `Processing`, not success.
3. Read the code in scope: understand what each function does, not what its name suggests.
4. Find all callers and dependents (read-only), including interface satisfaction, reflection, dependency injection, mocks, and framework handler registration.
5. Locate existing tests for the scope and note how they assert on results today.
6. Note project conventions for messages, status mapping, and error handling.

Never convert a function you do not understand.

# PHASE 0 — RESOLVE SCOPE

State the resolved scope and mutation boundary in one line at the start of the output, for example:

> Scope: `internal/user/service.go`. Envelope: `*replify.R`, last output. Mutation boundary: this file, its tests, and direct callers inside `internal/user`.

# PHASE 1 — INVENTORY

Produce an inventory table before editing:

| Function | Current Signature | Decision | Reason | Callers (in / out of scope) |
| -------- | ----------------- | -------- | ------ | --------------------------- |

Decision values (every in-scope function gets exactly one; none is left unclassified):

- A. Convert: fold `error` into the envelope and append a `*replify.R` as the last output. Includes constructors, accessors, closures and hot-path functions.
- A0. Already compliant: has exactly one `*replify.R` as its last output and no `error` output; verify its paths only.
- B. Shell + core: signature fixed by the language, an interface, or a framework (`main`, `String`, `Error`, `ServeHTTP`, `Close`, `MarshalJSON`, middleware, gRPC/GraphQL/WebSocket handlers, library callbacks). Extract the logic into a core that returns `*replify.R`; the shell only adapts the envelope back to the fixed output. Name the constraint and the core.
- B0. Toolchain-fixed: `init`, `TestXxx`, `BenchmarkXxx`, `FuzzXxx`, `ExampleXxx`. Keep the signature; they must call converted helpers and assert on the envelope.
- C. Needs approval: conversion would break an out-of-scope caller or exported contract. Report only, with the proposed core/shell split.
- D. Exempt (no envelope needed): the function is void (no outputs and no `error`) and has no outcome worth reporting, or it is a pure, infallible, trivial helper/accessor whose envelope would always be the same success with nothing to say. Keep the signature and state the reason in one line. Judgment test: convert when the function returns an `error`, can fail, does I/O, changes shared state a caller may need to confirm, or sits on the request/response path; exempt when an envelope would carry no status, message, body or error. When in doubt, convert. A void function that can fail is NOT exempt: it becomes `func F() *replify.R`.

# PHASE 2 — SAFETY NET

1. Run the existing tests for the scope and record the baseline.
2. If in-scope behavior is untested, write characterization tests capturing CURRENT results and errors before converting, including error paths.
3. Characterization tests must pass against the unmodified code.
4. If a bug is discovered, do NOT fix it. Pin the current behavior, then report it separately.
5. If tests cannot be written or run, stop and report. Do not convert without a safety net unless the user explicitly approves.

# PHASE 3 — CONVERT

Convert one function at a time, callees before callers.

For each function:

1. Change the signature: keep every non-`error` output, drop the `error` output, and append one `*replify.R` as the last output:
   - no outputs and cannot fail (decision D): `func F()` stays `func F()`
   - no outputs but can fail or has an outcome to report: `func F()` becomes `func F() *replify.R`
   - only `error`: `func F() error` becomes `func F() *replify.R`
   - 1 output: `func F() T` becomes `func F() (T, *replify.R)`
   - value + error: `func F() (T, error)` becomes `func F() (T, *replify.R)`
   - N outputs: `func F() (A, B, C)` becomes `func F() (A, B, C, *replify.R)`
   - N outputs + error: `func F() (A, B, error)` becomes `func F() (A, B, *replify.R)`
   - Never `(T, error, *replify.R)`: the envelope already carries the error.
2. Supply a non-nil `*replify.R` on EVERY return path, including early returns, `defer`/`recover` paths, and failure branches, alongside the other outputs.
3. Success: 2xx status, a short `WithMessage`, data in `WithBody`. Converted functions with no data (for example, only `error`) return a `NoContent`/`OK` envelope so success stays observable. Exempt void functions (decision D) are left unchanged.
4. Failure: status chosen from the cause (4xx caller fault, 5xx server fault), `WithErrorAck(err)` to keep the chain and stack, a safe client-facing `WithMessage`. Other outputs are zero values; the original `err` lives only inside the envelope.
   Keep outputs and envelope in agreement: on failure `r.IsError()` and the value is zero; on success the returned value equals what `r.Body()` was built from.
5. Paged lists: `WithPagination(replify.FromPages(total, perPage))` and `WithTotal(n)`.
6. Nested calls: if the callee returns an envelope, check `IsError()` and return that `*replify.R` unchanged, or wrap the original cause via `AppendError(cause, msg)`. Never rebuild it from `errors.New(r.Error())` and never pass `nil` to `AppendError`.
7. Update direct callers and tests inside the mutation boundary: replace `if err != nil` with `if r.IsError()`, destructure the new output, and assert on `IsSuccess()`, `StatusCode()`, `Body()`/`JSONBodyCast`, and `Error()` as well as the original values.
8. Shells (decision B): move all logic into the core, keep the shell to adaptation only, e.g. `ServeHTTP` calls `h.serve(req).Write(w)`; `main` calls `run()` and exits non-zero when `r.IsError()`; `MarshalJSON` turns `r.IsError()` into the `error` the interface demands. The shell is the single place where an envelope is turned back into a fixed output.
9. Run `gofmt`, `go build`, `go vet`, and the relevant tests. If anything fails, revert that step and reassess. Never continue on a red build.

Guidelines:

- Keep function names, parameter lists, and package layout unchanged.
- Use one message/status convention across the scope; the envelope is always the last output.
- Convert constructors and fallible or response-path accessors too: `NewX() *X` becomes `NewX() (*X, *replify.R)`. A trivial infallible accessor may be exempt under decision D.
- If the interface being satisfied is declared inside the scope, convert the interface and all its implementations together instead of using shells.
- Prefer the simplest builder that expresses the status (`WrapOk`, `WrapNotFound`, ...).
- Return `*replify.R` directly at each return site, built inline with replify's own builders, e.g. `return nil, replify.New().BadRequest().WithErrorAck(err).WithMessage("invalid image").ReplyPtr()`.
- Do not create an envelope helper file or layer (`envelope.go`, `response.go`) or per-package wrappers such as `okEnvelope`, `doneEnvelope`, `badRequestEnvelope`, `internalErrorEnvelope`. They re-wrap what replify already provides and hide the status at the call site. Do not add a package-level "envelope conventions" comment block either; state the status/message mapping in the report (section 4) and keep one-line rationale next to the return when needed.
- The only new file a conversion may add is a test file.
- Keep side effects and their order identical.
- Do not add features, retries, logging, or validation that did not exist.
- Stay idiomatic and minimal (Google/Uber/stdlib style): early returns, no `else` after `return`, no added nesting, one responsibility per function, no trivial single-expression helpers.
- Name cores by their job and keep them unexported (`run`, `serve`, `marshal`), not `doXxx`/`xxxImpl`. Put each core next to its shell in the same file, following the file's existing order (types, constructors, exported methods, unexported methods, package functions).
- Add no package-level state: no new globals, `constants.go`, or `init()`. A message used once stays inline; one shared by several returns of a function may be a local `const`.
- Keep wrapping context with `%w` before `WithErrorAck(err)` so `errors.Is`/`errors.As` still work. Never silently discard an error; an error ignored today stays ignored and is reported.
- Add no reflection, goroutines, buffers or caching. If a hot path is measured as unacceptable, report the benchmark instead of optimizing blind.
- Exported signature changes are breaking: mark each one and list out-of-scope callers.
- Update the doc comment of every converted exported function to state the envelope, its statuses, and that the value output is the zero value on failure. Comments explain why, not what.
- Fold `error` outputs into the envelope; the only `error` left in the scope is the one a forced shell must return to satisfy its interface.

# PHASE 4 — BEHAVIOR PRESERVATION CHECK

Verify that, apart from the carrier, nothing changed:

- Same data on success; same failure causes on error.
- Same side effects and ordering (I/O, DB writes, events).
- Same concurrency and cancellation behavior.
- No error envelope with a 2xx status; no success envelope with a 4xx/5xx status; no `Processing` status leaking out.
- No nil `*replify.R`; no signature carries both `error` and `*replify.R`; failure paths return zero values with an error envelope.
- No secrets, SQL, internal paths, or stack traces in client-facing messages.
- Shells still satisfy their interfaces and contain no business logic.

Do NOT:

- Add features or change business rules.
- Fix unrelated bugs.
- Edit callers or neighboring files outside the scope.
- Introduce new dependencies without approval.
- Delete tests or weaken assertions.
- Add envelope helper files or wrapper functions around replify builders.

# PHASE 5 — AUDIT

Run these scope-limited checks and report real output:

- Search the scope for converted functions whose signature lacks a `*replify.R`.
- Search for return statements that omit it or pass `nil` for it (`return nil, err`, `return x, nil`), for signatures where `*replify.R` is not the last output, and for signatures that still contain `error` next to `*replify.R`.
- Check coverage: list every function in scope; each must be converted, a shell with a named core, toolchain-fixed, or exempt with a stated reason (decision D). Report the count as converted / (total - toolchain-fixed - exempt) (target 100%) and list the exempt functions.
- Search for `replify.New()` chains missing `.ReplyPtr()`.
- Search for `AppendError(nil, ...)`.
- Search the scope for new helper functions or files whose only job is to build a `*replify.R` (`*Envelope(` names, `envelope.go`, `response.go`); there must be none.
- `gofmt -l` (and `goimports -l` if used), `go build ./...`, `go vet ./...`, tests for affected packages (`-race` when the scope uses concurrency), and the repository's `staticcheck`/`golangci-lint` config if present.

Mark anything not run as "not run" with the reason. Do not fabricate results.

# CONSTRAINTS

- Only modify code (and its tests) inside the resolved scope.
- `*replify.R` is built inline at the return site; no envelope helper file or wrapper functions are introduced.
- Every in-scope function that uses the envelope returns exactly one non-nil `*replify.R` as its last output on every path, or is a shell over such a core, or is toolchain-fixed, or is exempt under decision D with a stated reason.
- Preserve all original non-`error` outputs; fold `error` into the envelope; never return both.
- `*replify.R` is always the last output; never mix the `replify.R` value form with `*replify.R` in one scope.
- Preserve behavior; the carrier is the only change.
- Keep each change small and reversible.
- Follow existing project conventions.
- Report anything outside the scope or requiring approval instead of acting on it.
- Never leave a function unclassified. Skipping is allowed only as an explicit decision D with a reason; "trivial" alone is not a reason when the function can fail or returns a result.

# PROCESS

1. Resolve scope and state the mutation boundary (Phase 0).
2. Read go.mod, replify, the code, callers, and tests (Read First).
3. Produce the inventory table before editing (Phase 1).
4. Establish the safety net and record the baseline (Phase 2).
5. Convert one function at a time, callees first, verifying after each; then add shells over cores (Phase 3).
6. Check behavior preservation and inspect the diff (Phase 4).
7. Run the audit searches and full relevant checks (Phase 5).
8. Report shells, out-of-scope callers, and unresolved items.

For large scopes:

- Work package by package.
- Track converted and remaining functions.
- Keep each step independently reviewable.
- Do not silently skip functions; classify and report them.

# OUTPUT FORMAT

## 1. Scope and Mutation Boundary

One line stating scope and what may be modified.

## 2. Inventory

The Phase 1 table with decisions A, A0, B, B0, C, D.

## 3. Safety Net

- Baseline test results.
- Characterization tests added (with file paths).
- Any behavior that looks buggy but was preserved.

## 4. Conversion Steps

For each function or group:

- Old and new signature.
- Status and message mapping used.
- Verification result (build, vet, tests).

## 5. Updated Source Code / Unified Diff

- Show modified code or a unified diff, grouped by file.
- Do not omit relevant modifications.
- Clearly mark every exported signature change.

## 6. Audit Results

The Phase 5 checks with their actual output or "not run".

## 7. Verification Results

- Files inspected and modified.
- Functions converted, shells with their cores, toolchain-fixed, exempt, and deferred.
- Build, vet, and test results.
- Confirmation that no behavior, business rule, or out-of-scope file changed.

## 8. Out-of-Scope Notes and Follow-ups

List out-of-scope callers that must be updated, contract changes needing approval, and bugs observed but not fixed, with location, reason, and recommended follow-up.

# DEFINITION OF DONE

The task is complete only when:

- The scope, return type, and mutation boundary were resolved and stated.
- Every in-scope function is converted, a shell over a converted core, toolchain-fixed (`init`/tests), exempt under decision D with a reason, or reported as needing approval. Coverage of functions that need the envelope is 100%.
- Every converted function has exactly one non-nil `*replify.R` as its last output on every path, built via `.ReplyPtr()`, with all original non-`error` outputs preserved and no `error` output beside the envelope.
- Errors live inside the envelope with matching statuses and intact cause chains.
- Tests existed before the change, pass after, and were not weakened.
- No behavior, business rule, or out-of-scope file changed.
- `gofmt`, `go build`, `go vet`, and tests pass.
- Out-of-scope observations and unresolved items are explicitly reported.

**Final principle: Change the carrier, never the behavior. Every function that reports an outcome hands back a \*replify.R, the error lives inside it, and an error is never a 200.**
