---
name: analyze-change-impact
description: Analyze the current system and likely blast radius of an approved requirement before creating an OpenSpec change. Use for existing or new projects when Codex must map As-Is behavior, affected code, data, APIs, jobs, integrations, configuration, compatibility, risks, and existing test seams without implementing the change.
---

# Analyze Change Impact

Produce an evidence-backed impact analysis. Do not modify application code or turn an unverified inference into a fact.

Read `references/impact-scan-checklist.md` and adapt it to the repository's actual stack.

## Process

### 1. Load the approved input

Read `.scratch/engineering-flow/<change-name>/discovery.md` or the approved discovery material supplied by the user. Stop if a blocking question would materially change the analysis.

Read Agent instructions, domain glossary, relevant ADRs, existing OpenSpec main specs, and repository build and deployment guidance.

### 2. Trace the current behavior

Start from observable entry points and follow the actual flow:

```text
entry point → orchestration → domain behavior → persistence/integration
            → asynchronous work → observable result/error
```

Prefer repository search and direct file inspection. Read tests early because they often document the current contract more precisely than implementation comments.

For a new project with no implementation, replace As-Is code tracing with constraints, integration boundaries, deployment environment, and required architectural decisions. State that no implementation evidence exists.

### 3. Record evidence and confidence

For each important conclusion, include a path, symbol, existing spec, test, configuration entry, or other inspectable evidence.

Classify uncertainty:

- **Verified**: directly supported by repository evidence.
- **Inferred**: strongly suggested by multiple sources but not directly proven.
- **Assumption**: needed to continue and not yet confirmed.
- **Open question**: requires a stakeholder or external-system answer.

Never claim runtime behavior from compilation alone.

### 4. Analyze change dimensions

Cover only applicable dimensions, but explicitly mark important dimensions as not applicable:

- modules and application code;
- database schema, data migration, generated code, and query behavior;
- API, event, batch, and external integration contracts;
- transactions, retries, idempotency, and concurrency;
- schedulers, message consumers/producers, caches, and distributed locks;
- configuration, secrets, feature flags, deployment, observability, and rollback;
- compatibility and existing data;
- test seams, fixtures, and build verification;
- security, privacy, performance, and operational risks.

### 5. Write the artifact

Create `.scratch/engineering-flow/<change-name>/impact-analysis.md` using:

```markdown
## Requirement Summary
## As-Is Behavior
## Business Flow
## Evidence
## Affected Modules and Code
## Database and Data Impact
## API and Integration Impact
## Scheduling and Asynchronous Impact
## Configuration, Deployment, and Operations
## Compatibility and Migration
## Existing Test Seams
## Risks
## Assumptions
## Open Questions
```

Do not prescribe detailed implementation unless repository evidence constrains the viable design. Put possible approaches under risks or open questions, not as settled decisions.

### 6. Gate change creation

Report:

- confirmed blast radius;
- highest-risk assumptions;
- questions that block proposal or design;
- recommended public test seam.

Proceed to change creation only when scope and observable behavior are stable enough to specify.
