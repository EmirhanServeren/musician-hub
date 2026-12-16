# Domain

Musician Hub connects musicians, producers, studios, engineers and creative businesses worldwide. The first release focuses on studio reservations and a basic social feed.

## Ubiquitous language

| Term | Meaning |
|---|---|
| Account | One person's authenticated identity across devices. |
| Profile | The personal, band or studio identity acting in a session. |
| Studio | A verified business brand with one or more locations. |
| Location | A branch with its own address, coordinates, time zone and rooms. |
| Room | The exclusive resource reserved for a continuous time interval. |
| Hold | Temporary exclusive claim while studio approval is pending. |
| External reservation | Staff-entered booking for a guest without a required account. |
| Platform Admin | Operator of the web moderation and account administration portal. |

## Business rules

### Identity and discovery

1. One login has one personal profile with multiple professions, instruments and skills. Users switch among it and their bands and studios. Each device/session remembers its selection independently.
2. Bands have equal members. Any member can edit the profile, invite users, accept or reject join requests, remove another member, delete the band, manage posts and manage any band booking. Joining requires accepting an invitation or approval of a request. No member vote or separate band admin.
3. Bands default to public. Personal and band profiles can be private. Private profiles are absent from discovery. Private bands accept invitations only. Visibility does not restrict booking eligibility.
4. Anyone registered can prepare a studio. Platform approval is required for public listing and customer bookings. Require name, description, address, map pin, phone, email, operating hours and at least one configured room. Photos are optional. Remind administrators when missing. Public contacts can include WhatsApp and social links.
5. Studio Account Admins control all locations. They assign individual rights to team members across all locations, including calendar, reservation actions, guest details, rooms, closures, settings, profile, team and social management. Only the Studio Account Admin or Platform Admin can delete the studio.
6. Preserve filters across map and list views. Show approved locations at exact coordinates and public bands and musicians by town. Filter studios by location, distance, date, continuous availability, room type, capacity, equipment, amenities and accessibility.
7. Catalog categories allow custom entries, brand, model, quantity, details and optional building or room assignments. Equipment is descriptive only. No inventory holds.
8. After a completed reservation, customers can give the location 1–5 stars. Show native and Google scores and counts separately. No written reviews.

### Time and reservations

9. Locations inherit studio booking policies with individual overrides. Weekly studio hours support location schedules and room overrides. Date-range closures including vacations take priority. Block closure activation until all conflicting reservations and holds are manually resolved.
10. Individuals and bands choose start and end in 15-minute increments with optional notes. Allow overnight bookings and adjacent sessions without buffers. No fixed packages or studio duration limits. Show location time first and also customer time when different.
11. Every customer request requires staff approval. A pending request exclusively holds its interval. Approval confirms it. Rejection requires a category and allows an explanation. Expiration, withdrawal or rejection frees the hold. Pending requests can always be withdrawn.
12. Approval windows are 1, 2, 4 or 12 hours (default 2). Studios choose continuous elapsed time or operating hours excluding closures. Expire at the earlier of the deadline or session start. Show the deadline before submission.
13. Minimum lead time choices are 30 minutes or 1, 2, 4, 12, 24 hours. Maximum advance periods are 7, 14, 30, 60, 90 or 180 days (default 30).
14. A shared 1, 2, 4, 12, 24 or 48 hour cutoff governs direct customer cancellation and change requests. Afterward contact the studio. Studio cancellation before start requires a reason, retained in history and communicated to the customer.
15. Hold a proposed replacement while preserving the original confirmation. Approval atomically switches slots. Rejection, withdrawal or expiry releases only the replacement claim, including when intervals overlap.
16. Authorized staff can directly confirm an external reservation with guest name, optional contact and private notes. Apply the same calendar conflict checks. No pricing, quotations, deposits, payments or refunds in the application.
17. Send reservation events in-app and by email to the individual or all band members and authorized reservation staff. Remind customers 24 and 2 hours before confirmed bookings. Skip past reminders, suppress cancelled ones and recalculate on rescheduling.

### Community

18. All profile types can publish, follow and interact. Studio permissions separately cover publishing, editing/deleting, reactions/comments, follower management and blocking. Public follows are immediate. Private follows require approval, including via direct links.
19. Following shows own and followed posts. Explore shows public posts with location and profile filters. Both are newest first. Posts support text (2,200 characters), up to five photos or both. Allow edits, photo replacement/reordering and deletion. Preserve engagement on edit and show an edited indicator.
20. Allow unlimited nested, collapsible replies. Sort siblings by most likes. Each profile can like/unlike each post or comment once. No downvotes. Profile-level blocking removes follows and prevents mutual discovery and social interaction without cancelling reservations. No muting.
21. Reports on profiles, posts and comments go to manual platform review. No automatic removal based on counts. Audit all posts and interactions.
22. Follow events, likes, comments and replies trigger in-app notifications only. Each profile has an inbox with cross-profile badges and per-user read state. Respect staff permissions.

### Lifecycle

23. Personal deletion first requires transfer or deletion of owned studios. Immediately hide/deactivate, revoke sessions, cancel upcoming personal reservations regardless of cutoff, withdraw pending requests and leave bands. Other members retain band bookings. Delete a band automatically when its last member leaves through account deletion.
24. Band or studio deletion hides the profile, cancels upcoming bookings, withdraws pending requests, releases slots and notifies affected parties. Studio deletion requires confirmation and a reason. Deletion has a 30-day recovery period before purge or anonymization subject to retention requirements. Recovery never reinstates cancelled bookings.
25. Platform Admins can delete any account/profile with explicit confirmation, reason and audit record. Only they can recover administratively deleted accounts. Temporary or indefinite suspension cancels the suspended profile's upcoming bookings, releases holds, notifies participants and prevents new requests. Personal suspension blocks delegated access without suspending shared profiles. Reinstatement leaves cancellations intact.

## Key domain invariants

- Never double-book a room. Serialize conflicting writes and enforce non-overlap in PostgreSQL over half-open intervals [start, end). Include pending claims and external bookings. Never rely on cached availability.
- Record the real actor and active profile. Check current authority on every operation. Shared identity never grants access to an unrelated profile.
- No instant customer bookings. No disclosure of guest information on public calendars.

## Sensitive areas

Authentication, authorization, deletion, personal data/privacy, reservation integrity, administrative privileges and database migrations. Declare each applicable `Sensitive area:` in specs. Human gates, independent re-review and deliberate-break proof follow workflows/README.md.
