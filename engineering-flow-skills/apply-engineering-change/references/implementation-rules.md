# Implementation Rules

## Scope and safety

- Follow repository Agent instructions and approved artifacts.
- Keep edits minimal to the current vertical task.
- Do not add dependencies, broad refactors, credentials, production configuration, or production SQL without explicit approval.
- Do not edit generated code unless repository policy explicitly permits it.
- Never commit or push automatically.

## Java and Spring

- Prefer existing REST, application-service, consumer, or job seams.
- Preserve transaction boundaries and exception contracts.
- Verify Spring context and dependency injection when adding components, jobs, configuration, or conditional beans.
- Use the repository's Java version, build tool, test framework, and naming conventions.

## MyBatis and database

- Use existing Generator or Dynamic SQL conventions for simple CRUD and conditions.
- Use the established Custom Mapper/XML path for complex JOIN, CTE, JSONB, LATERAL, or reporting queries.
- Verify DDL/DML ordering, constraints, indexes, existing data, permissions, rollback, and repeat execution.
- Never hand-edit generated output when regeneration is the project convention.

## Testing

- Agree on the public seam before writing tests.
- Run one failing test before implementation.
- Use independent expected values from the spec or worked examples.
- Run focused tests frequently, related module tests after a slice, and the full required suite once at the end.
- Record commands and distinguish tests, build-only validation, and skipped checks.

## Distributed and scheduled work

- Verify timeout, retry, idempotency, duplication, compensation, and observability.
- For jobs, verify application-context startup, job construction, injection, trigger conditions, failure handling, and repeated execution.
- For external APIs, cover success, invalid data, timeout, 4xx, 5xx, and retry/compensation behavior as applicable.
