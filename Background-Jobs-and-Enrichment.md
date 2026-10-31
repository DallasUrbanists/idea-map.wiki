# Background jobs and enrichment

An accepted submission transaction saves the idea and an outbox record. A dispatcher publishes authenticated Cloud Tasks. Handlers persist attempt state and are idempotent: delivery can repeat and a timeout does not prove the previous attempt failed. Use deterministic job identities, bounded retry/backoff, provider quotas and safe deduplication. Hourly reconciliation repairs unpublished outbox rows and stranded work.

Jobs include summary generation, geographic boundaries, representatives, recommended actions, street diagrams, Streetmix, moderation, previews, notifications and cleanup. Treat dependencies as a graph rather than one long request. Save each result with source/version/provenance and expose progress without leaking private content.

Generate the first summary only after durable idea save, without direct user editing of the summary. Interpretation-dependent enrichment waits for accepted summary; abandoned clarification remains pending indefinitely unless product policy is explicitly changed. Location-only acquisition may proceed independently. Regeneration after accepted-summary changes invalidates stale dependent results safely.

Neighborhood/district resolution must record geographic dataset source, licensing, revision and containment rules. Representative lookup needs jurisdiction/office/provider provenance and freshness. Recommended actions must distinguish sourced links from generated suggestions, retain provenance and handle unavailable/unsafe outputs. UI display and saved actions/representatives are separate Project 05 work.

Use per-provider timeouts and structured status, a visible failed/escalated state and controlled replay tools. Do not keep unlimited payloads or sensitive text in task URLs/logs. See [moderation](Moderation-and-Publication), [summary journey](Summary-Clarification-Journey) and [package boundaries](Package-Boundaries-and-Releases).
