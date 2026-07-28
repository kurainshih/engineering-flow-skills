# Verification Checklist

## Traceability

- Every Requirement has Scenario coverage.
- Every Scenario maps to one or more tasks.
- Every completed task maps to implementation evidence.
- Every observable behavior maps to a test or explicit validation.
- No implemented behavior falls outside approved scope without an artifact update.

## Tests and build

- Focused tests pass.
- Related module tests pass.
- Required integration or context-startup tests pass.
- Full required test suite passes.
- Build verification passes without presenting skipped tests as tested behavior.

## Database

- DDL/DML order, constraints, indexes, permissions, and existing data are safe.
- Migration and rollback are defined and repeat execution is understood.
- Generated-code policy is followed.

## Scheduler, messaging, and integration

- Components construct and inject correctly at runtime.
- Trigger, retry, timeout, duplication, idempotency, failure, and compensation paths are covered.
- External success, invalid data, 4xx, 5xx, and timeout behavior are covered as applicable.

## Design and standards

- Implementation follows approved decisions and repository architecture.
- Transaction and consistency boundaries match design.
- Error handling and observability are adequate.
- Tests verify public behavior without private-method or implementation coupling.
- Duplicated code, speculative generality, shotgun surgery, and other significant smells are reported as judgment calls unless a repository standard makes them hard violations.

## Archive readiness

- Review is approved.
- No Critical finding remains.
- Warnings are resolved or explicitly accepted.
- Delta specs are ready for an idempotent intelligent merge into main specs.
