---
name: review-engineering-change
description: Review an OpenSpec engineering-change before implementation. Use when Codex must inspect proposal, delta specs, design, impact analysis, risks, migration, rollback, and testing strategy; record blocking findings; obtain explicit human approval; and only then create or revise vertical tasks.
---

# Review Engineering Change

Review planning artifacts without changing application code. Treat explicit human approval as a semantic gate that OpenSpec's file-existence status cannot enforce.

Read `references/engineering-review-checklist.md` before reviewing.

## Process

### 1. Select and load the change

Use an explicitly named change. If none is named and multiple active changes exist, run `openspec list --json` and ask the user to choose.

Run:

```text
openspec status --change "<change-name>" --json
openspec instructions apply --change "<change-name>" --json
```

Read all available `contextFiles` and the repository's Agent instructions, domain glossary, relevant ADRs, main specs, build guidance, and documented coding standards.

### 2. Review in dependency order

Review:

1. `discovery.md`: confirmed facts, language, boundaries, assumptions, and blocking questions;
2. `impact-analysis.md`: As-Is accuracy, evidence, blast radius, compatibility, and test seams;
3. `proposal.md`: why, scope, out of scope, capabilities, and impact;
4. delta specs: testable observable behavior, correct delta operation, and scenario coverage;
5. `design.md`: consistency with specs and current constraints, technical choices, transactions, failures, migration, rollback, and testing;
6. existing `tasks.md`, if any: approval order, vertical slicing, traceability, blockers, risk, and completion criteria.

Do not accept solution details as requirements. Do not accept class, table, or framework choices in specs when they do not change observable behavior.

### 3. Record findings

Update `review.md` with:

- **Critical**: blocks implementation or archive;
- **Warning**: should be resolved or explicitly accepted;
- **Suggestion**: optional improvement.

Every finding must cite the artifact section and state a concrete corrective action.

If a clear artifact-format defect can be corrected without product judgment, correct it and rerun validation. For behavioral ambiguity, conflicting requirements, design trade-offs, or scope changes, record the issue and ask for a decision instead of guessing.

### 4. Set the semantic status

Use:

- `CHANGES_REQUESTED` when any Critical finding remains;
- `PENDING` when no Critical finding remains but human approval has not been given;
- `APPROVED` only after the user or named approver explicitly authorizes implementation.

Record approver, date, and notes. An agent's own successful review is not human approval.

If `tasks.md` exists while status is not `APPROVED`, flag it and do not implement from it.

### 5. Create or revise tasks after approval

After status becomes `APPROVED`:

1. run `openspec instructions tasks --change "<change-name>" --json`;
2. reread specs, design, and review from disk;
3. create or revise `tasks.md`;
4. use exact `- [ ] X.Y` checkbox syntax;
5. validate the change.

Prefer tracer-bullet vertical slices that deliver an independently verifiable behavior. Each task must include:

- delivered capability;
- Requirement and Scenario trace;
- `Blocked by`;
- expected modification scope;
- public test seam and verification command;
- risks and compatibility concerns;
- completion criteria.

For wide mechanical refactors that cannot land green as vertical slices, use Expand → Migrate → Contract and keep explicit blocking edges.

### 6. Report

Report status, findings by severity, artifact changes, validation result, and whether implementation is unlocked.

Do not modify application code, commit, push, sync, or archive.
