# Changelog

All notable changes to this skills repository will be documented in this file.

## [2.0.12] - 2026-12-24

### Added

- `replify-library-migration` skill (category `ecosystem-replify`): take an
  existing Go library, SDK or project to its next release in three stages.
  Research is read-only and records every defect and ad-hoc case in a findings
  register with severity, `file:line` and confirmed or suspected evidence. The
  plan stops for approval. The rewrite then fixes the approved findings with
  tests, returns `*replify.R` as the result carrier and depends only on the Go
  standard library and `replify`, asking first where no safe replacement exists
  (database drivers, gRPC, cloud SDKs, cryptography and similar). It covers
  release versioning (`/vN` for `v1+`), the public error contract, a consumer
  migration guide and a changelog entry. Every envelope carries a
  human-readable message for users and a technical Go error for developers;
  error context is kept visible through `r.Cause()`, and public HTTP or RPC
  boundaries send only status and message. Brings the repository to 66 skills.
- `prompts/replify-library-migration.md`, matching the skill, with `scope`,
  `target`, `release` (`ask`/`break-in-place`/`new-major`), `output` and
  `detail_level` inputs.

### Changed

- `replify-response-wrapping` skill and prompt: void functions with nothing to
  report, and pure infallible helpers whose envelope would always be the same
  empty success, now keep their signatures. Each one is listed in the inventory
  with a reason (decision `D` in the prompt) and excluded from the 100%
  coverage target. A void function that can fail is still converted.
- `README.md`: added the `replify-library-migration` row to the skills table
  with its tags.
- `scripts/skill-tags.txt`: registered the tags of
  `replify-library-migration`.

## [2.0.11] - 2026-12-13

### Added

- `golang-engineering-standards` skill (category `language-specific`): write,
  review and refactor production Go libraries, SDKs and services to
  Senior/Staff standards, following Google, Uber, the standard library and
  mature open-source projects. It fixes a priority order (correctness, clarity,
  simplicity, concision, maintainability, performance, consistency) and rules
  for function design, naming, declaration ordering, package and public-API
  design, error handling, evidence-based performance, concurrency, testing and
  tooling, closing with a final quality gate. Review mode is analysis-only and
  reports findings by severity with `file:line`. Brings the repository to 65
  skills.
- `prompts/golang-engineering-standards.md`, matching the skill, with `target`,
  `mode` (`implement`/`review`/`refactor`) and `scope`
  (`function`/`file`/`package`/`module`) inputs, a mandatory read-first step
  and the same verification commands.

### Changed

- `replify-response-wrapping`: the envelope is now the only error carrier.
  `error` is folded into `*replify.R`, so `(T, error)` becomes `(T, *replify.R)`
  and a signature never returns both. Coverage is 100%: functions with a fixed
  signature are no longer skipped but become a thin forced shell over a
  converted unexported core (`run`, `serve`, `marshal`), replacing the previous
  "allowed exceptions" list. Envelope helper files and per-package builders
  (`envelope.go`, `okEnvelope`, `badRequestEnvelope`, ...) are forbidden; each
  return site builds or propagates the envelope with replify's own builders. A
  new "Go Conventions for Converted Code" section keeps the conversion
  idiomatic: early returns, no added nesting or package-level state, `%w`
  wrapping before `WithErrorAck` so `errors.Is`/`errors.As` keep working, no
  reflection/goroutines/buffers, doc comments stating the envelope and the
  zero value on failure, and `gofmt`/`goimports`, `go vet`, `go test -race` and
  the project lint config as verification.
- `prompts/replify-wrap-function-output.md` renamed to
  `prompts/replify-response-wrapping.md` and rewritten to match the skill. The
  `exceptions` input (`standard`/`strict`) is gone, and the decision table now
  covers `Convert`, `Already compliant`, `Shell + core`, `Toolchain-fixed` and
  `Needs approval`; PHASE 3 folds the error into the envelope and PHASE 4
  checks `goimports`, `-race` and `staticcheck`/`golangci-lint`.
- `README.md`: added the `golang-engineering-standards` row to the skills table
  with its tags.
- `scripts/skill-tags.txt`: registered the tags of
  `golang-engineering-standards`.

## [2.0.10] - 2026-11-23

### Added

- Four new skills, bringing the total from 60 to 64:
  - `replify-response-wrapping` (category `ecosystem-replify`): make every Go
    function in scope return a `*replify.R` envelope as its last output —
    whatever the number of existing outputs — carrying status, message, body,
    error chain and optional pagination metadata. Original outputs are kept,
    every return path is wrapped (void functions included), call sites and tests
    are updated, envelopes from callees are propagated instead of rebuilt, and
    the result is proven with `gofmt`, `go build`, `go vet` and `go test`.
    Signatures fixed by the language or framework, gRPC/GraphQL/WebSocket
    handlers and measured hot paths are reported, not changed.
  - `documentation-topic-organizer` (category `documentation`): reorganize a
    folder, project or explicit file list into topic groups derived from file
    content rather than filenames, giving every group and file a clear, short,
    technical name. Analysis and proposal are read-only; files move only after
    explicit approval, and content is preserved byte-for-byte except for
    references broken by the move. `include: docs|all` selects Markdown-only or
    every file type, pinned paths (root manifests, tooling folders, build-bound
    source and test paths) are protected, and reference checks cover links,
    imports, includes, assets and anchors.
  - `ci-cd-makefile-generator` (category `ci-cd`): create a `Makefile` when none
    exists, or update the existing one, so every command a developer or CI job
    runs is reachable through a target and every recipe line has an explanatory
    comment. The repository's current Makefile is the template; otherwise a
    standard GNU make 3.81 layout is used. Targets are validated with `make -n`
    and `make help`, and commands deliberately left out are reported.
  - `code-quality-function-renamer` (category `code-quality`): rename functions
    and methods to the idiomatic convention of their language after reading the
    full body, so the new name describes what the code actually does. Candidates
    are checked against the project's own linter/style config and validated as
    clear, short, meaningful and professional; all references — call sites,
    tests, docs, interface and mock implementations, reflection or string
    usages — are updated and verified with build, type-check, lint and tests.
    Public or exported renames are treated as breaking.
- Four matching prompts: `prompts/replify-wrap-function-output.md`,
  `prompts/organize-markdown-by-topic.md`, `prompts/makefile-generator.md` and
  `prompts/rename-function-by-convention.md`, each with `title`, `description`
  and `tags` frontmatter.
- `make new-prompt` scaffolds a prompt with the required frontmatter and section
  skeleton; `make list-skills` and `make list-prompts` list the repository
  contents.

### Changed

- `Makefile`: every recipe line is now documented by a comment on its own
  column-0 line, so comments are never echoed by make and never break
  backslash-continued shell blocks. New targets: `validate-prompts` (requires
  `title`, `description` and `tags` on every `prompts/*.md`), `check` (runs
  `validate`, `validate-prompts` and `test`) and `install`, `uninstall`,
  `upgrade`, `sync-claude` and `sync-opencode` wrappers that forward options via
  `ARGS="..."`. `test` still syntax-checks every shell script and dry-runs the
  installer.
- `README.md`: regenerated the skills table for all 64 skills, adding the four
  new entries with their tags.
- `scripts/skill-tags.txt`: registered `documentation-topic-organizer` and
  `replify-response-wrapping`.

## [2.0.9] - 2026-11-22

### Added

- Two new skills, bringing the total from 58 to 60:
  - `golang-examples-writer` (category `language-specific`): generate a compiling,
    runnable `examples/` folder for a Go library, CLI or service — one program per
    usage case, written against the public API only. It builds the case inventory
    from exported symbols, endpoint routes, options and documented error paths,
    keeps examples inside the project module, and requires `gofmt`,
    `go build ./examples/...`, `go vet ./examples/...` and an actual run of every
    example before documenting its output. Writes are confined to the examples
    directory: bugs or missing exported APIs found on the way are reported, never
    fixed.
  - `code-quality-bug-detection` (category `code-quality`): read-only correctness
    audit for a repository, module, file, class or function. It establishes
    intended behaviour from docs and tests, hunts boundary, nil-handling,
    error-handling, concurrency, resource, lifecycle, logic, parsing,
    API-contract and platform defects, and requires each finding to be traced to a
    concrete trigger with separate severity and confidence. Source code is never
    modified or fixed.
- `prompts/code-bug-detection.md`: phased audit prompt with a findings table and
  explicit evidence, coverage and limitation rules, matching the new
  `code-quality-bug-detection` skill.
- `prompts/code-quality-refactoring.md`: scoped refactoring prompt for removing
  code smells and applying SOLID principles without changing external behaviour,
  public contracts or adding features.

### Changed

- Registered `golang-examples-writer` in `scripts/skill-tags.txt` and regenerated
  the `README.md` skills table, so the new skill is listed with its tags and
  `make validate` now covers all 60 skills.

## [2.0.4] - 2026-10-21

### Added

- Five new skills, bringing the total from 48 to 53:
  - `code-quality-codebase-analyst` (category `code-quality`): map a codebase's
    structure, trace execution paths, verify how a feature actually behaves and
    surface technical risks.
  - `design-concept-explainer` (category `design`): explain complex concepts,
    system design patterns and algorithms clearly, accurately and practically.
  - `documentation-changelog-writer` (category `documentation`): draft, update
    and review `CHANGELOG.md` files from verified Git history.
  - `research-analyst` (category `research` — a new category): verify
    technical claims, evaluate sources and synthesize evidence-backed reports.
  - `system-design-reviewer` (category `design`): review an architecture
    against functional and non-functional requirements, constraints and
    operational realities.
- `metadata.tags` frontmatter field on every skill: 3-8 lowercase kebab-case
  tags stored as one comma-separated string, because the Agent Skills standard
  treats `metadata` values as strings and a YAML list would be rejected by some
  tools. Tags make skills greppable, e.g. `grep -l "owasp" skills/*/SKILL.md`.
- `scripts/skill-tags.txt`: the tag data source, one `slug: tag, tag, ...` line
  per skill.
- `scripts/add-tags.sh`: inserts or refreshes `metadata.tags` in each
  `SKILL.md` frontmatter. Idempotent, and only the frontmatter is touched;
  `--force` overwrites existing tags and `--dry-run` shows the planned changes.
- `scripts/validate-tags.sh`: quality gate used by `make validate` — requires
  `metadata.tags` on every skill, 3-8 tags each, all lowercase kebab-case and
  free of duplicates.
- `scripts/skills-table.sh`: regenerates the "Available Skills" table in
  `README.md` (Category | Skill | Tags) from the frontmatter, between the
  `<!-- skills-table:start -->` and `<!-- skills-table:end -->` markers, so the
  README can no longer drift from the real skill set.

### Changed

- `Makefile`: `make validate` now also runs `validate-tags`, so a skill without
  `metadata.tags` fails the build. New targets `make validate-tags`,
  `make tags` (bulk-apply `scripts/skill-tags.txt`) and `make skills-table`
  (regenerate the README table). `make test` additionally syntax-checks the
  three new scripts.
- `templates/SKILL.template.md`: the scaffold now emits `metadata.category` and
  `metadata.tags` alongside `name` and `description`.
- `CONTRIBUTING.md`: `metadata.tags` is now a required frontmatter field
  (3-8 lowercase kebab-case tags, reusing existing tags from
  `scripts/skill-tags.txt` where possible), and contributors are told to run
  `make skills-table` rather than edit the README table by hand.
- `README.md`: the "Available Skills" table is now generated and lists each
  skill's tags, and the new `research` category and the tag tooling are
  documented.

## [2.0.3] - 2026-10-20

### Added

- `sync_claude.sh` and `sync_opencode.sh`: one command that makes a tool's
  skills directory mirror the repository exactly. They pull the latest content,
  install skills that are new upstream, refresh the ones already installed
  (preserving the symlink/copy mode each was installed with), and remove
  skills that were deleted upstream together with dangling links into the
  tool's own clone. `--no-prune` keeps upstream-deleted skills, and `--tool` is
  fixed to the script's tool. Both work even if `install.sh` was never run.
- `skills/python-pydoc-engineer/SKILL.md`: new skill in the
  `language-specific` category covering PEP 257 docstrings, the Google, NumPy
  and Sphinx styles, doctests and API documentation.

### Changed

- **Breaking: `upgrade.sh` now installs skills that are new upstream.** Until
  2.0.2 an upgrade only re-linked the skills already recorded in the manifest;
  from 2.0.3 it also installs skills added upstream since your last install,
  into the tool/scope roots you already use. A directory this tool did not
  create is never overwritten. Pass `--no-new` to restore the previous
  refresh-only behaviour.
- **Breaking: `uninstall.sh` now removes leftover symlinks by default.** In
  addition to the manifest-tracked entries it sweeps up symlinks that point
  into this tool's own source clone but have lost their manifest row (for
  example the same skill installed into two projects). Folders this tool did
  not create are still never touched. Pass `--no-sweep` to keep the previous
  manifest-only behaviour.
- `uninstall.sh --purge` now also deletes the managed cache clone
  (`~/.local/share/pnguyen215-skills/repo`) in addition to the state directory
  that holds the manifest and the backups.
- `upgrade.sh` re-links each skill using the mode it was originally installed
  with, so a copy-mode install stays a copy-mode install instead of being
  silently converted to a symlink.
- The source-refresh logic (`is_shallow_clone`, `sync_git_clone`,
  `refresh_source`, `refresh_by_download`) moved from `upgrade.sh` into
  `scripts/lib.sh` so that all five scripts share it, and gained
  `refresh_managed_clone`: the managed cache clone is now refreshed on every
  `resolve_source_dir()` call, so a reinstall after an uninstall never reuses
  stale cached content. The managed clone is also `git clean`ed, so a skill
  deleted upstream really disappears from it.
- `README.md` restructured into collapsible `<details>` sections so the
  install, usage and API reference are scannable, with the skill index still
  grouped by `metadata.category`.

### Fixed

- A download-based refresh failed because the destination directory already
  existed, while `fetch_source_into` requires it not to. The directory is now
  removed first.
- The added/removed skill report produced during a refresh was filtered by
  `--skills`, so skills outside the filter were not reported. The filter is
  now cleared for that comparison.

## [2.0.2] - 2026-10-20

### Added

- Three new skills, bringing the total from 44 to 47:
  - `documentation-collapsible-readme` (category `documentation`): refactor a
    long or messy `README.md` into a scannable `<details>`/`<summary>`
    structure for experienced engineers.
  - `golang-godoc-engineer` (category `language-specific`): generate, audit and
    validate idiomatic GoDoc, including executable examples and `pkg.go.dev`
    readiness.
  - `java-javadoc-engineer` (category `language-specific`): generate, audit and
    validate production-grade JavaDoc for Java projects.

### Changed

- The tool-managed cache clone is now treated as a disposable cache rather than
  a git working copy. Because that clone is shallow (`--depth 1`), it is
  synced with a forced checkout instead of a merge, and if the in-place update
  fails for any reason a fresh copy is downloaded and swapped in at the same
  path, so existing symlinks stay valid.
- A clone you manage yourself (a full, non-shallow clone) is still never
  rewritten: it only receives a plain fast-forward and is never deleted. When
  it cannot be fast-forwarded, `upgrade.sh` now stops and tells you to resolve
  it manually instead of failing mid-way.
- When the source is re-downloaded, `upgrade.sh` now reports which skill slugs
  were added and which were removed compared with the previous copy.

### Fixed

- `upgrade.sh` failed with `refusing to merge unrelated histories` after the
  upstream branch had been force-pushed, because it merged the fetched ref into
  the shallow managed clone. The managed clone is now updated with a forced
  checkout, which cannot hit that error.

## [2.0.1] - 2026-10-20

### Added

- Remote (piped) execution is now supported by `install.sh`, `uninstall.sh` and
  `upgrade.sh`: `curl -fsSL <url>/install.sh | bash -s -- [options]`. When the
  script is read from STDIN there is no `BASH_SOURCE[0]` and no local
  `scripts/lib.sh`, so only `lib.sh` is downloaded into a throw-away temp
  directory; the skill content itself still comes from the persistent cache
  clone, so nothing installed ever points at the temp directory. The repo, ref
  and lib URL can be overridden with `AGENT_SKILLS_REPO`, `AGENT_SKILLS_REF`
  and `AGENT_SKILLS_LIB_URL`.
- `docs/maintainer-release-commands.sh` is now a runnable script
  (`docs/maintainer-release-commands.sh [branch] ["commit message"]`) that
  creates a branch, commits and pushes from the repository root, instead of a
  snippet to copy and edit by hand.

### Changed

- `upgrade.sh` fetches with an explicit refspec
  (`+refs/heads/<ref>:refs/remotes/origin/<ref>`) so that `origin/<ref>`
  exists in the shallow single-branch clone it manages, and falls back to
  fetching `refs/tags/<ref>` when the requested ref is a tag.
- `scripts/lib.sh` downloads release tarballs into a temporary directory
  instead of using a `mktemp` filename suffix, which BSD/macOS `mktemp`
  rejects.

### Fixed

- The remote one-liner documented in the README (`curl ... | bash -s -- --yes`)
  failed on every script with `BASH_SOURCE[0]: unbound variable`, so the
  advertised one-command install did not work. Piped execution now works for
  `install.sh`, `uninstall.sh` and `upgrade.sh`.
- `install.sh` used `mapfile`, which needs bash 4 and therefore failed on the
  bash 3.2 that ships with macOS. It now uses a portable `read` loop.
- The confirmation prompt refused to run when stdin was a pipe even though a
  terminal was available. It now reads from `/dev/tty` in that case, so
  `curl | bash` can still ask before overwriting anything.
- Arguments placed after `--` were silently dropped by the shared argument
  parser. They are now passed through to the script.

## [2.0.0] - 2026-10-20

### Added

- `install.sh`, `uninstall.sh`, `upgrade.sh`, and shared `scripts/lib.sh`: a safe,
  no-sudo, cross-platform (Linux/macOS/Windows via Git Bash/MSYS2/WSL) installer for
  Claude Code and OpenCode, supporting personal and project scopes, symlink-or-copy
  placement, dry-run, a removal-safe manifest, and automatic backups of pre-existing
  conflicting skills. See `README.md` for usage.
- `LICENSE` (MIT).
- `docs/review-report.md`: full audit of the pre-2.0 structure and the fixes applied.
- `docs/test-checklist.md`: manual test matrix for the three scripts across OS/tool
  combinations.
- `metadata.category` frontmatter field on every skill, replacing folder nesting as the
  way skills are grouped for humans (README, docs) while keeping the on-disk layout flat.
- Restored content for the `golang-audit-security` skill, which previously shipped as an
  empty `SKILL.md` (0 bytes) and therefore failed to load in any tool.

### Changed

- **Breaking: flattened the skill directory layout.** Every skill now lives at
  `skills/<slug>/SKILL.md`, exactly one level deep, instead of nested under a category
  folder (`api-design/error-models/SKILL.md`) or, in two cases, three levels deep
  (`ecosystem/replify/go-api-design/SKILL.md`,
  `language-specific/golang/audits/cross-platform/SKILL.md`). This matches how Claude
  Code and OpenCode actually discover skills (`<skills-root>/<name>/SKILL.md`) and how
  the reference repositories (`microsoft/skills`, `samber/cc-skills-golang`,
  `neondatabase/postgres-skills`) lay out their own `skills/` directories.
  Old path → new slug:
  - `api-design/*` → `api-design-*`
  - `ci-cd/*` → `ci-cd-*`
  - `code-quality/*` → `code-quality-*`
  - `database/*` → `database-*`
  - `design/design-pattern` → `design-pattern`, `design/design-system` → `design-system`
  - `documentation/*` → `documentation-*`
  - `ecosystem/replify/*` → `replify-*`
  - `git-workflow/*` → `git-workflow-*`
  - `incident-response/postmortem` → `incident-response-postmortem`
  - `language-specific/golang` → `golang`, `language-specific/java` → `java`,
    `language-specific/python` → `python`
  - `language-specific/golang/audits/*` → `golang-audit-*`
  - `observability/*` → `observability-*`
  - `performance/*` → `performance-*`
  - `security/*` → `security-*`
  - `testing/*` → `testing-*`
- `Makefile`'s `validate` target now checks the flat `skills/` layout, checks that
  `name:` in frontmatter matches the folder name, and checks for a non-empty
  `description:` field (none of which the previous version checked).
- `README.md` rewritten: accurate install/uninstall/upgrade instructions, a full skill
  index grouped by `metadata.category`, platform support matrix, and troubleshooting.

### Removed

- `cli/.git-cmd.sh`: this was the maintainer's own personal git-commit snippet, not a
  skill, and had no `SKILL.md`. It added a non-skill, undocumented folder to the
  installable tree. Its content is preserved for reference at
  `docs/maintainer-release-commands.sh` (not installed by `install.sh`).

### Fixed

- `language-specific/golang/audits/security/SKILL.md` was a 0-byte file (it had no
  frontmatter and no content), so it silently failed to load in Claude Code and
  OpenCode alike. Replaced with full content at `skills/golang-audit-security/SKILL.md`.
- Repository had no `LICENSE`, despite `CONTRIBUTING.md` inviting external contributions
  and the repo being public. Added `LICENSE` (MIT).

## [1.0.0] - 2026-10-19

### Added

- Initial standardized release of enterprise skills.
- Consolidated legacy Go-specific skills into cross-language categories.
- Added 21 new skills covering Security, CI/CD, Observability, API Design, Database, and
  Incident Response.
- Added repository tooling (`Makefile`, validation scripts, templates).
