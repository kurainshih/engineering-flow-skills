# Engineering Change Review Checklist

## Discovery and impact

- Confirmed facts, assumptions, and open questions are distinct.
- Terminology matches the domain glossary.
- As-Is claims cite code, tests, specs, configuration, or other evidence.
- Code, data, API, async, operations, compatibility, and testing impacts are covered as applicable.

## Proposal

- Why is clear and solution-independent.
- Scope and out of scope are explicit.
- New and modified capability names are exact.
- Each behavior change has a delta spec; `skip_specs` is used only for no-behavior changes.

## Specs

- Requirements are observable, normative, and testable.
- Every Requirement has one or more `#### Scenario:` blocks.
- Normal, error, boundary, authorization, retry, idempotency, and compatibility scenarios are included when relevant.
- MODIFIED requirements contain the full updated block.
- REMOVED requirements include reason and migration.
- No unnecessary implementation details are present.

## Design

- As-Is and To-Be are consistent with impact analysis and specs.
- Decisions include rationale and alternatives.
- Data/control flow, transaction boundaries, failures, retries, and concurrency are addressed.
- Migration, deployment, rollback, observability, and security are addressed when relevant.
- Public test seams and test strategy are explicit.
- No open question can silently change specs or tasks.

## Tasks

- Review is approved before tasks are actionable.
- Tasks are vertical, independently verifiable, dependency-ordered, and context-sized.
- Each task traces to behavior and contains verification and done criteria.
- Wide refactors use Expand → Migrate → Contract.
