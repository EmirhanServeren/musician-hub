# Architecture

## System overview

Musician Hub is a monorepo with a single Spring Boot modular monolith. Spring Modulith enforces boundaries while keeping room reservations in one transactional system. Web and Flutter clients offer the same features. Platform administration has a dedicated web application.

| Path | Responsibility |
|---|---|
| apps/backend | Java, Maven Wrapper, Spring Security, Modulith and Flyway |
| apps/web, apps/admin | Independently deployed Next.js, React and TypeScript apps with TanStack Query for server state and Zustand for UI state |
| apps/mobile | Flutter and Riverpod for iOS and Android |
| packages | Tailwind CSS and shadcn/ui components, shared design tokens and generated TypeScript and Dart clients |
| contracts/openapi | Versioned source contracts used before implementation |
| infrastructure | Terraform modules and environment configurations, Docker Compose for local services |

Use pnpm workspaces and Turborepo for TypeScript. Keep Maven and Flutter builds independent.

## Modules / components and ownership

| Module | Owns |
|---|---|
| identity | Keycloak subject mapping, access status and account lifecycle |
| profile | Personal identity, skills, visibility and active profile context |
| band | Membership, invitations and requests |
| studio | Locations, room definitions, equipment, team grants and operating policies |
| reservation | Exclusive calendar claims, closure conflicts, deadlines and transitions |
| discovery | Public search projections, PostGIS queries and Google Maps/Places integration |
| rating | Verified location ratings and separate external rating presentation |
| social | Posts, follows, comments, likes and blocks |
| media | Object references, ownership and image processing |
| notification | Profile inboxes, individual read state, email and reminders |
| administration | Moderation, reports, verification decisions and audit records |

## Communication rules

- Versioned JSON REST under /api/v1. Validate OpenAPI changes in CI for breaking changes and regenerate both clients.
- Presentation calls application use cases. Application coordinates transactions and domain rules. Infrastructure implements persistence and integrations. Use JPA/Hibernate for lifecycle writes and jOOQ for complex search, availability and reporting. PostgreSQL owns durable state.
- Use synchronous module APIs for immediate decisions. Reservation owns transactional conflict checks for both bookings and closure mutations. Pass identifiers and explicit DTOs. Use RabbitMQ events for asynchronous effects and Spring Scheduler for due work. Consumers must tolerate redelivery and stale reminders. Retain failed jobs and bound retries.
- Redis supports rate counters and selected public profile, equipment and discovery caches. Recheck privacy and authorization before serving projections.
- Provider-independent S3-compatible media storage with local MinIO. Store metadata in PostgreSQL. Asynchronously strip EXIF, normalize orientation and produce WebP variants at 256, 1080 and 2048 px from JPEG, PNG, WebP or HEIC (10 MB per image).
- Google Maps and Places support map, address and location lookup. Confirm provider terms before storing external data. Self-hosted SMTP serves Keycloak and application mail. Verify [GCP mail egress](https://docs.cloud.google.com/compute/docs/tutorials/sending-mail) before provisioning. Use Mailpit locally.

## Forbidden dependencies (make them testable)

Forbid cycles, cross-module internal types, repositories, entity access and direct reads or writes of another module's tables. Discovery consumes published projections. Administration invokes owning APIs. Domain excludes presentation and infrastructure types. Controllers cannot access repositories. Enforce with Modulith and ArchUnit plus review of SQL ownership.

## Deployment

Isolate local, development, staging and production data, credentials, storage and identity settings. GCP hybrid targets Cloud Run for stateless apps, Cloud SQL with PostGIS, Memorystore, Compute Engine for persistent workers and RabbitMQ, Artifact Registry and Secret Manager. Confirm Keycloak placement, object storage compatibility and SMTP feasibility during provisioning. Use Terraform per environment. Export OpenTelemetry traces, metrics and structured correlated logs to Google Cloud Observability. Maintain alerting and separate restricted audit storage.

## Deliberately out of scope

Payments, pricing, equipment allocation, direct messaging, written reviews, recommendations, videos, audio, stories, reposts, marketplace, recruitment and creative service transactions are outside this release.
