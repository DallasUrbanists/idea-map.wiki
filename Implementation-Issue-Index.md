# Implementation issue index

The backlog is grouped into independent area Projects and coordinated through [shared milestones](https://github.com/DallasUrbanists/idea-map/milestones). Issues contain acceptance criteria and dependency links. No application implementation is implied by publication of this plan.

108 initial issues: 12 area trackers, 92 implementation/decision issues and 4 explicitly deferred candidates. Priorities use P0–P3 issue labels so they remain visible in public Projects. All issues are unassigned; no due dates were invented.

### Open MVP beta work

The beta acceptance gate is #103 with its reviewed beta scope. Core work uses
#36/#37, #41/#43/#44/#45, #47/#48/#49, #50 and the relevant #32 operational
acceptance, plus [immediate publication #246](https://github.com/DallasUrbanists/idea-map/issues/246),
[reporting/removal #247](https://github.com/DallasUrbanists/idea-map/issues/247) and
[versioned consent #248](https://github.com/DallasUrbanists/idea-map/issues/248).

Full #55 review tooling, #128 scoring, #129 trusted history and #53 timed
approval are post-beta dependencies for reviewed publication. #51 dictation,
#57 summaries, #68 generated diagrams and #33 contributor-platform completion
do not block the beta unless an enabled or promised feature depends on them.

Existing issues retain their own acceptance criteria and current states.
The area listings below record initial planning assignments; live issues and
milestones reflect subsequent changes.

## Deferred candidates

- [#105 Web Push / FCM](https://github.com/DallasUrbanists/idea-map/issues/105)
- [#106 Cloud speech fallback](https://github.com/DallasUrbanists/idea-map/issues/106)
- [#107 Audio-upload transcription](https://github.com/DallasUrbanists/idea-map/issues/107)
- [#108 Additional speech diagnostics and recovery](https://github.com/DallasUrbanists/idea-map/issues/108)

These have no delivery milestone. Reassess explicitly before implementation.

## P01 Cloud Platform and Operations

[Project](https://github.com/orgs/DallasUrbanists/projects/3) · [Area specification](Cloud-Infrastructure-and-Cost-Model) · [#1](https://github.com/DallasUrbanists/idea-map/issues/1)

- [#8](https://github.com/DallasUrbanists/idea-map/issues/8) Define isolated environments, IAM and pilot spending controls — M2
- [#9](https://github.com/DallasUrbanists/idea-map/issues/9) Establish reproducible infrastructure configuration — M2
- [#12](https://github.com/DallasUrbanists/idea-map/issues/12) Configure Firebase Hosting routes and public SSR caching — M2
- [#30](https://github.com/DallasUrbanists/idea-map/issues/30) Deploy web and task-handler containers through GitHub Actions — M2
- [#14](https://github.com/DallasUrbanists/idea-map/issues/14) Configure Neon PostgreSQL, PostGIS and connection budgets — M2
- [#31](https://github.com/DallasUrbanists/idea-map/issues/31) Provision Cloud Tasks, Scheduler and authenticated worker invocation — M2
- [#16](https://github.com/DallasUrbanists/idea-map/issues/16) Configure media storage, credentials and transactional email delivery — M2
- [#32](https://github.com/DallasUrbanists/idea-map/issues/32) Implement monitoring, daily backups, restore and rollback runbooks — M2

## P02 Application Foundation and Quality

[Project](https://github.com/orgs/DallasUrbanists/projects/4) · [Area specification](Architecture-and-Technology-Decisions) · [#2](https://github.com/DallasUrbanists/idea-map/issues/2)

- [#10](https://github.com/DallasUrbanists/idea-map/issues/10) Bootstrap TypeScript and pnpm workspace boundaries — M1
- [#11](https://github.com/DallasUrbanists/idea-map/issues/11) Establish Nuxt SSR, server routes and runtime configuration — M1
- [#13](https://github.com/DallasUrbanists/idea-map/issues/13) Establish Drizzle schema, SQL migrations and ownership model — M1
- [#15](https://github.com/DallasUrbanists/idea-map/issues/15) Define validated API contracts and authorization boundaries — M1
- [#17](https://github.com/DallasUrbanists/idea-map/issues/17) Implement transactional outbox and idempotent task execution — M2
- [#18](https://github.com/DallasUrbanists/idea-map/issues/18) Establish test ownership, accessibility checks and focused validation — M1
- [#20](https://github.com/DallasUrbanists/idea-map/issues/20) Establish independent package versions and application releases — M1

## P03 Developer Experience and AI Assistance

[Project](https://github.com/orgs/DallasUrbanists/projects/5) · [Area specification](Developer-Setup-and-Troubleshooting) · [#3](https://github.com/DallasUrbanists/idea-map/issues/3)

- [#21](https://github.com/DallasUrbanists/idea-map/issues/21) Create native Nuxt and Storybook development with Docker dependencies — M1
- [#22](https://github.com/DallasUrbanists/idea-map/issues/22) Provide deterministic seeds, provider mocks and emulators — M1
- [#23](https://github.com/DallasUrbanists/idea-map/issues/23) Write project README and verified contributor quickstart — M1
- [#25](https://github.com/DallasUrbanists/idea-map/issues/25) Write CONTRIBUTING and contribution/review workflow — M1
- [#26](https://github.com/DallasUrbanists/idea-map/issues/26) Create canonical agent guidance and harness entry points — M1
- [#27](https://github.com/DallasUrbanists/idea-map/issues/27) Document Codex, Claude Code, Copilot and VS Code onboarding — M1
- [#28](https://github.com/DallasUrbanists/idea-map/issues/28) Establish GitHub contribution templates and focused CI — M1
- [#33](https://github.com/DallasUrbanists/idea-map/issues/33) Verify contributor setup and agent instruction discovery — M1

## P04 Design System and Accessibility

[Project](https://github.com/orgs/DallasUrbanists/projects/6) · [Area specification](Design-System-and-Storybook) · [#4](https://github.com/DallasUrbanists/idea-map/issues/4)

- [#34](https://github.com/DallasUrbanists/idea-map/issues/34) Define project-owned CSS tokens, themes and typography — M1
- [#35](https://github.com/DallasUrbanists/idea-map/issues/35) Evaluate and wrap Reka interaction primitives — M1
- [#36](https://github.com/DallasUrbanists/idea-map/issues/36) Build foundational controls and form components — M1
- [#37](https://github.com/DallasUrbanists/idea-map/issues/37) Build overlays, navigation and responsive layout patterns — M1
- [#38](https://github.com/DallasUrbanists/idea-map/issues/38) Publish organized component catalog and usage documentation — M1
- [#39](https://github.com/DallasUrbanists/idea-map/issues/39) Establish component review, accessibility and visual acceptance — M1
- [#40](https://github.com/DallasUrbanists/idea-map/issues/40) Compose idea, discussion and clarification components — M5

## P05 Maps, Browsing and Saved Content

[Project](https://github.com/orgs/DallasUrbanists/projects/7) · [Area specification](V1-Capability-and-Migration-Matrix) · [#5](https://github.com/DallasUrbanists/idea-map/issues/5)

- [#41](https://github.com/DallasUrbanists/idea-map/issues/41) Rebuild persistent map workspace and navigation recovery — M3
- [#43](https://github.com/DallasUrbanists/idea-map/issues/43) Implement address search, geolocation and map settings — M3
- [#97](https://github.com/DallasUrbanists/idea-map/issues/97) Rebuild markers, clusters, density and rail map overlays — M6
- [#44](https://github.com/DallasUrbanists/idea-map/issues/44) Implement map/list browsing, ordering and filters — M3
- [#45](https://github.com/DallasUrbanists/idea-map/issues/45) Implement SSR idea details, gallery and sharing — M3
- [#64](https://github.com/DallasUrbanists/idea-map/issues/64) Preserve bookmarks, saved actions and representatives — M6
- [#65](https://github.com/DallasUrbanists/idea-map/issues/65) Display recommended actions, representatives and neighborhoods/districts — M5
- [#46](https://github.com/DallasUrbanists/idea-map/issues/46) Rebuild welcome guidance, release notes and PWA cache behavior — M6

## P06 Accounts, Submissions and Moderation

[Project](https://github.com/orgs/DallasUrbanists/projects/8) · [Area specification](Accounts-and-Guest-Submissions) · [#6](https://github.com/DallasUrbanists/idea-map/issues/6)

- [#47](https://github.com/DallasUrbanists/idea-map/issues/47) Implement Firebase registration, login and persistent sessions — M2
- [#48](https://github.com/DallasUrbanists/idea-map/issues/48) Enforce two accepted guest submissions per browser identity — M3
- [#49](https://github.com/DallasUrbanists/idea-map/issues/49) Implement guest verification, account-email gate and ownership claims — M3
- [#50](https://github.com/DallasUrbanists/idea-map/issues/50) Rebuild zero-friction submission, draft recovery and uploads — M3
- [#51](https://github.com/DallasUrbanists/idea-map/issues/51) Keep browser dictation and protect drafts from corruption — M4
- [#52](https://github.com/DallasUrbanists/idea-map/issues/52) Define moderation policy, escalation and content lifecycle — M3
- [#53](https://github.com/DallasUrbanists/idea-map/issues/53) Implement six-hour eligibility and automated review with escalation — M3
- [#55](https://github.com/DallasUrbanists/idea-map/issues/55) Build moderator review and publication tools — M4
- [#56](https://github.com/DallasUrbanists/idea-map/issues/56) Implement owner content management and account lifecycle — M4

## P07 Summary Clarification and Enrichment

[Project](https://github.com/orgs/DallasUrbanists/projects/9) · [Area specification](Background-Jobs-and-Enrichment) · [#7](https://github.com/DallasUrbanists/idea-map/issues/7)

- [#57](https://github.com/DallasUrbanists/idea-map/issues/57) Generate structured Gemini summary after durable submission — M3
- [#58](https://github.com/DallasUrbanists/idea-map/issues/58) Build optional resumable summary clarification conversation — M5
- [#59](https://github.com/DallasUrbanists/idea-map/issues/59) Support answer correction, private drafts and reviewed transcript publication — M5
- [#60](https://github.com/DallasUrbanists/idea-map/issues/60) Gate interpretation-dependent enrichment on accepted summary — M5
- [#61](https://github.com/DallasUrbanists/idea-map/issues/61) Resolve neighborhoods, districts and containing administrative areas — M5
- [#62](https://github.com/DallasUrbanists/idea-map/issues/62) Resolve elected representatives for idea locations — M5
- [#63](https://github.com/DallasUrbanists/idea-map/issues/63) Find and generate recommended actions with provenance — M5
- [#66](https://github.com/DallasUrbanists/idea-map/issues/66) Preserve grammar/spelling and clarity assistance — M6

## P08 SVG Street Diagram Package

[Project](https://github.com/orgs/DallasUrbanists/projects/10) · [Area specification](Package-Boundaries-and-Releases) · [#19](https://github.com/DallasUrbanists/idea-map/issues/19)

- [#67](https://github.com/DallasUrbanists/idea-map/issues/67) Define standalone SVG renderer package API and exports — M1
- [#94](https://github.com/DallasUrbanists/idea-map/issues/94) Audit renderer fixtures, agency artwork and attribution — M1
- [#95](https://github.com/DallasUrbanists/idea-map/issues/95) Port street geometry, label placement and road cleanup behavior — M6
- [#96](https://github.com/DallasUrbanists/idea-map/issues/96) Port rail catalog, shared corridors and map overlay geometry — M6
- [#98](https://github.com/DallasUrbanists/idea-map/issues/98) Port transit stops, agency logos and context labels — M6
- [#68](https://github.com/DallasUrbanists/idea-map/issues/68) Integrate queued diagrams and raster social previews — M4
- [#99](https://github.com/DallasUrbanists/idea-map/issues/99) Provide renderer tests, workbench, documentation and npm release — M6

## P09 Streetmix Generator Package

[Project](https://github.com/orgs/DallasUrbanists/projects/11) · [Area specification](Package-Boundaries-and-Releases) · [#24](https://github.com/DallasUrbanists/idea-map/issues/24)

- [#69](https://github.com/DallasUrbanists/idea-map/issues/69) Define standalone Streetmix generator and provider contracts — M1
- [#70](https://github.com/DallasUrbanists/idea-map/issues/70) Implement generation and replacement operations — M5
- [#71](https://github.com/DallasUrbanists/idea-map/issues/71) Implement Streetmix authorization, quotas and retry safety — M5
- [#72](https://github.com/DallasUrbanists/idea-map/issues/72) Implement safe Streetmix thumbnail retrieval and storage — M5
- [#73](https://github.com/DallasUrbanists/idea-map/issues/73) Integrate Streetmix idea panel and presentation content — M6
- [#74](https://github.com/DallasUrbanists/idea-map/issues/74) Publish Streetmix package with independent tests and docs — M6

## P10 Community, Real-Time and Analytics

[Project](https://github.com/orgs/DallasUrbanists/projects/12) · [Area specification](Real-Time-Delivery-and-Notifications) · [#29](https://github.com/DallasUrbanists/idea-map/issues/29)

- [#75](https://github.com/DallasUrbanists/idea-map/issues/75) Implement Firestore projections and authorization rules — M5
- [#76](https://github.com/DallasUrbanists/idea-map/issues/76) Implement live subscriptions and missed-update recovery — M5
- [#77](https://github.com/DallasUrbanists/idea-map/issues/77) Build durable notification inbox, read state and preferences — M5
- [#78](https://github.com/DallasUrbanists/idea-map/issues/78) Implement verified-account discussion and content review — M5
- [#79](https://github.com/DallasUrbanists/idea-map/issues/79) Implement independent guest/account likes and public totals — M5
- [#80](https://github.com/DallasUrbanists/idea-map/issues/80) Implement verified-email guest/account follows — M5
- [#81](https://github.com/DallasUrbanists/idea-map/issues/81) Deliver follower updates with bounded fan-out and email preferences — M5
- [#82](https://github.com/DallasUrbanists/idea-map/issues/82) Implement first-party traffic metrics and daily-browser idea views — M5
- [#83](https://github.com/DallasUrbanists/idea-map/issues/83) Verify notification, projection and analytics privacy/performance — M5

## P11 TV, Presenter and Audience Experiences

[Project](https://github.com/orgs/DallasUrbanists/projects/13) · [Area specification](V1-Capability-and-Migration-Matrix) · [#42](https://github.com/DallasUrbanists/idea-map/issues/42)

- [#85](https://github.com/DallasUrbanists/idea-map/issues/85) Inventory v1 presentation capabilities and define v2 contracts — M6
- [#86](https://github.com/DallasUrbanists/idea-map/issues/86) Implement receiver enrollment, pairing and session lifecycle — M6
- [#87](https://github.com/DallasUrbanists/idea-map/issues/87) Build presenter search, navigation and style controls — M6
- [#88](https://github.com/DallasUrbanists/idea-map/issues/88) Build TV layouts and idea/photo/map/Streetmix playback — M6
- [#89](https://github.com/DallasUrbanists/idea-map/issues/89) Build audience joining, following and independent viewing — M6
- [#90](https://github.com/DallasUrbanists/idea-map/issues/90) Implement synchronized presentation delivery and recovery — M6
- [#91](https://github.com/DallasUrbanists/idea-map/issues/91) Verify presentation behavior on real devices and networks — M6

## P12 Migration and Launch

[Project](https://github.com/orgs/DallasUrbanists/projects/14) · [Area specification](V1-Capability-and-Migration-Matrix) · [#54](https://github.com/DallasUrbanists/idea-map/issues/54)

- [#84](https://github.com/DallasUrbanists/idea-map/issues/84) Publish v1 capability and route parity matrix — M0
- [#92](https://github.com/DallasUrbanists/idea-map/issues/92) Inventory legacy cloud API contracts and external dependencies — M1
- [#93](https://github.com/DallasUrbanists/idea-map/issues/93) Verify code, data and asset reuse permissions — M1
- [#100](https://github.com/DallasUrbanists/idea-map/issues/100) Implement repeatable idea/media import with stable identifiers — M6
- [#101](https://github.com/DallasUrbanists/idea-map/issues/101) Plan browser-local draft and saved-content transition — M6
- [#102](https://github.com/DallasUrbanists/idea-map/issues/102) Plan permalink/domain cutover and v1 coexistence — M6
- [#103](https://github.com/DallasUrbanists/idea-map/issues/103) Execute public pilot readiness and recovery acceptance — M4
- [#104](https://github.com/DallasUrbanists/idea-map/issues/104) Complete full v1 parity, migration acceptance and retirement — M6
