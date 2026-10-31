# Implementation issue index

The backlog is grouped into independent area Projects and coordinated through [shared milestones](https://github.com/DallasUrbanists/idea-map/milestones). Issues contain acceptance criteria and dependency links. No application implementation is implied by publication of this plan.

## P01 Cloud Platform and Operations

[Area specification](Cloud-Infrastructure-and-Cost-Model)

- `01.env` Define isolated environments, IAM and pilot spending controls — M2
- `01.iac` Establish reproducible infrastructure configuration — M2
- `01.hosting` Configure Firebase Hosting routes and public SSR caching — M2
- `01.run` Deploy web and task-handler containers through GitHub Actions — M2
- `01.neon` Configure Neon PostgreSQL, PostGIS and connection budgets — M2
- `01.tasks` Provision Cloud Tasks, Scheduler and authenticated worker invocation — M2
- `01.storage` Configure media storage, credentials and transactional email delivery — M2
- `01.ops` Implement monitoring, daily backups, restore and rollback runbooks — M2

## P02 Application Foundation and Quality

[Area specification](Architecture-and-Technology-Decisions)

- `02.workspace` Bootstrap TypeScript and pnpm workspace boundaries — M1
- `02.nuxt` Establish Nuxt SSR, server routes and runtime configuration — M1
- `02.db` Establish Drizzle schema, SQL migrations and ownership model — M1
- `02.api` Define validated API contracts and authorization boundaries — M1
- `02.outbox` Implement transactional outbox and idempotent task execution — M2
- `02.quality` Establish test ownership, accessibility checks and focused validation — M1
- `02.release` Establish independent package versions and application releases — M1

## P03 Developer Experience and AI Assistance

[Area specification](Developer-Setup-and-Troubleshooting)

- `03.dev` Create native Nuxt and Storybook development with Docker dependencies — M1
- `03.fixtures` Provide deterministic seeds, provider mocks and emulators — M1
- `03.readme` Write project README and verified contributor quickstart — M1
- `03.contrib` Write CONTRIBUTING and contribution/review workflow — M1
- `03.agents` Create canonical agent guidance and harness entry points — M1
- `03.harness` Document Codex, Claude Code, Copilot and VS Code onboarding — M1
- `03.ci` Establish GitHub contribution templates and focused CI — M1
- `03.onboard` Verify contributor setup and agent instruction discovery — M1

## P04 Design System and Accessibility

[Area specification](Design-System-and-Storybook)

- `04.tokens` Define project-owned CSS tokens, themes and typography — M1
- `04.reka` Evaluate and wrap Reka interaction primitives — M1
- `04.controls` Build foundational controls and form components — M1
- `04.patterns` Build overlays, navigation and responsive layout patterns — M1
- `04.storybook` Publish organized component catalog and usage documentation — M1
- `04.a11y` Establish component review, accessibility and visual acceptance — M1
- `04.product` Compose idea, discussion and clarification components — M5

## P05 Maps, Browsing and Saved Content

[Area specification](V1-Capability-and-Migration-Matrix)

- `05.map` Rebuild persistent map workspace and navigation recovery — M3
- `05.search` Implement address search, geolocation and map settings — M3
- `05.markers` Rebuild markers, clusters, density and rail map overlays — M6
- `05.browse` Implement map/list browsing, ordering and filters — M3
- `05.details` Implement SSR idea details, gallery and sharing — M3
- `05.saved` Preserve bookmarks, saved actions and representatives — M6
- `05.sections` Display recommended actions, representatives and neighborhoods/districts — M5
- `05.welcome` Rebuild welcome guidance, release notes and PWA cache behavior — M6

## P06 Accounts, Submissions and Moderation

[Area specification](Accounts-and-Guest-Submissions)

- `06.auth` Implement Firebase registration, login and persistent sessions — M2
- `06.guest` Enforce two accepted guest submissions per browser identity — M3
- `06.email` Implement guest verification, account-email gate and ownership claims — M3
- `06.wizard` Rebuild zero-friction submission, draft recovery and uploads — M3
- `06.speech` Keep browser dictation and protect drafts from corruption — M4
- `06.policy` Define moderation policy, escalation and content lifecycle — M3
- `06.moderate` Implement six-hour eligibility and automated review with escalation — M3
- `06.admin` Build moderator review and publication tools — M4
- `06.manage` Implement owner content management and account lifecycle — M4

## P07 Summary Clarification and Enrichment

[Area specification](Background-Jobs-and-Enrichment)

- `07.summary` Generate structured Gemini summary after durable submission — M3
- `07.chat` Build optional resumable summary clarification conversation — M5
- `07.revisions` Support answer correction, private drafts and reviewed transcript publication — M5
- `07.pipeline` Gate interpretation-dependent enrichment on accepted summary — M5
- `07.boundaries` Resolve neighborhoods, districts and containing administrative areas — M5
- `07.reps` Resolve elected representatives for idea locations — M5
- `07.actions` Find and generate recommended actions with provenance — M5
- `07.assist` Preserve grammar/spelling and clarity assistance — M6

## P08 SVG Street Diagram Package

[Area specification](Package-Boundaries-and-Releases)

- `08.api` Define standalone SVG renderer package API and exports — M1
- `08.fixtures` Audit renderer fixtures, agency artwork and attribution — M1
- `08.streets` Port street geometry, label placement and road cleanup behavior — M6
- `08.rail` Port rail catalog, shared corridors and map overlay geometry — M6
- `08.stops` Port transit stops, agency logos and context labels — M6
- `08.integration` Integrate queued diagrams and raster social previews — M4
- `08.release` Provide renderer tests, workbench, documentation and npm release — M6

## P09 Streetmix Generator Package

[Area specification](Package-Boundaries-and-Releases)

- `09.api` Define standalone Streetmix generator and provider contracts — M1
- `09.generate` Implement generation and replacement operations — M5
- `09.safety` Implement Streetmix authorization, quotas and retry safety — M5
- `09.images` Implement safe Streetmix thumbnail retrieval and storage — M5
- `09.integrate` Integrate Streetmix idea panel and presentation content — M6
- `09.release` Publish Streetmix package with independent tests and docs — M6

## P10 Community, Real-Time and Analytics

[Area specification](Real-Time-Delivery-and-Notifications)

- `10.projection` Implement Firestore projections and authorization rules — M5
- `10.reconnect` Implement live subscriptions and missed-update recovery — M5
- `10.notifications` Build durable notification inbox, read state and preferences — M5
- `10.discussion` Implement verified-account discussion and content review — M5
- `10.likes` Implement independent guest/account likes and public totals — M5
- `10.follows` Implement verified-email guest/account follows — M5
- `10.fanout` Deliver follower updates with bounded fan-out and email preferences — M5
- `10.analytics` Implement first-party traffic metrics and daily-browser idea views — M5
- `10.privacy` Verify notification, projection and analytics privacy/performance — M5

## P11 TV, Presenter and Audience Experiences

[Area specification](V1-Capability-and-Migration-Matrix)

- `11.contract` Inventory v1 presentation capabilities and define v2 contracts — M6
- `11.pairing` Implement receiver enrollment, pairing and session lifecycle — M6
- `11.remote` Build presenter search, navigation and style controls — M6
- `11.tv` Build TV layouts and idea/photo/map/Streetmix playback — M6
- `11.audience` Build audience joining, following and independent viewing — M6
- `11.sync` Implement synchronized presentation delivery and recovery — M6
- `11.verify` Verify presentation behavior on real devices and networks — M6

## P12 Migration and Launch

[Area specification](V1-Capability-and-Migration-Matrix)

- `12.matrix` Publish v1 capability and route parity matrix — M0
- `12.backend` Inventory legacy cloud API contracts and external dependencies — M1
- `12.license` Verify code, data and asset reuse permissions — M1
- `12.import` Implement repeatable idea/media import with stable identifiers — M6
- `12.local` Plan browser-local draft and saved-content transition — M6
- `12.cutover` Plan permalink/domain cutover and v1 coexistence — M6
- `12.pilot` Execute public pilot readiness and recovery acceptance — M4
- `12.parity` Complete full v1 parity, migration acceptance and retirement — M6
