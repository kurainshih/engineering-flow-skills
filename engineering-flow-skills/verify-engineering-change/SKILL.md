---
name: verify-engineering-change
description: Verify an implemented OpenSpec engineering-change before sync and archive. Use when Codex must assess artifact validity, task completion, Requirement-to-Test traceability, behavioral correctness, design coherence, repository standards, database or runtime concerns, and archive readiness without silently fixing the implementation.
---

# Verify Engineering Change

Produce an evidence-backed verification report. Verification is read-only except for writing the report; do not fix findings unless the user separately asks for changes.

Read `references/verification-checklist.md` before verification.

## Process

### 1. Select and load the change

If no change is explicitly named, run `openspec list --json` and ask the user to select; do not guess.

Run:

```text
openspec status --change "<change-name>" --json
openspec instructions apply --change "<change-name>" --json
openspec validate "<change-name>" --strict
```

Read every available context artifact, repository instructions and standards, relevant code and tests, and the implementation diff from an appropriate fixed point when one is available.

### 2. Verify completeness

Check:

- required artifacts are done or intentionally skipped;
- `review.md` is `APPROVED`;
- every task checkbox is complete;
- every Requirement and Scenario maps to an implementation path and test or explicit validation;
- required migration, deployment, rollback, and operational work exists.

An unchecked task or missing required behavior is Critical.

### 3. Verify correctness

For each Requirement and Scenario:

1. identify implementation evidence;
2. identify test or validation evidence;
3. compare observable behavior, inputs, outputs, errors, and boundaries;
4. record gaps, divergence, or uncertain evidence.

Do not infer runtime correctness from compilation or keyword matches alone. Run the focused, module, full-test, and build commands required by the repository when safe and authorized.

### 4. Verify coherence and quality

Keep two findings axes separate:

- **Spec**: missing, partial, incorrect, or unrequested behavior.
- **Standards**: repository-rule violations, code smells, architecture-boundary problems, error handling, test quality, and maintainability.

Also verify design decisions, transactions, failure handling, compatibility, migration, and rollback against the implementation.

Apply specialized checks for database changes, schedulers, messaging, caches, and external APIs when present.

### 5. Classify findings

- **Critical**: missing behavior, incomplete task, validation failure, unapproved change, unsafe migration, failing required test, or archive blocker.
- **Warning**: likely divergence, missing scenario coverage, accepted risk without sufficient evidence, or important standards issue.
- **Suggestion**: optional consistency or maintainability improvement.

Every finding must include evidence and a specific action. Prefer lower severity when evidence is uncertain.

### 6. Write the report

Write `<changeRoot>/verification-report.md`:

```markdown
## Verification Report: <change-name>

### Summary
| Dimension | Status | Evidence |
|---|---|---|
| Artifacts | | |
| Tasks | | |
| Traceability | | |
| Tests and Build | | |
| Design Coherence | | |
| Standards | | |

### Traceability
| Requirement / Scenario | Task | Implementation | Test / Validation | Status |
|---|---|---|---|---|

### Critical
### Warnings
### Suggestions
### Commands Run
### Skipped Checks
### Final Assessment
```

### 7. Determine readiness

- Any Critical: not ready to sync or archive.
- No Critical but Warnings: ready only if a human explicitly accepts them.
- All checks pass: ready for sync and archive.

Report the result and recommended next action. Do not sync, archive, commit, or push unless the user explicitly requests that separate state-changing action.
