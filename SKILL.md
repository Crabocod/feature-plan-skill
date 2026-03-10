---
name: feature-plan
description: Decompose a feature or large change into small, implementable steps tailored to the current project's patterns. Clarifies requirements with the user, then fully implements each step.
tools: Read, Write, Edit, Bash, Grep, Glob, Agent, AskUserQuestion, TodoWrite
---

# Feature Plan Skill

Analyze the current project's architecture and conventions, clarify feature requirements with the user, decompose the work into concrete implementation steps, then execute them.

## When to Activate

- User describes a new feature to build
- User wants to make a large refactor or architectural change
- User needs a multi-file change broken into safe steps
- User says "plan and implement X"

## Workflow

### Phase 1 — Discover Project Patterns

Before asking the user anything, silently explore the codebase to understand:

**Architecture scan** (run these in parallel):
```bash
# Directory structure
find . -type f -name "*.go" | grep -v vendor | grep -v "_test.go" | head -60 | sort

# Identify layers (handler/service/repo/domain/db/request/response)
ls -d */ 2>/dev/null || true
find . -maxdepth 3 -type d | grep -v ".git" | grep -v "vendor" | sort

# Recent commit messages to understand naming conventions
git log --oneline -n 30 | cut -d' ' -f2-

# Files changed most often (hotspots = core patterns)
git log --oneline -n 100 --name-only --pretty=format: | grep -v "^$" | sort | uniq -c | sort -rn | head -20
```

**Read representative files** for each layer you find:
- A domain/service file (business logic)
- A handler/controller file (HTTP layer)
- A DB/repository file (data access)
- A request/response struct file
- A test file (`_test.go` or similar)
- A migration file (if exists)
- A mock file (if exists)

Extract and note:
- Package naming conventions
- Interface + struct patterns (e.g., `XxxService` interface + `xxxServiceImpl` struct)
- Constructor naming (`NewXxxService`)
- Error handling style (`server.ErrBadRequest`, custom errors, etc.)
- Mock generation directives (`//go:generate mockgen ...`)
- Test style (table-driven, `t.Run`, sqlmock, gomock, etc.)
- Migration naming scheme (timestamp prefix, etc.)
- Commit message format (conventional commits with scope, e.g., `feat(fiat): ...`)
- Import paths and module name from `go.mod`

### Phase 2 — Clarify Requirements

Ask the user targeted questions based on what you've discovered. Use `AskUserQuestion` for structured choices. Cover:

1. **Scope**: Which layer(s) does this touch? (DB schema, domain logic, API handler, response struct, etc.)
2. **New vs modified**: Is this a new entity/endpoint or extending an existing one?
3. **Data**: What new fields, tables, or relationships are needed?
4. **Validation**: Any specific input validation rules?
5. **External dependencies**: New external providers, env vars, or config?
6. **Tests**: Should new domain unit tests and/or handler integration tests be written?
7. **Migration**: Is a DB schema migration needed?

Do not ask questions already answerable from context. Be concise — group related questions.

### Phase 3 — Build the Implementation Plan

After gathering requirements, produce a numbered plan. Each step must be:
- **Atomic** — touches one file or one logical concern
- **Ordered** — dependencies first (DB types before domain, domain before handler)
- **Named** — includes the file path to create/modify
- **Described** — one sentence of what changes and why

Example plan structure for a Go/Echo project:

```
Step 1: DB struct — add field `FooID *int64` to `app/db/bar.go` (FooBarDB struct)
Step 2: Migration — create `app/migrations/<timestamp>_add_foo_id_to_bars.sql`
Step 3: Request struct — add `FooID *int64 json:"foo_id"` to `app/request/bar.go` + update Validate() and ToDB()
Step 4: Domain interface — add method signature to interface in `app/domain/bar.go`
Step 5: Domain implementation — implement the method in `app/domain/bar.go`
Step 6: Mock regeneration — run `go generate ./app/domain/...`
Step 7: Domain tests — add table-driven test cases to `app/domain/bar_test.go`
Step 8: Handler — wire new endpoint or extend existing handler in `api/<service>/handler/bar.go`
Step 9: Response struct — add/update fields in `app/response/bar.go` if response shape changes
Step 10: Route registration — register new route in `api/<service>/echo.go` if adding endpoint
```

Adapt the steps to the actual feature. Show the plan to the user and ask for approval before implementing.

### Phase 4 — Implement

After user approves the plan:

1. Use `TodoWrite` to track all steps with `pending` status
2. Work through each step sequentially:
   - Mark step `in_progress` before starting
   - Read the target file before editing
   - Apply the change using `Edit` or `Write`
   - Mark step `completed` immediately after finishing
3. Run `go build ./...` after structural changes to catch type errors early
4. Run `go generate ./...` if mocks need regeneration
5. After all steps: run `go test ./...` to verify nothing is broken

### Implementation Rules (always enforce)

- **Never mutate** existing structs in place — create new ones or copy-and-modify
- **Read before edit** — always read a file before modifying it
- **Match naming exactly** — use the same naming conventions discovered in Phase 1
- **Minimal diffs** — change only what the feature requires; do not refactor surrounding code
- **Error handling** — match the project's error style (don't invent new patterns)
- **Tests are not optional** — write them unless the user explicitly opts out
- **Migration timestamp** — use format `YYYYMMDDHHMMSSNN` matching existing migrations

### Commit (only if user asks)

Follow the project's commit convention discovered in Phase 1. Typical format:
```
<type>(<scope>): <description>
```

## Example Interaction

```
User: /feature-plan add a `country_code` field to withdrawals so we can route to the right PSP

[Claude scans codebase silently]
[Claude reads: app/db/fiat.go, app/request/fiat.go, app/domain/fiat_order_withdraw.go, etc.]

Claude: I've analyzed the project. A few quick questions:
1. Should `country_code` be required or optional in the request?
2. Is the routing logic a new method on `FiatOrderWithdrawService` or an update to an existing one?
3. Do you need a DB migration to store `country_code` on the `fiat_order_withdraws` table?

[User answers]

Claude: Here's the implementation plan:
Step 1: ...
Step 2: ...
...

Does this look right? I'll implement all steps once you confirm.

[User: yes]

Claude: [implements each step with TodoWrite tracking]
```
