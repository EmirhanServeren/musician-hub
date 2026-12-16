# Conventions

## Language

- Chat language (interviews, sessions): English
- Document language (docs/, specs, plans, ADRs, review and verify reports): English
- Identifiers, comments, branches, commits and handoffs use English. Keep ANEW field labels, headings and status values verbatim.
- Localize every client including admin, system messages, email and notifications in English, Turkish and German. Support international addresses, phone numbers and locale formatting.

## Language & framework versions

LTS-first bootstrap pins. These are target versions pending a reproducible build. Verify the actual dependency graph and security advisories at PLAN, commit wrappers and lockfiles at BUILD. Managed services control patch rollout. Review major upgrades explicitly.

| Area | Baseline and release references |
|---|---|
| JVM | [JDK 25.0.5](https://www.oracle.com/java/technologies/downloads/), [Maven 3.9.16](https://maven.apache.org/download.cgi), [Spring Boot 4.2.0](https://docs.spring.io/spring-boot/system-requirements.html), [Modulith 2.2.0](https://spring.io/projects/spring-modulith). Use managed versions for Hibernate, Flyway and jOOQ. |
| Web | [Node 24.24.0 LTS](https://nodejs.org/en/download/archive/v24), [Next.js 16.5.2](https://github.com/vercel/next.js/releases/tag/v16.5.2), [React 19.3.0](https://react.dev/versions), [TypeScript 7.0.2](https://github.com/microsoft/TypeScript/releases/tag/v7.0.2) |
| Workspace | [pnpm 12.29.0](https://github.com/pnpm/pnpm/releases/tag/v12.29.0), [Turborepo 2.11.15](https://github.com/vercel/turborepo/releases) |
| Mobile | [Flutter 3.50.0](https://docs.flutter.dev/release/whats-new) with bundled [Dart 3.14](https://dart.dev/resources/language/evolution) |
| Data | [Cloud SQL PostgreSQL 17 and PostGIS 3.6.4](https://docs.cloud.google.com/sql/docs/postgres/release-notes), [Memorystore Redis 7.2](https://docs.cloud.google.com/memorystore/docs/redis/supported-versions) |
| Infrastructure | [Keycloak 26.8.3](https://www.keycloak.org/downloads), [RabbitMQ 4.4.2](https://www.rabbitmq.com/release-information), [Terraform 1.17.3](https://releases.hashicorp.com/terraform) |

## Naming

PascalCase types and React components, camelCase Java methods and JSON keys, snake_case Dart filenames and SQL identifiers, plural tables and plural kebab-case REST resources. Environment names and error codes use UPPER_SNAKE_CASE. See docs/git.md for commits.

## Error handling

Return RFC 9457 problem details with type, title, HTTP status, stable code, safe detail, traceId and relevant field errors. Clients translate codes. Never expose stack traces, credentials or database internals.

## Data rules

Generate UUID v7 business IDs, store PostgreSQL UUIDs and serialize as strings. Use Java Instant and TIMESTAMPTZ for absolute time, ISO 8601 with offset on the wire. Persist location IANA zone separately. Weekly hours use local weekday/time. Show the studio clock first.

## Known traps

- During clock transitions, local hours may repeat or disappear. Test both transitions and overnight closures with an injected clock.
- Scheduler delays cannot prolong a hold. Recheck its deadline inside the booking transaction.
- Profile switches must isolate cached data and reject stale authorization. Never derive grants from client selection.

## Enforced by tooling

No application checks active yet. Activate lint, types, contract checks, boundaries and coverage through scripts/check in the walking skeleton and subsequent approved slices.
