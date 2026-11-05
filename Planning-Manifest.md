# Planning manifest

Machine-readable source for the initial approved backlog. The issue index links the published implementation work; this snapshot preserves acceptance criteria and dependency keys.

The initial backlog records the earlier private-alpha/public-pilot sequence.
The open MVP beta uses the narrower acceptance and dependency changes linked
from [Roadmap and Milestones](Roadmap-and-Milestones). Full moderation and
later feature requirements remain tracked separately; no initial backlog
entry constitutes evidence of implementation or launch readiness.

```json
{
  "projects": [
    {
      "id": "01",
      "name": "Cloud Platform and Operations",
      "title": "Idea Map v2 — 01 Cloud Platform and Operations",
      "wiki": "Cloud-Infrastructure-and-Cost-Model"
    },
    {
      "id": "02",
      "name": "Application Foundation and Quality",
      "title": "Idea Map v2 — 02 Application Foundation and Quality",
      "wiki": "Architecture-and-Technology-Decisions"
    },
    {
      "id": "03",
      "name": "Developer Experience and AI Assistance",
      "title": "Idea Map v2 — 03 Developer Experience and AI Assistance",
      "wiki": "Developer-Setup-and-Troubleshooting"
    },
    {
      "id": "04",
      "name": "Design System and Accessibility",
      "title": "Idea Map v2 — 04 Design System and Accessibility",
      "wiki": "Design-System-and-Storybook"
    },
    {
      "id": "05",
      "name": "Maps, Browsing and Saved Content",
      "title": "Idea Map v2 — 05 Maps, Browsing and Saved Content",
      "wiki": "V1-Capability-and-Migration-Matrix"
    },
    {
      "id": "06",
      "name": "Accounts, Submissions and Moderation",
      "title": "Idea Map v2 — 06 Accounts, Submissions and Moderation",
      "wiki": "Accounts-and-Guest-Submissions"
    },
    {
      "id": "07",
      "name": "Summary Clarification and Enrichment",
      "title": "Idea Map v2 — 07 Summary Clarification and Enrichment",
      "wiki": "Background-Jobs-and-Enrichment"
    },
    {
      "id": "08",
      "name": "SVG Street Diagram Package",
      "title": "Idea Map v2 — 08 SVG Street Diagram Package",
      "wiki": "Package-Boundaries-and-Releases"
    },
    {
      "id": "09",
      "name": "Streetmix Generator Package",
      "title": "Idea Map v2 — 09 Streetmix Generator Package",
      "wiki": "Package-Boundaries-and-Releases"
    },
    {
      "id": "10",
      "name": "Community, Real-Time and Analytics",
      "title": "Idea Map v2 — 10 Community, Real-Time and Analytics",
      "wiki": "Real-Time-Delivery-and-Notifications"
    },
    {
      "id": "11",
      "name": "TV, Presenter and Audience Experiences",
      "title": "Idea Map v2 — 11 TV, Presenter and Audience Experiences",
      "wiki": "V1-Capability-and-Migration-Matrix"
    },
    {
      "id": "12",
      "name": "Migration and Launch",
      "title": "Idea Map v2 — 12 Migration and Launch",
      "wiki": "V1-Capability-and-Migration-Matrix"
    }
  ],
  "tasks": [
    {
      "key": "01.env",
      "area": "01",
      "title": "[P01] Define isolated environments, IAM and pilot spending controls",
      "milestone": 3,
      "deps": [],
      "criteria": [
        "Separate production identifiers and credentials from local/test data",
        "document resource inventory, least-privilege runtime/build identities and spending alerts",
        "budget includes Firebase transfer, Neon, email, AI and real-time fan-out."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "01.iac",
      "area": "01",
      "title": "[P01] Establish reproducible infrastructure configuration",
      "milestone": 3,
      "deps": [
        "01.env"
      ],
      "criteria": [
        "Version infrastructure definitions, state handling and bootstrap procedure",
        "show a reviewable plan before provisioning",
        "document imports, teardown exclusions and resource ownership without touching v1 infrastructure."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "01.hosting",
      "area": "01",
      "title": "[P01] Configure Firebase Hosting routes and public SSR caching",
      "milestone": 3,
      "deps": [
        "02.nuxt",
        "01.iac"
      ],
      "criteria": [
        "Serve assets through Hosting and route SSR/API requests to Cloud Run",
        "cache anonymous public HTML initially for 60 seconds",
        "private/session responses use private,no-store",
        "demonstrate __session forwarding, crawler metadata and invalidation behavior."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "01.run",
      "area": "01",
      "title": "[P01] Deploy web and task-handler containers through GitHub Actions",
      "milestone": 3,
      "deps": [
        "02.nuxt",
        "03.ci",
        "01.iac"
      ],
      "criteria": [
        "Build immutable images into Artifact Registry",
        "request-based Cloud Run web and worker start at zero minimum instances",
        "use environment-scoped deployment identities, health metadata, controlled production promotion and rollback."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "01.neon",
      "area": "01",
      "title": "[P01] Configure Neon PostgreSQL, PostGIS and connection budgets",
      "milestone": 3,
      "deps": [
        "02.db",
        "01.env"
      ],
      "criteria": [
        "Choose nearby app/database regions, enable PostGIS and pooled runtime connections",
        "use direct connections where migrations require them",
        "cap Cloud Run scaling and pools to database capacity",
        "measure cold and warm behavior."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "01.tasks",
      "area": "01",
      "title": "[P01] Provision Cloud Tasks, Scheduler and authenticated worker invocation",
      "milestone": 3,
      "deps": [
        "02.outbox",
        "01.run"
      ],
      "criteria": [
        "Create bounded retry/concurrency queues, OIDC-authenticated private handlers and hourly outbox repair",
        "schedule six-hour holds without running a server",
        "record retries, failed deliveries and recovery procedure."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "01.storage",
      "area": "01",
      "title": "[P01] Configure media storage, credentials and transactional email delivery",
      "milestone": 3,
      "deps": [
        "01.env",
        "02.api"
      ],
      "criteria": [
        "Private unapproved uploads, public approved/versioned previews and short-lived signed upload URLs work",
        "configure Secret Manager and Resend sending domain/SPF/DKIM/DMARC",
        "document temporary media cleanup and delivery webhooks."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "01.ops",
      "area": "01",
      "title": "[P01] Implement monitoring, daily backups, restore and rollback runbooks",
      "milestone": 3,
      "deps": [
        "01.neon",
        "01.run"
      ],
      "criteria": [
        "Monitor availability, queue/outbox age, disk/storage growth, email failures and cost",
        "export encrypted daily DB backups with 14 daily and 8 weekly retention",
        "verify <=24-hour target data loss and four-hour recovery on replacement infrastructure."
      ],
      "wiki": "Cloud-Infrastructure-and-Cost-Model",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "02.workspace",
      "area": "02",
      "title": "[P02] Bootstrap TypeScript and pnpm workspace boundaries",
      "milestone": 2,
      "deps": [],
      "criteria": [
        "Create apps/web, apps/worker and focused packages",
        "pin supported Node LTS and package manager",
        "enforce server/browser import boundaries and a committed lockfile",
        "preserve Apache-2.0 notices and record dependency selection."
      ],
      "wiki": "Architecture-and-Technology-Decisions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "02.nuxt",
      "area": "02",
      "title": "[P02] Establish Nuxt SSR, server routes and runtime configuration",
      "milestone": 2,
      "deps": [
        "02.workspace"
      ],
      "criteria": [
        "Use Vue/Nuxt/TypeScript with server-rendered public idea pages and same-origin APIs",
        "isolate browser-only maps and speech code",
        "keep secrets out of browser bundles",
        "provide health and structured error responses."
      ],
      "wiki": "Architecture-and-Technology-Decisions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "02.db",
      "area": "02",
      "title": "[P02] Establish Drizzle schema, SQL migrations and ownership model",
      "milestone": 2,
      "deps": [
        "02.workspace"
      ],
      "criteria": [
        "Model internal users/Firebase identities, guest submissions, email claims, moderation revisions, jobs, content and audit references",
        "provide clean bootstrap and forward migrations",
        "verify PostGIS and ownership indexes against local PostgreSQL."
      ],
      "wiki": "Architecture-and-Technology-Decisions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "02.api",
      "area": "02",
      "title": "[P02] Define validated API contracts and authorization boundaries",
      "milestone": 2,
      "deps": [
        "02.nuxt",
        "02.db"
      ],
      "criteria": [
        "Document public/private DTOs and validation, pagination, error and idempotency conventions",
        "authorize every mutation in Cloud Run",
        "private author emails, pending media and moderator-only data never enter public responses."
      ],
      "wiki": "Architecture-and-Technology-Decisions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "02.outbox",
      "area": "02",
      "title": "[P02] Implement transactional outbox and idempotent task execution",
      "milestone": 3,
      "deps": [
        "02.api"
      ],
      "criteria": [
        "Commit domain changes and outgoing job intents atomically",
        "dispatch before response where possible and repair hourly",
        "stable job/event keys, content revisions and bounded retries prevent stale/duplicate side effects",
        "no continuous PostgreSQL polling."
      ],
      "wiki": "Architecture-and-Technology-Decisions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "02.quality",
      "area": "02",
      "title": "[P02] Establish test ownership, accessibility checks and focused validation",
      "milestone": 2,
      "deps": [
        "02.workspace"
      ],
      "criteria": [
        "Use Vitest/package tests, real PostgreSQL integration tests, Storybook interaction/accessibility checks and a small essential Playwright set",
        "each test identifies its distinct risk and lowest useful layer",
        "do not copy v1's hundreds of tests or regenerate visual baselines to hide failures."
      ],
      "wiki": "Architecture-and-Technology-Decisions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "02.release",
      "area": "02",
      "title": "[P02] Establish independent package versions and application releases",
      "milestone": 2,
      "deps": [
        "02.workspace",
        "02.quality"
      ],
      "criteria": [
        "Define package exports, builds, semver/changelogs and independent npm publishing",
        "app+package API changes fit one PR",
        "release notes describe shipped behavior",
        "document compatibility and rollback requirements."
      ],
      "wiki": "Architecture-and-Technology-Decisions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.dev",
      "area": "03",
      "title": "[P03] Create native Nuxt and Storybook development with Docker dependencies",
      "milestone": 2,
      "deps": [
        "02.workspace"
      ],
      "criteria": [
        "Default editing runs Nuxt/Storybook natively",
        "Compose supplies PostgreSQL/PostGIS, emulators and mocks",
        "separate host/container node_modules and caches",
        "offer Docker-only fallback and cross-platform start/status/stop commands without unrelated process termination."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.fixtures",
      "area": "03",
      "title": "[P03] Provide deterministic seeds, provider mocks and emulators",
      "milestone": 2,
      "deps": [
        "03.dev",
        "02.db"
      ],
      "criteria": [
        "A new contributor runs browse/submit/auth/jobs with synthetic data and no production credentials",
        "mock maps, Gemini, Streetmix, email, boundaries and representatives",
        "provider-backed mode is explicit and never a silent fallback."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.readme",
      "area": "03",
      "title": "[P03] Write project README and verified contributor quickstart",
      "milestone": 2,
      "deps": [
        "03.dev",
        "03.fixtures"
      ],
      "criteria": [
        "Explain product, selected stack, repository map, Apache license and links to Projects/wiki",
        "verify clean-checkout steps and expected URLs",
        "distinguish planned features from working capabilities and keep secrets out of examples."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.contrib",
      "area": "03",
      "title": "[P03] Write CONTRIBUTING and contribution/review workflow",
      "milestone": 2,
      "deps": [
        "03.dev",
        "02.quality"
      ],
      "criteria": [
        "Document setup, focused commands, issue selection, short branches/PRs, Storybook reuse, meaningful tests and review evidence",
        "include AI-assisted workflow and human accountability",
        "mark platform verification status honestly."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.agents",
      "area": "03",
      "title": "[P03] Create canonical agent guidance and harness entry points",
      "milestone": 2,
      "deps": [
        "03.contrib"
      ],
      "criteria": [
        "Add AGENTS.md and shared task-oriented guidance, thin CLAUDE.md and .github/copilot-instructions.md adapters",
        "include architecture, component reuse, no Tailwind, test budget, secret/deploy boundaries and preservation of user work",
        "avoid conflicting duplicated policy."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.harness",
      "area": "03",
      "title": "[P03] Document Codex, Claude Code, Copilot and VS Code onboarding",
      "milestone": 2,
      "deps": [
        "03.agents"
      ],
      "criteria": [
        "Use current official instructions to show installation/configuration, repository context loading and read-only first-task verification for each harness",
        "distinguish VS Code from its extensions",
        "provide generic/manual instructions for other harnesses and no requirement to use AI."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.ci",
      "area": "03",
      "title": "[P03] Establish GitHub contribution templates and focused CI",
      "milestone": 2,
      "deps": [
        "02.quality",
        "03.fixtures"
      ],
      "criteria": [
        "Provide issue/PR templates, required focused checks, dependency/security checks and lint/type/build validation",
        "containerize reproducible CI/browser checks while keeping native editing fast",
        "verify fork PRs without secrets and document branch/release gates."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "03.onboard",
      "area": "03",
      "title": "[P03] Verify contributor setup and agent instruction discovery",
      "milestone": 2,
      "deps": [
        "03.readme",
        "03.contrib",
        "03.harness",
        "03.ci"
      ],
      "criteria": [
        "Perform a fresh-checkout onboarding exercise on Windows and one supported Linux environment",
        "document unverified platforms",
        "confirm each documented harness loads correct guidance, makes a small reviewable change and runs relevant checks without cloud credentials."
      ],
      "wiki": "Developer-Setup-and-Troubleshooting",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "04.tokens",
      "area": "04",
      "title": "[P04] Define project-owned CSS tokens, themes and typography",
      "milestone": 2,
      "deps": [
        "02.workspace"
      ],
      "criteria": [
        "Establish semantic CSS custom properties for color, spacing, type, radius and motion",
        "light/dark/system themes and reduced motion have documented states",
        "no Tailwind or utility-class framework."
      ],
      "wiki": "Design-System-and-Storybook",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "04.reka",
      "area": "04",
      "title": "[P04] Evaluate and wrap Reka interaction primitives",
      "milestone": 2,
      "deps": [
        "04.tokens"
      ],
      "criteria": [
        "Assess dialog, popover, menu, select/combobox, tabs and other needed primitives for SSR, keyboard behavior and mobile layout",
        "flag Alpha APIs including Autocomplete before adoption",
        "use native controls for simple responsibilities."
      ],
      "wiki": "Design-System-and-Storybook",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "04.controls",
      "area": "04",
      "title": "[P04] Build foundational controls and form components",
      "milestone": 2,
      "deps": [
        "04.reka"
      ],
      "criteria": [
        "Provide buttons, fields, validation, toggles, status indicators and progress patterns with concise typed props/events/slots",
        "shared tokens and scoped CSS define styling",
        "realistic disabled/loading/error and accessibility states are documented."
      ],
      "wiki": "Design-System-and-Storybook",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "04.patterns",
      "area": "04",
      "title": "[P04] Build overlays, navigation and responsive layout patterns",
      "milestone": 2,
      "deps": [
        "04.reka",
        "04.controls"
      ],
      "criteria": [
        "Create consistent dialogs, trays, menus, notifications and page/navigation layouts",
        "focus trapping/restoration, keyboard/touch behavior, teleported styles and small-screen layouts work",
        "avoid one-off duplicated components."
      ],
      "wiki": "Design-System-and-Storybook",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "04.storybook",
      "area": "04",
      "title": "[P04] Publish organized component catalog and usage documentation",
      "milestone": 2,
      "deps": [
        "04.controls",
        "04.patterns"
      ],
      "criteria": [
        "Organize Foundations, Controls, Overlays, Ideas, Discussion and Submission patterns",
        "stories import production components, document contracts and show realistic states",
        "native Storybook is default and production catalog is static-hosted."
      ],
      "wiki": "Design-System-and-Storybook",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "04.a11y",
      "area": "04",
      "title": "[P04] Establish component review, accessibility and visual acceptance",
      "milestone": 2,
      "deps": [
        "04.storybook",
        "02.quality"
      ],
      "criteria": [
        "Check keyboard/focus, contrast, screen-reader labels, reduced motion and responsive states",
        "mark new patterns Draft until explicit review",
        "use focused assertions and reviewed visual evidence without all-stories device multiplication."
      ],
      "wiki": "Design-System-and-Storybook",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "04.product",
      "area": "04",
      "title": "[P04] Compose idea, discussion and clarification components",
      "milestone": 6,
      "deps": [
        "04.storybook",
        "04.a11y"
      ],
      "criteria": [
        "Provide reusable idea cards/details, like/follow states, comment composer/thread, notification inbox and summary-conversation patterns",
        "distinguish guest/owner/moderator states and pending/error/offline behavior."
      ],
      "wiki": "Design-System-and-Storybook",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.map",
      "area": "05",
      "title": "[P05] Rebuild persistent map workspace and navigation recovery",
      "milestone": 4,
      "deps": [
        "04.patterns",
        "02.nuxt"
      ],
      "criteria": [
        "Maintain one Google Map across browse, idea details and submit",
        "restore viewport, history and list position",
        "preserve drafts when trays close and saved submit step across refresh",
        "cover documented intentional restart-at-Locate behavior when entering Submit from Browse."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.search",
      "area": "05",
      "title": "[P05] Implement address search, geolocation and map settings",
      "milestone": 4,
      "deps": [
        "05.map"
      ],
      "criteria": [
        "Address autocomplete/reverse geocoding and permission/error handling work",
        "map controls expose streets/satellite and theme settings",
        "source queries and provider credentials remain correctly separated."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.markers",
      "area": "05",
      "title": "[P05] Rebuild markers, clusters, density and rail map overlays",
      "milestone": 7,
      "deps": [
        "05.map",
        "08.rail"
      ],
      "criteria": [
        "Support marker overlap/spiderfying, clustering, zoom-driven heatmap settings and persistent rail visibility/style settings",
        "avoid topology changes during pan and provide no-map fallback."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.browse",
      "area": "05",
      "title": "[P05] Implement map/list browsing, ordering and filters",
      "milestone": 4,
      "deps": [
        "05.map",
        "02.api"
      ],
      "criteria": [
        "Browse approved public ideas by map or list with distance/newest behavior and pagination",
        "preserve deep links and view switches",
        "show loading, empty, stale/offline and provider-failure states."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.details",
      "area": "05",
      "title": "[P05] Implement SSR idea details, gallery and sharing",
      "milestone": 4,
      "deps": [
        "05.browse",
        "01.hosting"
      ],
      "criteria": [
        "Serve meaningful public idea content and Open Graph/Twitter metadata in initial HTML",
        "public raster previews work for crawlers",
        "photo captions/lightbox, stable /suggestion/:id URLs and unavailable/private states are covered."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.saved",
      "area": "05",
      "title": "[P05] Preserve bookmarks, saved actions and representatives",
      "milestone": 7,
      "deps": [
        "05.details",
        "07.actions",
        "07.reps"
      ],
      "criteria": [
        "Keep bookmarks distinct from follow subscriptions",
        "preserve save/remove/hide behavior and broken-storage recovery",
        "specify account synchronization and browser-local migration before altering v1 semantics."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.sections",
      "area": "05",
      "title": "[P05] Display recommended actions, representatives and neighborhoods/districts",
      "milestone": 6,
      "deps": [
        "07.actions",
        "07.reps",
        "07.boundaries",
        "05.details"
      ],
      "criteria": [
        "Provide explicit idea-page sections for all three v1 capabilities",
        "reuse shared loading/error/empty patterns, provenance and retry controls",
        "support saved-action/representative integration and accessible links."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "05.welcome",
      "area": "05",
      "title": "[P05] Rebuild welcome guidance, release notes and PWA cache behavior",
      "milestone": 7,
      "deps": [
        "05.browse",
        "03.ci"
      ],
      "criteria": [
        "Preserve welcome/opt-out and what's-new behavior with safe release-note rendering",
        "cache app shell and visited public ideas deliberately",
        "exclude authenticated/private feeds from shared/offline caches and explain stale data."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "06.auth",
      "area": "06",
      "title": "[P06] Implement Firebase registration, login and persistent sessions",
      "milestone": 3,
      "deps": [
        "02.api"
      ],
      "criteria": [
        "Support email/password and Google, verification/reset and private __session cookies with CSRF protection",
        "renew <=two-week server cookies from persistent browser auth",
        "normal logout is device-local and registered status excludes anonymous sessions."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "06.guest",
      "area": "06",
      "title": "[P06] Enforce two accepted guest submissions per browser identity",
      "milestone": 4,
      "deps": [
        "06.auth",
        "02.outbox"
      ],
      "criteria": [
        "Use opaque browser token forwarded in a header and server-side atomic counter",
        "retries, failed attempts and clarification turns do not consume allowance",
        "login permits more submissions but logout does not reset counter",
        "rate limits supplement bypassable browser identity."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "06.email",
      "area": "06",
      "title": "[P06] Implement guest verification, account-email gate and ownership claims",
      "milestone": 4,
      "deps": [
        "06.auth",
        "06.guest"
      ],
      "criteria": [
        "Guest author email is mandatory",
        "registered-email guest submissions require login without losing draft/photos",
        "single-use expiring guest verification needs no registration",
        "only verified account ownership claims matching unclaimed submissions, never another account's content."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "06.wizard",
      "area": "06",
      "title": "[P06] Rebuild zero-friction submission, draft recovery and uploads",
      "milestone": 4,
      "deps": [
        "06.guest",
        "01.storage",
        "04.controls"
      ],
      "criteria": [
        "Support location, up to ten photos/captions, description, review and author identity",
        "persist before summary/enrichment",
        "idempotent submission and recoverable signed uploads preserve original draft/photos across interrupted connections."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "06.speech",
      "area": "06",
      "title": "[P06] Keep browser dictation and protect drafts from corruption",
      "milestone": 5,
      "deps": [
        "06.wizard"
      ],
      "criteria": [
        "Snapshot pre-dictation text",
        "persist transcript separately from the original draft",
        "review/apply/discard and Undo dictation work across refresh",
        "retain existing speech engine and lifecycle safeguards without adding cloud transcription or new recovery/diagnostic scope."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "06.policy",
      "area": "06",
      "title": "[P06] Define moderation policy, escalation and content lifecycle",
      "milestone": 4,
      "deps": [
        "02.db"
      ],
      "criteria": [
        "Record reviewable text/image rules, thresholds, chosen provider/model, failure/escalation behavior, audit trail, edited-content policy and rejection messages",
        "treat unapproved media as private",
        "resolve policy before enabling automated publication."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "decision",
      "priority": "P2"
    },
    {
      "key": "06.moderate",
      "area": "06",
      "title": "[P06] Implement six-hour eligibility and automated review with escalation",
      "milestone": 4,
      "deps": [
        "06.policy",
        "02.outbox",
        "01.tasks",
        "06.email"
      ],
      "criteria": [
        "Unverified guests wait six hours",
        "verified guests and signed-in registered users are immediately review-eligible",
        "stale scheduled tasks recheck authoritative eligibility/revision",
        "uncertain results/provider failures go to human moderation and never auto-publish."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "06.admin",
      "area": "06",
      "title": "[P06] Build moderator review and publication tools",
      "milestone": 5,
      "deps": [
        "06.moderate",
        "04.patterns"
      ],
      "criteria": [
        "Authorized moderators inspect private pending content and provenance, approve/reject/escalate and retry failed review",
        "prevent stale approval races, enforce role checks and log actions",
        "acceptance is distinct from author summary confirmation."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "06.manage",
      "area": "06",
      "title": "[P06] Implement owner content management and account lifecycle",
      "milestone": 5,
      "deps": [
        "06.email",
        "06.admin"
      ],
      "criteria": [
        "Owners manage only their ideas/media and private status",
        "material edits reenter review and removed content disappears from public projections/previews",
        "define account deletion, attribution and export handling without reassigning owned ideas by email."
      ],
      "wiki": "Accounts-and-Guest-Submissions",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.summary",
      "area": "07",
      "title": "[P07] Generate structured Gemini summary after durable submission",
      "milestone": 4,
      "deps": [
        "06.wizard",
        "02.outbox"
      ],
      "criteria": [
        "Persist original idea before requesting Gemini",
        "version prompt and validate one-sentence output",
        "summary failure never means idea-save failure",
        "show saved state then generation progress with retry."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.chat",
      "area": "07",
      "title": "[P07] Build optional resumable summary clarification conversation",
      "milestone": 6,
      "deps": [
        "07.summary",
        "04.product"
      ],
      "criteria": [
        "Show Yes/No then original clarification prompts",
        "save explanations before regeneration using original submission plus active conversation",
        "accepting first or later candidate completes",
        "guest access is capability-authorized and no additional submission count is charged."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.revisions",
      "area": "07",
      "title": "[P07] Support answer correction, private drafts and reviewed transcript publication",
      "milestone": 6,
      "deps": [
        "07.chat",
        "06.moderate"
      ],
      "criteria": [
        "Editing earlier answers invalidates downstream candidates",
        "stale results cannot overwrite newer revisions",
        "publish only accepted active conversation after review, keep superseded turns private and preserve approved public version during later edits."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.pipeline",
      "area": "07",
      "title": "[P07] Gate interpretation-dependent enrichment on accepted summary",
      "milestone": 6,
      "deps": [
        "07.revisions",
        "02.outbox"
      ],
      "criteria": [
        "Wait for summary acceptance before Streetmix/recommendation generation and respect moderation gates",
        "optional unfinished conversations leave dependent jobs pending without silent acceptance",
        "location-only acquisition, email and review scheduling may proceed independently."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.boundaries",
      "area": "07",
      "title": "[P07] Resolve neighborhoods, districts and containing administrative areas",
      "milestone": 6,
      "deps": [
        "02.outbox",
        "06.wizard"
      ],
      "criteria": [
        "Identify containing neighborhoods, municipal/electoral districts and other supported areas from location",
        "persist source IDs, acquisition timestamps/provenance and failures",
        "expose explicit idea-page DTOs and refresh without blocking submission."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.reps",
      "area": "07",
      "title": "[P07] Resolve elected representatives for idea locations",
      "milestone": 6,
      "deps": [
        "07.boundaries"
      ],
      "criteria": [
        "Match applicable officials and jurisdictions, store source provenance and freshness and handle missing/outdated results",
        "expose contacts/links without inventing officials",
        "integrate saved-representative and neighborhood/district context."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.actions",
      "area": "07",
      "title": "[P07] Find and generate recommended actions with provenance",
      "milestone": 6,
      "deps": [
        "07.pipeline"
      ],
      "criteria": [
        "Preserve v1 catalog matching/generation and refresh behavior",
        "associate actions with idea/content revision and source attribution",
        "provide save/hide/restore integration and distinguish no results from provider failure."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "07.assist",
      "area": "07",
      "title": "[P07] Preserve grammar/spelling and clarity assistance",
      "milestone": 7,
      "deps": [
        "06.wizard",
        "02.api"
      ],
      "criteria": [
        "Keep explicit user-triggered grammar/spelling and clarity rewrite previews, with apply/cancel and original-text preservation",
        "preserve existing input on failure and avoid background replacement",
        "enforce provider quotas and injected test adapters."
      ],
      "wiki": "Background-Jobs-and-Enrichment",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "08.api",
      "area": "08",
      "title": "[P08] Define standalone SVG renderer package API and exports",
      "milestone": 2,
      "deps": [
        "02.workspace"
      ],
      "criteria": [
        "Framework-independent typed inputs for geometry, style and provenance return SVG/metadata",
        "no Nuxt, app state, DB or credentials",
        "support deterministic fixtures and a later standalone repository."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "08.fixtures",
      "area": "08",
      "title": "[P08] Audit renderer fixtures, agency artwork and attribution",
      "milestone": 2,
      "deps": [
        "12.license",
        "08.api"
      ],
      "criteria": [
        "Inventory OSM/rail/agency inputs, provenance, licenses and correction records",
        "retain third-party obligations separately from Apache",
        "include representative small fixtures and never transfer v1 artifacts without permission."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "08.streets",
      "area": "08",
      "title": "[P08] Port street geometry, label placement and road cleanup behavior",
      "milestone": 7,
      "deps": [
        "08.fixtures"
      ],
      "criteria": [
        "Preserve relevant source-topology cleanup, divided streets, protected cycling styling, label placement and viewport coverage without navigation claims",
        "verify meaningful geometry invariants and selected reference renders."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "08.rail",
      "area": "08",
      "title": "[P08] Port rail catalog, shared corridors and map overlay geometry",
      "milestone": 7,
      "deps": [
        "08.fixtures"
      ],
      "criteria": [
        "Preserve local catalog source of truth, service colors, shared topology, zoom-dependent grouping and terminal/lane behavior",
        "keep corrected provenance and avoid draw instability during pan."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "08.stops",
      "area": "08",
      "title": "[P08] Port transit stops, agency logos and context labels",
      "milestone": 7,
      "deps": [
        "08.streets",
        "08.rail"
      ],
      "criteria": [
        "Preserve station/stop deduplication, supported agency artworks, collision handling and boundary/intersection labels",
        "downloaded SVG embeds permitted artwork and required attribution."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "08.integration",
      "area": "08",
      "title": "[P08] Integrate queued diagrams and raster social previews",
      "milestone": 5,
      "deps": [
        "08.api",
        "07.summary",
        "01.storage"
      ],
      "criteria": [
        "Acquire geometry asynchronously, generate SVG plus browser/crawler-compatible raster preview and record version/provenance",
        "safe fallback/timeout/retry and private-before-approval behavior work",
        "late images cannot replace newer content."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "08.release",
      "area": "08",
      "title": "[P08] Provide renderer tests, workbench, documentation and npm release",
      "milestone": 7,
      "deps": [
        "08.streets",
        "08.rail",
        "08.stops",
        "02.release"
      ],
      "criteria": [
        "Keep independent geometry/package tests plus a small visual reference set",
        "retain /test capability as documented developer workbench rather than mandatory public product page",
        "publish package and demonstrate use without the app."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "09.api",
      "area": "09",
      "title": "[P09] Define standalone Streetmix generator and provider contracts",
      "milestone": 2,
      "deps": [
        "02.workspace"
      ],
      "criteria": [
        "Separate generation rules from HTTP/provider adapters and application orchestration",
        "explicit typed inputs/outputs and injected credentials",
        "document provider terms and compatibility with a later independent repository."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "09.generate",
      "area": "09",
      "title": "[P09] Implement generation and replacement operations",
      "milestone": 6,
      "deps": [
        "09.api",
        "07.pipeline"
      ],
      "criteria": [
        "Generate from approved accepted interpretation, preserve existing design until successful replacement and track operation/result revisions",
        "unsupported locations and external provider failures have actionable states."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "09.safety",
      "area": "09",
      "title": "[P09] Implement Streetmix authorization, quotas and retry safety",
      "milestone": 6,
      "deps": [
        "09.generate",
        "06.manage"
      ],
      "criteria": [
        "Owner/staff-only replacement, expected-revision checks, idempotency, rate limits and bounded retry prevent duplicate external designs and unauthorized overwrite",
        "retain source/result provenance."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "09.images",
      "area": "09",
      "title": "[P09] Implement safe Streetmix thumbnail retrieval and storage",
      "milestone": 6,
      "deps": [
        "09.api",
        "01.storage"
      ],
      "criteria": [
        "Fetch/relay permitted thumbnails without forwarding application credentials to Streetmix",
        "validate permitted origins/content and preserve fallback states",
        "store approved media with correct access and cache policies."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "09.integrate",
      "area": "09",
      "title": "[P09] Integrate Streetmix idea panel and presentation content",
      "milestone": 7,
      "deps": [
        "09.safety",
        "09.images",
        "05.details"
      ],
      "criteria": [
        "Preserve v1 display/regeneration states and fixed content framing",
        "integrate idea and TV/remote/audience clients through application APIs rather than package-internal state."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "09.release",
      "area": "09",
      "title": "[P09] Publish Streetmix package with independent tests and docs",
      "milestone": 7,
      "deps": [
        "09.safety",
        "09.images",
        "02.release"
      ],
      "criteria": [
        "Document contract examples and external limitations",
        "package tests cover meaningful operation/idempotency failures with fixtures",
        "publish an independently versioned npm package and demonstrate reuse."
      ],
      "wiki": "Package-Boundaries-and-Releases",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.projection",
      "area": "10",
      "title": "[P10] Implement Firestore projections and authorization rules",
      "milestone": 6,
      "deps": [
        "02.outbox",
        "06.auth"
      ],
      "criteria": [
        "Neon remains authoritative",
        "outbox-backed workers publish bounded approved idea/discussion views and private notification feeds",
        "clients cannot independently edit projections",
        "Firebase rules isolate registered and anonymous guest inboxes."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.reconnect",
      "area": "10",
      "title": "[P10] Implement live subscriptions and missed-update recovery",
      "milestone": 6,
      "deps": [
        "10.projection"
      ],
      "criteria": [
        "Update open idea pages without losing drafts, scroll or focus",
        "reconnect and reconcile versions after outages",
        "detach unused subscriptions and bound initial queries",
        "no permanently active Cloud Run sockets or PostgreSQL polling."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.notifications",
      "area": "10",
      "title": "[P10] Build durable notification inbox, read state and preferences",
      "milestone": 6,
      "deps": [
        "10.projection"
      ],
      "criteria": [
        "Persist notification history/read state in Neon, project private recent feed and synchronize across account devices",
        "exclude own actions, deduplicate deliveries and allow opt-out",
        "in-app delivery works without push permission."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.discussion",
      "area": "10",
      "title": "[P10] Implement verified-account discussion and content review",
      "milestone": 6,
      "deps": [
        "10.reconnect",
        "06.admin",
        "04.product"
      ],
      "criteria": [
        "Only logged-in email-verified registered accounts can post",
        "readers receive approved comments live",
        "ownership, moderation, edits/deletion, pagination and interrupted-post retry are enforced server-side."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.likes",
      "area": "10",
      "title": "[P10] Implement independent guest/account likes and public totals",
      "milestone": 6,
      "deps": [
        "10.projection",
        "06.guest"
      ],
      "criteria": [
        "One active like per account or guest browser identity, idempotent like/unlike and rate limits",
        "public totals reconcile from authoritative data",
        "preserve distinction from follows and merge duplicate guest/account likes on verified claim."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.follows",
      "area": "10",
      "title": "[P10] Implement verified-email guest/account follows",
      "milestone": 6,
      "deps": [
        "10.notifications",
        "06.email"
      ],
      "criteria": [
        "Follow/unfollow is independent of liking",
        "guest email verification requires no registration and guest inbox uses anonymous Firebase identity",
        "subscribe to approved updates/discussion by default and keep email/push opt-in",
        "support registered-email sign-in and safe identity merge."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.fanout",
      "area": "10",
      "title": "[P10] Deliver follower updates with bounded fan-out and email preferences",
      "milestone": 6,
      "deps": [
        "10.follows",
        "10.discussion",
        "01.storage"
      ],
      "criteria": [
        "Queue approved-event notifications, recheck membership/preferences before sending and skip own activity",
        "deduplicate recipients/events and respect email rate limits",
        "batch email where appropriate and retain unread history if transport fails."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.analytics",
      "area": "10",
      "title": "[P10] Implement first-party traffic metrics and daily-browser idea views",
      "milestone": 6,
      "deps": [
        "02.api",
        "05.details"
      ],
      "criteria": [
        "No Google Analytics or third-party analytics script",
        "use separate random analytics identity and UTC daily dedupe, public sum of daily unique-browser idea views and private aggregate dashboard",
        "exclude real-time refreshes, retry duplicates and ordinary crawlers",
        "retain aggregate counts with short-lived pseudonymous keys."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "10.privacy",
      "area": "10",
      "title": "[P10] Verify notification, projection and analytics privacy/performance",
      "milestone": 6,
      "deps": [
        "10.reconnect",
        "10.fanout",
        "10.analytics"
      ],
      "criteria": [
        "Test cross-user feed isolation, removed-content propagation, guest-to-account merge and query bounds",
        "measure fan-out/read costs and ensure telemetry never blocks navigation",
        "document approximate browser counts, retention and cached public totals."
      ],
      "wiki": "Real-Time-Delivery-and-Notifications",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "11.contract",
      "area": "11",
      "title": "[P11] Inventory v1 presentation capabilities and define v2 contracts",
      "milestone": 7,
      "deps": [
        "12.matrix",
        "02.api"
      ],
      "criteria": [
        "Record TV/remote/audience routes, pairing roles, state revision/command contracts and currently opt-in transport",
        "define equivalent capabilities without copying legacy implementation or secrets."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "11.pairing",
      "area": "11",
      "title": "[P11] Implement receiver enrollment, pairing and session lifecycle",
      "milestone": 7,
      "deps": [
        "11.contract",
        "06.auth"
      ],
      "criteria": [
        "Role-scoped credentials, pairing/join codes, code rotation, leave/end and expired/revoked states work",
        "no admission credentials leak into analytics, shared caches or public URLs."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "11.remote",
      "area": "11",
      "title": "[P11] Build presenter search, navigation and style controls",
      "milestone": 7,
      "deps": [
        "11.pairing",
        "04.patterns"
      ],
      "criteria": [
        "Reproduce idea selection, audience control and style settings in redesigned mobile remote",
        "commands are authorized, idempotent and revision-aware."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "11.tv",
      "area": "11",
      "title": "[P11] Build TV layouts and idea/photo/map/Streetmix playback",
      "milestone": 7,
      "deps": [
        "11.remote",
        "08.integration",
        "09.integrate"
      ],
      "criteria": [
        "Support captions, image framing, maps/rail, descriptions, QR/join information and Streetmix content",
        "resize and display states remain stable and accessible."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "11.audience",
      "area": "11",
      "title": "[P11] Build audience joining, following and independent viewing",
      "milestone": 7,
      "deps": [
        "11.pairing",
        "11.tv"
      ],
      "criteria": [
        "Preserve audience join and follow-presenter/independent-view capabilities, permissions and terminal states",
        "intentional product changes are documented before replacement."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "11.sync",
      "area": "11",
      "title": "[P11] Implement synchronized presentation delivery and recovery",
      "milestone": 7,
      "deps": [
        "11.contract",
        "10.projection"
      ],
      "criteria": [
        "Choose Firestore projection delivery where compatible while retaining equivalent command ordering and recovery guarantees",
        "authorize role-specific state, reconcile missed updates and provide HTTPS fallback",
        "no assumption of best-effort stickiness."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "11.verify",
      "area": "11",
      "title": "[P11] Verify presentation behavior on real devices and networks",
      "milestone": 7,
      "deps": [
        "11.tv",
        "11.audience",
        "11.sync"
      ],
      "criteria": [
        "Focused tests cover pairing, conflicts, stale/duplicate events, disconnect/rejoin and end/leave",
        "verify physical TV and mobile usability, background suspension and optional wake lock without multiplying every test by every device."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "12.matrix",
      "area": "12",
      "title": "[P12] Publish v1 capability and route parity matrix",
      "milestone": 1,
      "deps": [],
      "criteria": [
        "Inventory routes/services/docs at v1 reference commit ee0552e3348a286b69e2540aa332217cdecd28cb plus explicitly labeled local uncommitted observations",
        "classify deployed, opt-in and experimental behavior",
        "map every capability to an issue and record redesign intent without silently dropping features."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "12.backend",
      "area": "12",
      "title": "[P12] Inventory legacy cloud API contracts and external dependencies",
      "milestone": 2,
      "deps": [
        "12.matrix"
      ],
      "criteria": [
        "Document every frontend-used endpoint, auth/claims, provider, media source and data dependency including boundaries/representatives/actions and presentation",
        "distinguish verified source from runbook assumptions and define replacement ownership."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "12.license",
      "area": "12",
      "title": "[P12] Verify code, data and asset reuse permissions",
      "milestone": 2,
      "deps": [
        "12.matrix"
      ],
      "criteria": [
        "Keep new repo Apache-2.0",
        "establish permission for copied v1 contributor code and preserve dependency/OSM/agency notices",
        "define separate UGC contribution/content terms and attribution requirements."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P1"
    },
    {
      "key": "12.import",
      "area": "12",
      "title": "[P12] Implement repeatable idea/media import with stable identifiers",
      "milestone": 7,
      "deps": [
        "12.backend",
        "12.license",
        "02.db"
      ],
      "criteria": [
        "Import ideas, photos, source metadata and moderation state through dry-run/repeatable tooling",
        "retain old ID mapping and verify counts/content/media access",
        "never auto-claim imported content to unverified accounts."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "12.local",
      "area": "12",
      "title": "[P12] Plan browser-local draft and saved-content transition",
      "milestone": 7,
      "deps": [
        "05.saved",
        "12.matrix"
      ],
      "criteria": [
        "Inventory v1 localStorage keys/origins for drafts, bookmarks, actions, representatives and preferences",
        "define explicit export/import or same-origin transition where feasible without falsely promising cross-origin access."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "12.cutover",
      "area": "12",
      "title": "[P12] Plan permalink/domain cutover and v1 coexistence",
      "milestone": 7,
      "deps": [
        "12.import",
        "01.hosting"
      ],
      "criteria": [
        "Preserve /suggestion/:id and relevant legacy routes, canonical metadata and search/share links",
        "document custom-domain/DNS ownership, rollback and coexistence while protecting v1 data and service."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "12.pilot",
      "area": "12",
      "title": "[P12] Execute public pilot readiness and recovery acceptance",
      "milestone": 5,
      "deps": [
        "06.admin",
        "06.speech",
        "05.details",
        "08.integration",
        "01.ops",
        "03.onboard"
      ],
      "criteria": [
        "Verify essential submission/browse/account journeys, crawler previews, accessibility, private data isolation, abuse limits, restore and rollback",
        "publish known limitations and measured startup/cost evidence",
        "pilot can precede full parity."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    },
    {
      "key": "12.parity",
      "area": "12",
      "title": "[P12] Complete full v1 parity, migration acceptance and retirement",
      "milestone": 7,
      "deps": [
        "12.cutover",
        "11.verify",
        "08.release",
        "09.release",
        "07.assist",
        "05.welcome",
        "10.privacy"
      ],
      "criteria": [
        "Close each parity matrix row with evidence or explicit approved change",
        "validate migration and saved-content options",
        "obtain retirement decision after coexistence validation and keep recovery artifacts accessible."
      ],
      "wiki": "V1-Capability-and-Migration-Matrix",
      "category": "task",
      "priority": "P2"
    }
  ]
}

```
