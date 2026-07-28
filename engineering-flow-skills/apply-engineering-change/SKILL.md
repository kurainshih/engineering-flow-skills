---
name: apply-engineering-change
description: Implement approved tasks from an OpenSpec engineering-change with a test-first vertical-slice loop. Use when review.md is explicitly approved and Codex should implement or continue one or more tasks, verify each task at the agreed public seam, update task checkboxes, and stop on artifact drift or safety blockers.
---

# Apply Engineering Change

Implement approved work one vertical task at a time. Never use this skill to bypass review, expand scope, or commit and push automatically.

Read `references/implementation-rules.md` before editing code.

## Process

### 1. Select and gate the change

Use the named change. If none is named:

- infer it only when conversation context identifies exactly one change;
- otherwise run `openspec list --json` and ask the user to choose.

Announce the selected change.

Run:

```text
openspec status --change "<change-name>" --json
openspec instructions apply --change "<change-name>" --json
```

Read every returned `contextFiles` path from disk. Verify:

- `review.md` contains `Status: APPROVED`;
- approver information is recorded;
- no Critical review finding remains;
- tasks exist and pending work is unambiguous.

If any gate fails, stop and route back to `$review-engineering-change`.

### 2. Confirm scope and seam

For the next pending task, identify:

- Requirement and Scenario being delivered;
- files and components expected to change;
- public test seam approved in design;
- focused test command, related module command, and final verification command.

Prefer the highest stable public seam already used by the repository. If the seam is missing or conflicts with the design, pause and update the artifacts before implementation.

### 3. Run the vertical TDD loop

For one behavior slice:

1. **Red**: write one behavior-focused test and run it; confirm it fails for the intended missing behavior.
2. **Green**: implement only enough code to satisfy the test and approved task.
3. Run the focused test until it passes.
4. Run relevant neighboring or module tests.
5. Review the changed slice for clarity, duplication, architecture boundaries, and repository rules; refactor only within the approved behavior.
6. Repeat for the next scenario in the same task.

Do not test private methods, reproduce production algorithms in expectations, or mock internal collaborators merely to match implementation structure.

### 4. Complete the task

Before changing `- [ ]` to `- [x]`, verify:

- every listed acceptance criterion passes;
- required normal, error, and boundary scenarios are covered;
- database, scheduler, messaging, or integration checks relevant to the task pass;
- the implementation still matches specs and design;
- no unrelated change or unapproved dependency was introduced.

Update the checkbox immediately after verification. If implementation changes the understood behavior or design, leave the task incomplete and route back to artifact review.

### 5. Continue or pause

Continue through pending tasks while the change is approved, commands pass, and scope remains clear.

Pause on:

- ambiguity;
- failing safety or verification gate;
- unexpected migration or compatibility risk;
- required production access;
- a design issue or artifact contradiction;
- user interruption.

Report completed tasks, current progress, commands run, failures or skipped checks, and the next pending task.

### 6. Finish

When all tasks are complete, run the repository's required full test and build verification. Do not treat a build with skipped tests as a test result.

Recommend `$verify-engineering-change`. Do not commit, push, sync specs, archive, modify secrets, or execute production SQL.
