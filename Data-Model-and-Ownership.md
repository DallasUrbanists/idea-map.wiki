# Data model and ownership

Neon is authoritative for ideas, revisions, author contacts, account ownership, submission counters, moderation, summary conversations, jobs/outbox, discussion, likes, follows, notifications and aggregate analytics. Persist durable state before acknowledging success. Validate input at the server boundary and return stable identifiers and versioned state.

Represent moderation/publication, summary confirmation and enrichment execution as separate state machines. An idea may be saved privately while its summary is pending. Published projections are derived from approved content; removal and revision approval must propagate through HTML, search, Firestore and media previews.

Email text is not proof of ownership. Match normalized addresses through a documented normalization rule; avoid provider-specific alias assumptions. Claim guest submissions only after control of the address is verified. Make claims idempotent and audited; preserve original authorship/history and prevent competing claims. Anonymous browser/session identity is distinct from a registered account.

Use unique constraints and transactions for guest quotas, idempotency keys, likes, follows and view deduplication. Sensitive contact information belongs in private fields/tables, never a public projection. Define deletion, retention and orphan-media cleanup; log identifiers and transition results without leaking content or tokens.

Migrations are reviewed, repeatable and tested with realistic data. Back up before destructive schema/data changes. Define connection pooling and budgets across autoscaled containers; use PostGIS indexes and inspect query plans for geographic lookups.
