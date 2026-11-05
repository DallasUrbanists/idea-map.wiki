# Deployment, recovery and operations

Use separate environments, least-privilege identities and reviewable infrastructure plans. Build pinned container images, scan relevant dependencies and preserve traceability from deployment to commit. Database migrations must be compatible with deployment/rollback order and avoid assuming that rolling back application code reverses data changes.

Observe request latency/errors, queue age/retries, outbox repair, provider failures, moderation backlog, projection lag, database connections, media growth and spend. Use structured identifiers and sanitized errors; avoid logging email tokens, private submissions or provider keys.

Create daily database backups and document Neon restore/history capabilities for the selected plan. Store backup artifacts with encryption, restricted access, retention and recovery metadata. Backups are accepted only after restoring to a clean environment and checking representative records, media references and jobs. Record recovery point/time objectives and evidence.

Runbooks cover broken deployments, migration failures, provider outage, runaway queues/fan-out, leaked credentials, moderation abuse, stale projections and media failures. Use replay/deduplication controls and audit dangerous administrative actions.

Before pilot: demonstrate rollback, restore, private-content isolation, quota/cost controls, social previews, mobile/accessibility and draft survival. Before v1 retirement: validate data counts/IDs, asset permissions, old URL continuity, browser-local migration limitations, coexistence and a reversible cutover.

### Open MVP beta operations

Beta operators need named report/removal and recovery owners, a tested posting
pause procedure, bounded provider/resource use, useful health/error signals and
an isolated rollback/restore rehearsal. The accepted targets remain at most
24 hours of data loss and 24 hours of recovery, and restores must not republish
removed content.

The beta uses no-store responses for real public content until effective
invalidation is accepted. Optional moderation/enrichment processing remains
disabled unless its own review and operational requirements are met.

The production destination is mapmy.town and staging remains staging.ideam.app.
These names do not establish that the beta is live or authorize deployment,
credentials, permissions or changes to the existing service.
