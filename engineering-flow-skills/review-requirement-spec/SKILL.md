---
name: review-requirement-spec
description: Review and clarify an existing PM, business, product, or technical requirement document before planning implementation. Use when a repository already has a requirement spec and Codex needs to normalize terminology, identify ambiguity, conflicts, missing scenarios, scope gaps, or questions requiring stakeholder confirmation.
---

# Review Requirement Spec

Turn an existing requirement document into an evidence-aware discovery record. Do not design or implement the solution in this phase.

Read `references/requirement-review-checklist.md` before reviewing.

## Process

### 1. Establish context

Read the entire supplied document and any directly referenced material. Then read:

- repository Agent instructions;
- `CONTEXT.md` or the relevant entry in `CONTEXT-MAP.md`;
- applicable ADRs and existing main specs;
- only the code needed to verify claims about current behavior.

Choose a kebab-case change name. Use `.scratch/engineering-flow/<change-name>/` as the staging directory unless the repository defines another local-work convention.

### 2. Normalize without inventing

Separate every statement into one of:

- confirmed requirement;
- confirmed current-state fact;
- assumption;
- ambiguity;
- contradiction;
- missing normal, error, or boundary scenario;
- out-of-scope statement;
- blocking question.

Use the project glossary's canonical terms. If the document uses conflicting terminology, surface the conflict instead of silently renaming business concepts.

### 3. Stress-test the behavior

Check actors, triggers, preconditions, state transitions, success outcomes, failure outcomes, retries, cancellation, idempotency, authorization, concurrency, data retention, compatibility, and operational constraints as applicable.

Use concrete scenarios to expose uncertainty. Ask focused questions only when the answer changes scope, observable behavior, design, or acceptance criteria. Group closely related questions; do not restart a broad interview after the document is already clear.

### 4. Maintain domain documents

When a term becomes confirmed, update the appropriate `CONTEXT.md` as a glossary entry only. Do not add table names, classes, APIs, or implementation notes.

Offer or create an ADR only when the decision is hard to reverse, surprising without context, and the result of a real trade-off.

### 5. Write the discovery record

Create `.scratch/engineering-flow/<change-name>/discovery.md` with:

```markdown
## Source
## Problem and Goal
## Actors and Stakeholders
## Domain Language
## Confirmed Requirements
## Normal Scenarios
## Error and Exception Scenarios
## Boundaries and Constraints
## Out of Scope
## Assumptions
## Blocking Questions
```

Keep confirmed material distinct from assumptions and unanswered questions. Include document section or repository evidence when a conclusion depends on a source.

### 6. Gate the next phase

If a blocking question would change behavior or scope, report that impact and stop before change creation. Otherwise report that the discovery record is ready for impact analysis.

Do not create OpenSpec proposal, specs, design, tasks, or production code in this skill.
