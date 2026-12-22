---
name: lean-review-lite
description: Fast code review and PR review for a single file or diff that saves tokens by reading outlines and slices instead of whole files. Produces correctness findings plus a deletable-code list. Use for code review, PR review, diff review, or token saving review passes in Claude Code, Codex, Cursor, or Antigravity.
---

# Lean Review Lite

A single-pass review of one file or one diff. The discipline is simple:
**never read a whole file when an outline and two slices will do.**
That is where the token saving comes from — the review reads less, so the
model spends less, and the answer comes back faster.

This free version reviews and reports. It does not edit code, does not
re-verify fixes, and does not produce a token ledger. For the full
pipeline (fix loop, re-verification, merge verdict, token ledger), see
Review Pipeline Pro.

## When to use

- Reviewing one changed file or one diff before committing
- A quick PR review pass on a small pull request
- Checking AI-generated code before you accept it

## Procedure

### 1. Scope the review

Identify exactly what changed:

- If a diff is available, work from the diff. Note the changed files and
  the changed line ranges.
- If reviewing a whole file, note its total line count first.

### 2. Outline before reading

For each file in scope, get its shape before its content:

- List function/class/section boundaries (search for definition lines,
  headings, or exported symbols).
- Read the outline only. Decide which regions the change actually
  touches and which regions could be affected by it (callers, shared
  state, error paths).

Batch independent lookups together: if you need the outline of three
files, request all three in one step instead of three sequential steps.

### 3. Read slices, not files

- Read only the changed regions plus a small margin (about 20 lines
  around each change) and any region the outline flagged as affected.
- If a slice raises a question that another slice can answer, fetch that
  one slice — do not escalate to reading the whole file "to be safe".
- Exception: files under ~120 lines may be read whole; slicing them
  costs more turns than it saves.

### 4. Review for correctness

Check the changed code for, in this order:

1. **Broken contracts** — a function whose return shape, error behavior,
   or side effects changed while its callers were not updated.
2. **Cross-references** — names, keys, flags, or constants used in the
   change that are defined (or removed) elsewhere.
3. **Edge inputs** — empty, null, zero, maximum, and malformed values
   reaching the new code.
4. **Error paths** — failures inside the change that are swallowed,
   misreported, or leave state half-updated.
5. **Concurrency / ordering** — if the change touches shared state,
   check whether it assumes an execution order nothing guarantees.

Report each finding as: `file:line — what breaks — the input or
situation that triggers it`. A finding without a trigger is a guess;
label it as such.

### 5. Minimalism pass — the deletable list

Separately from correctness, list code in the reviewed scope that earns
nothing. Apply these tests (any one is enough to flag an item):

- **Dead**: defined or imported but never reached from any entry point
  in scope.
- **Duplicated**: the same logic already exists elsewhere in the file or
  an obvious sibling module; the change re-implements it.
- **Speculative**: abstraction, configuration, or fallback written for a
  case the change itself never creates.
- **Pass-through**: a wrapper that adds no validation, transformation,
  or error handling over what it wraps.
- **Stale**: commented-out code, obsolete flags, or branches the change
  made unreachable.

For each item give: location, the test it failed, and a rough line
count. Do not flag code whose only sin is being unfashionable, and never
flag validation at trust boundaries, data-loss handling, security
checks, or accessibility code — those are load-bearing even when they
look redundant.

### 6. Report format

```
## Review — <file or PR title>

### Findings (correctness)
1. path/to/file.py:142 — <what breaks> — trigger: <situation>
   (or: No correctness issues found in the slices reviewed.)

### Deletable
- path/to/file.py:88-104 — pass-through wrapper — ~17 lines
   (or: Nothing flagged.)

### Coverage note
Reviewed slices: <files and line ranges>. Not read in full: <files>.
Findings are limited to what those slices show.
```

The coverage note is mandatory. A review that read 10% of a file must
not sound like it read 100%.

## Rules

- Do not modify code. Report only.
- Do not claim a bug you cannot tie to a line and a trigger.
- Prefer three solid findings over fifteen vague ones.
- If the diff is empty or the file is generated/vendored, say so and
  stop — there is nothing to review.
- Attribution: this skill's outline-first reading and minimalism-pass
  mechanisms were inspired by open-source work credited in NOTICE.md
  (bundled alongside this file).
