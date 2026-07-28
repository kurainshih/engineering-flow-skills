# Impact Scan Checklist

Use repository conventions first. For a Java/Spring project, commonly inspect:

## Entry and orchestration

- REST controllers and request/response models
- application services and transaction boundaries
- validation, authorization, exception mapping, and error contracts

## Persistence and data

- repositories, Mapper interfaces, Dynamic SQL, and Mapper XML
- DDL/DML migrations, indexes, constraints, sequences, and existing-data assumptions
- generated-code configuration; do not edit generated output directly

## Distributed behavior

- Kafka or other consumers/producers
- Quartz or other scheduled jobs
- Redis caches, locks, expiry, and invalidation
- external clients, timeout, retry, circuit-breaker, and compensation behavior

## Operations

- `application*.yml`, environment bindings, feature flags, and secret references
- health checks, metrics, logs, tracing, deployment order, and rollback

## Tests and evidence

- closest behavior tests at the highest public seam
- integration-test infrastructure and test containers
- fixtures, builders, database cleanup, and clock or scheduler controls
- single-test, module-test, full-test, and build commands

For other stacks, map these concerns to equivalent boundaries rather than forcing Spring terminology.
