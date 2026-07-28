---
name: setup-engineering-flow
description: Configure a repository for the OpenSpec Engineering Flow. Use once when adopting the workflow in a new repository, or rerun when the OpenSpec schema, domain-document layout, issue-tracking convention, Agent instructions, or repository guardrails change.
---

# Setup Engineering Flow

Configure the repository only after inspecting its existing conventions. Preserve user-owned configuration and show a proposed diff before overwriting or replacing any existing workflow files.

## Process

### 1. Inspect

Read:

- `git remote -v`, repository root, branch conventions, and monorepo signals
- `AGENTS.md` and `CLAUDE.md`
- `CONTEXT.md`, `CONTEXT-MAP.md`, and `docs/adr/`
- `docs/agents/`
- `openspec/config.yaml`, `openspec/schemas/`, `openspec/specs/`, and active changes
- build files, test commands, generated-code policies, database migration conventions, and deployment restrictions
- available `grill-with-docs`, `domain-modeling`, `tdd`, and `code-review` skills

Check the OpenSpec CLI with `openspec --version`. If it is unavailable, report the missing prerequisite and stop before writing OpenSpec files.

### 2. Resolve material choices

Recommend the existing repository convention when one is established. Ask only when the choice cannot be inferred safely:

- which existing Agent instruction file to update
- local Markdown or an external issue tracker
- single-context `CONTEXT.md` or monorepo `CONTEXT-MAP.md`
- whether to adopt `engineering-change` as the default OpenSpec schema

Use the official `openspec/` root by default. Do not substitute a custom root unless the installed CLI demonstrably supports it or the user explicitly accepts a custom implementation without standard CLI guarantees.

### 3. Prepare OpenSpec

If the repository is not initialized, run the installed OpenSpec initialization workflow appropriate to the current CLI and Agent environment.

Copy `assets/openspec/schemas/engineering-change/` to `openspec/schemas/engineering-change/`. If a schema already exists:

1. compare it with the bundled version;
2. preserve project-specific rules;
3. present conflicts;
4. obtain confirmation before replacement.

Set `schema: engineering-change` in `openspec/config.yaml` only after confirmation. Preserve all existing `context:` and `rules:` entries.

### 4. Configure repository guidance

Create or update `docs/agents/engineering-flow.md` with:

- workflow entry points
- test and build commands
- issue or task location
- generated-code policy
- database migration policy
- deployment and secret restrictions
- commit and push policy

Create or update `docs/agents/domain.md` with the domain-document layout. Create `CONTEXT.md` or ADR directories lazily, only when content exists.

Add a concise `## Engineering flow` entry to the existing `AGENTS.md` or `CLAUDE.md`. Link to `docs/agents/engineering-flow.md`; do not duplicate the full workflow in the Agent instruction file.

At minimum, record these defaults unless the repository explicitly overrides them:

- do not commit or push automatically;
- do not modify credentials, secrets, or production configuration;
- do not run production SQL;
- do not edit generated code manually;
- do not add dependencies or broad refactors outside an approved change.

### 5. Validate

Run:

```text
openspec schema validate engineering-change
openspec schema which engineering-change
```

Confirm that every template referenced by the schema exists and that `openspec/config.yaml` resolves the intended schema.

### 6. Report

List:

- files created or updated
- preserved existing choices
- unresolved prerequisites
- schema validation result
- the next recommended entry point: requirement exploration or requirement-spec review

Never commit or push as part of setup.

## Bundled asset

Copy the ready-to-install schema from `assets/openspec/schemas/engineering-change/`; do not load the templates into context unless resolving a conflict or modifying the schema.
