# Architecture and technology decisions

Planning baseline: Vue + Nuxt + TypeScript, pnpm workspace, supported Node LTS, project-owned scoped CSS and design tokens, Reka interaction primitives and Storybook. No Tailwind requirement. Pin compatible versions when bootstrapping rather than freezing unverified versions in this plan.

Firebase Hosting serves static assets at the edge and forwards SSR/API routes to a Cloud Run web container. Nuxt renders public idea metadata for social crawlers. A separate authenticated Cloud Run task handler performs asynchronous work. Both live in the same full-stack monorepo with shared contracts and independently reusable packages.

Neon PostgreSQL with PostGIS is authoritative; Drizzle supplies typed schema and reviewed SQL migrations. Firebase Authentication handles accounts. Firestore holds narrowly scoped real-time projections, not a second authoritative content database. Cloud Tasks plus a transactional outbox supplies background dispatch, with hourly repair/reconciliation. Google Cloud Storage holds media and backup artifacts; Resend delivers transactional email; Gemini produces structured summaries/enrichment; Google Maps supplies map experiences.

Native Nuxt and Storybook are the default development path. Containers provide supporting services and production images; a documented Docker-only fallback supports contributors who need it. Production is containerized from the start without forcing hot-reload file watching through a container mount.

Architecture decisions must document context, alternatives, decision, costs and operational consequences. Change this baseline through reviewed decision records linked to affected issues. Resolve provider versions, moderation thresholds, resource sizing and geographic dataset selection during their implementation issues.

Security boundaries: server-only provider credentials, explicit authorization on every mutation, untrusted generated text treated as data, schema validation, upload constraints, SSRF protection for remote media, and no public exposure of drafts or private emails.
