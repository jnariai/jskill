---
name: generate-agents-md
description: Audit the current repository (stack, layout, linters, test tools) and write an AGENTS.md tailored to it, with data-oriented design, clean layering and language-specific guardrails. Use when the user asks to generate, create or refresh AGENTS.md for a project.
disable-model-invocation: true
---

# Generate AGENTS.md

Audit this repository, then write an `AGENTS.md` at its root. It must describe the project **as it is**: every command, path and tool you put in it must be something you verified exists in this repo. When a principle below conflicts with how the repo is already built, say so in the file instead of pretending the repo follows it.

## Phase 1: Audit

Read, don't guess. Check each item and note what you found.

1. **Stack.** Look for these manifests at the root and one level down (monorepos):
   - `composer.json` → PHP (Laravel if `laravel/framework` is required)
   - `go.mod` → Go
   - `package.json` → Node / TypeScript / frontend (Vue if `vue`, React if `react`, etc.)
   - `pyproject.toml` or `requirements.txt` → Python
   More than one can match. Treat each as its own section.
2. **Layout.** List the root and the source dirs (`src/`, `app/`, `internal/`, `pkg/`, `cmd/`, `resources/js/`…). Work out the layering the repo already uses.
3. **Tooling actually installed.** Only count a tool if it's in a manifest, a lockfile or a config file:
   - PHP: `phpstan/phpstan`, `larastan/larastan` (or `nunomaduro/larastan`), `phparkitect/phparkitect`, `pestphp/pest`, `phpunit/phpunit`, `laravel/pint`. Read `phpstan.neon*` for the configured level.
   - Go: `.golangci.yml`/`.golangci.yaml`, `.go-arch-lint.yml`, a `Makefile` or `Taskfile.yml`.
   - JS/TS: `typescript`, `vue-tsc`, `eslint`, `prettier`, `biome`, `vitest`, `jest`. Take commands from the `scripts` in `package.json` and the package manager from the lockfile (`pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, `package-lock.json`).
   - Python: `ruff`, `mypy`, `pyright`, `pytest`, `import-linter`.
4. **Existing agent docs.** Check for `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `CONTRIBUTING.md`. If `AGENTS.md` already exists, read it: keep its project-specific facts and **show the user a summary of what will change before overwriting**.

## Phase 2: Universal principles

Every generated `AGENTS.md` includes these, written as short, direct rules:

1. **Data-oriented design.** Code is a pipeline: input data → transformation → output data. No deep inheritance, no pass-through wrappers, no abstractions with a single implementation "for later". Keep call stacks shallow.
2. **Layer isolation.** Dependencies point inward: Infrastructure → Application → Domain. Domain code never imports HTTP, framework controllers, ORMs or vendor SDKs.
3. **Data-system trade-offs (DDIA).** Before changing a persistence model, state the access pattern (read- or write-heavy), the constraints and indexes, the transaction isolation needed, and the consistency/availability trade-off.
4. **SOLID where it pays.** Single responsibility; extend through strategies rather than editing stable code; depend on interfaces at layer boundaries only.
5. **Workflow.** Non-trivial work goes through Matt Pocock's skills, in order:
   `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement`.
   If the `mattpocock-skills` plugin isn't installed, say so in the file and tell the user it's needed (`/plugin marketplace add mattpocock/skills`).

## Phase 3: Language guardrails

Add a section **only** for each stack detected in Phase 1. In the verification commands, include only tools that are installed; list the missing ones separately under "Recommended, not installed".

### PHP / Laravel

- **Layers:** `Domain/` (entities, enums, domain exceptions), `Application/` (single-purpose actions, DTOs), `Infrastructure/` (repositories, API clients), `Http/` (thin controllers: validate, call one action, return).
- **Code:** DTOs as `final readonly class`; native enums; explicit domain exceptions (`OrderAlreadyPaidException`), never generic `Exception`.
- **Forbidden in `Domain/`:** `Illuminate\Http\*`, `Illuminate\Support\Facades\*`, Eloquent models, vendor SDKs.
- **Verification:**
  ```bash
  vendor/bin/phpstan analyse        # level from phpstan.neon; recommend 8+
  vendor/bin/phparkitect check
  vendor/bin/pest                   # or vendor/bin/phpunit
  ```

### Go

- **Layers:** `internal/domain/` (structs with unexported fields, sentinel errors), `internal/application/` (use-case handlers and command structs), `internal/infrastructure/` (DB adapters, HTTP handlers), `cmd/<app>/main.go` (wiring only).
- **Code:** handle every `error` explicitly, wrap with `fmt.Errorf("…: %w", err)`; sentinel errors (`var ErrAlreadyPaid = errors.New("already paid")`) checked with `errors.Is`; no `panic` outside `main`.
- **Forbidden in `internal/domain/`:** `net/http`, `database/sql`, driver and vendor packages.
- **Verification:**
  ```bash
  golangci-lint run ./...
  go-arch-lint check
  go test ./...
  ```

### TypeScript / frontend

- **Code:** types mirror backend DTOs; no `any` (use `unknown` and narrow); immutable state updates; API calls go through one client module, not straight from components.
- **Verification** (use the repo's package manager and real script names):
  ```bash
  npx tsc --noEmit        # or: npx vue-tsc --noEmit
  npm run lint
  npm test
  ```

### Python

- **Code:** type hints everywhere; dataclasses or Pydantic models for DTOs; domain modules don't import web frameworks or ORMs.
- **Verification:** `ruff check .`, `mypy .` (or `pyright`), `pytest`.

## Phase 4: Write the file

Write `AGENTS.md` at the repo root with these sections, in this order:

1. **Project overview**: what the repo is, its stack, how to run it (two or three lines).
2. **Engineering philosophy**: the Phase 2 principles.
3. **Directory layout and layer rules**: the real tree (top two levels) and which layer may import which.
4. **Code standards**: the Phase 3 sections for the detected stacks, with allowed and forbidden imports.
5. **Workflow**: `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement`.
6. **Definition of done**: the verification commands that must pass before a task counts as finished, then "Recommended, not installed" if any are missing.

Keep it tight: rules and commands, no essays. Aim for under 200 lines.

Then:

- If there's no `CLAUDE.md`, create one containing just `@AGENTS.md` so Claude Code loads it too. If there is one, suggest adding that line but don't edit it unasked.
- Run each verification command once. Report which ones pass, which fail, and which tools are missing. Don't fix failures; just list them.
- Finish with a short summary: detected stack, the file(s) written, and the recommended tools to install.
