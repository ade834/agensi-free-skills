---
name: ci-gate-lite
description: Turn acceptance criteria into runnable checks for one PR and report pass/fail per criterion, locally, before you push. Writes a plain acceptance report you can paste into the PR. Use for PR acceptance checks, pre-push checks, or proving AI-generated code meets its criteria in Claude Code, Codex, Cursor, or Antigravity.
---

# CI Gate Lite

A check that can't stop a merge is a report, not a gate. This Lite
version does the first half of a real gate, locally, for one PR: it
turns your acceptance criteria into commands you can actually run,
runs them, and reports pass or fail per criterion. It does not wire
anything into CI, does not block merges, and does not fix anything —
that is the paid CI Gate Pro.

## When to use

- Before pushing a PR: prove the change meets its acceptance criteria
- After an AI agent says "done": check the claim instead of trusting it
- One PR, one run, on your own machine

## Procedure

### 1. Write the acceptance criteria — before looking at the code

List what "done" means for this PR, one line per criterion. Every
criterion must be checkable by a command. If you cannot name the
command, the criterion is not a criterion yet — rewrite it.

Good criteria (each maps to one command):

- "All unit tests pass" → `python3 -m unittest discover -s tests`
- "Type check passes" → `npx tsc --noEmit`
- "No secrets in the changed files" → a grep for key patterns
- "No TODO left in the changed file" → a grep for TODO/FIXME

Bad criteria (no command can prove them — rewrite or drop):

- "Code is clean"
- "The change is well tested" (says nothing measurable; use the test
  command's exit code instead)
- "No regressions" (too broad; name the test suite that covers it)

Aim for 3–8 criteria. Fewer than 3 and the gate proves nothing; more
than 8 and half of them will be vague.

### 2. Give each criterion a severity

- **blocker** — fails the gate. Tests, type check, secrets.
- **should-fix** — fails the gate, but the failure is about the change
  being unfinished rather than broken (leftover TODOs, missing docs).
- **info** — reported, never fails the gate. Coverage numbers, check
  timings, warnings you want visible but not blocking.

If everything is a blocker, nothing is — keep the list honest.

### 3. Run the checks, in order, and record the exit code

Run each command. Record: the criterion, the command, the exit code,
and pass/fail. A check that could not run (command missing, timed
out) is **not a pass** — record it as an error and treat it as a
failure. A gate that quietly skips a check is worse than no gate: it
teaches everyone to trust green that means nothing.

Run the cheapest checks first (compile, grep) and the slowest last
(full test suite), so a fast failure stops the run early.

### 4. Write the report

```
## Acceptance — <PR title>

### Result: PASS / FAIL

| Criterion | Severity | Command | Result |
|---|---|---|---|
| All unit tests pass | blocker | python3 -m unittest discover -s tests | pass (exit 0) |
| No secrets in the changed files | blocker | grep -r -E "sk-[A-Za-z0-9]{20,}" src | pass (exit 1 = no match) |
| No TODO left in the changed file | should-fix | grep -n "TODO\|FIXME" src/changed.py | fail (exit 0 = match found) |

### Blocking
- No TODO left in the changed file — 2 TODOs in src/changed.py:41, 57

### Not checked
- <anything you intended to check but could not run, and why>
```

Paste it into the PR description or as a comment. The "Not checked"
section is mandatory: a report that omits what it did not check
overstates its own result.

## Rules

- Criteria first, code second. A criterion written after the code is
  a description of what the code already does, not a test of it.
- Never mark a check "pass" because it did not run. Missing, timed
  out, and errored are all failures until proven otherwise.
- Do not fix code in this pass. Report only — fixing belongs to the
  agent loop in CI Gate Pro.
- If the PR has no criteria at all, say so and stop: "No acceptance
  criteria were provided, so nothing was checked." Do not invent
  criteria on the change's behalf.
