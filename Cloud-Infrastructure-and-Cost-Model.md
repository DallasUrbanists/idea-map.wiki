# Cloud infrastructure and cost model

Use isolated development/test/production identifiers and credentials; do not reuse or modify v1 production resources. Manage resource definitions and bootstrap/state ownership reproducibly. GitHub Actions builds reviewed containers and deploys through short-lived workload identity where supported.

| Service | Purpose | Principal cost drivers |
| --- | --- | --- |
| Firebase Hosting | CDN assets and routing | Storage, transfer, cache hit rate |
| Cloud Run web/worker | Nuxt SSR/API and asynchronous tasks | Request/instance CPU and memory usage, duration, concurrency, minimum instances and egress |
| Neon/PostGIS | Authoritative relational/geospatial store | Compute-active time, selected plan, storage, history and transfer; not simply SQL operation count |
| Firestore | Real-time projections | Document reads/writes, reconnects, listener fan-out and storage |
| Cloud Tasks/Scheduler | Durable dispatch and repair | Operations, scheduled jobs and handler usage |
| Cloud Storage | Uploads, previews and backups | Stored bytes, operations, retention and transfer |
| Resend | Transactional/opt-in email | Selected plan, volume and delivery management |
| Gemini / Maps | AI and geographic services | Tokens, request type, volume, quotas and caching |

This is a cost model, not a price quote. Record current provider prices, free-tier assumptions, regions, concurrency, payload sizes and monthly usage scenarios before provisioning. Budget alerts are warnings, not spending caps. Set resource maximums, provider quotas and application limits deliberately; model listener fan-out and media transfer separately.

Start Cloud Run at minimum instances zero, with bounded maxima. Cold starts may combine application startup, database resume and upstream latency; measure realistic end-to-end behavior rather than promise a maximum. Keep static assets cacheable. Initial public anonymous HTML cache target is 60 seconds; session/private responses are private,no-store. Validate Firebase's __session forwarding and CDN behavior. Avoid caching private responses or exposing moderation state through social metadata.

Deploy and rollback are separate reviewed operations. Operational acceptance includes authenticated worker invocation, migration compatibility, daily backup and restoration to a clean environment.
