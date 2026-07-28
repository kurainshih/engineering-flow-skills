---
name: create-engineering-change
description: Create an OpenSpec engineering-change from approved discovery and impact analysis. Use when requirements and current-state analysis are ready to become dependency-ordered discovery, impact-analysis, proposal, delta specs, design, and a pending pre-implementation review artifact.
---

# Create Engineering Change

Create canonical OpenSpec artifacts from approved staging material. Do not implement code, approve the review on the user's behalf, or create tasks before approval.

Read `references/artifact-authoring-rules.md` before writing artifacts.

## Process

### 1. Resolve the change

Use the user-provided kebab-case name or derive one from the approved goal. If a change with that name exists, ask whether to continue it or use a different name.

Require:

- `.scratch/engineering-flow/<change-name>/discovery.md`
- `.scratch/engineering-flow/<change-name>/impact-analysis.md`

Equivalent explicitly approved inputs are acceptable. Stop if either contains a blocking question that changes scope, behavior, or design.

### 2. Create the OpenSpec change

Run:

```text
openspec new change "<change-name>" --schema engineering-change
openspec status --change "<change-name>" --json
```

Use `planningHome`, `changeRoot`, `artifactPaths`, and `actionContext` returned by the CLI. Do not assume a hardcoded change directory.

### 3. Build the artifact graph

For each artifact in dependency order:

1. run `openspec instructions <artifact-id> --change "<change-name>" --json`;
2. reread every completed dependency from disk;
3. use `resolvedOutputPath`, `template`, and `instruction` from the response;
4. apply `context` and `rules` as constraints without copying them into the output;
5. verify the output exists;
6. rerun status before continuing.

Populate canonical `discovery.md` and `impact-analysis.md` from the approved staging files, then author `proposal`, `specs`, and `design`.

For a change with no observable behavior change, set `skip_specs: true` in `.openspec.yaml` only when justified. Do not invent a requirement to satisfy validation.

### 4. Create the review gate

Create `review.md` with:

```text
Status: PENDING
```

Record the initial self-check and any unresolved findings. Do not set `APPROVED`; only an explicit human decision can do that.

Stop before `tasks.md`, even if OpenSpec reports the task artifact as structurally ready. OpenSpec tracks file existence and dependency edges, not semantic approval.

### 5. Validate and report

Run:

```text
openspec validate "<change-name>" --strict
openspec status --change "<change-name>"
```

If strict validation fails, fix artifact-format errors and report substantive requirement issues rather than hiding them.

Summarize:

- change name and resolved location;
- artifacts created or skipped;
- validation result;
- blocking questions;
- next step: `$review-engineering-change`.

Do not create application code, commit, push, sync main specs, or archive the change.
