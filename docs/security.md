# Security

## Secrets

Use ignored local environment files and environment-specific Google Secret Manager secrets. Use least privilege, CI secret scanning, short-lived workload identities and documented rotation.
- Secrets never enter the repo, specs, prompts, or chat. `.env` is gitignored; provide `.env.example`.
- Agents never print secret values, even when debugging.

## Input & output
Validate all request fields and media contents, sizes and decoded dimensions. Escape output by context. Use parameterized SQL. Protect private media, guest contacts and reservation details. Strip photo metadata. Keep credentials, tokens and unnecessary personal data out of logs.

## AuthN / AuthZ
Keycloak manages email/password, Google and Apple login, email verification and recovery. Require verified email before any authenticated action. Public discovery remains open. Permit multiple sessions, listing and revoking one or all. Require MFA for Platform Admins and Studio Account Admins including on elevation. Optional for others.

Spring Security validates tokens. Default deny. Check session, suspension, current membership, action, resource and selected profile server-side. Never delegate studio deletion. Restrict administrative recovery and enforce the deletion and suspension rules in docs/domain.md.

Audit authentication, privilege, membership, booking, schedule, policy, moderation, deletion, recovery, post and interaction events. Record actor, profile, target, time, action and relevant changes. Limit audit access and minimize personal data. Determine retention before collecting live data.

## Dependencies
Prefer maintained existing libraries. Require documented rationale, compatibility and license checks, version pins, vulnerability scans and independent review. Block release on unresolved critical vulnerabilities. Human approval for sensitive data processing and significant license obligations.

## Review lens
Security is a mandatory dimension of every independent review (see `prompts/review.md`), not a
separate afterthought phase.
