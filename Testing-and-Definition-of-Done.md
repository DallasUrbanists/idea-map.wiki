# Testing and definition of done

Choose the lowest layer that proves a meaningful requirement. Vitest-style unit tests suit pure/domain/package behavior; component/Storybook interaction tests suit shared UI contracts; database/API integration tests suit authorization, state transitions and idempotency; a small Playwright suite covers essential cross-system journeys.

Do not copy the hundreds of v1 tests wholesale. Audit their purpose and retain useful requirements as focused acceptance cases. Each test should name the failure it prevents and its owner/layer. Avoid multiple tests proving the same behavior through every UI path, implementation-shaped tests and brittle timing/screenshot assertions.

Essential journeys include guest submission/draft preservation, registered-email login gate and verified ownership claim, six-hour review eligibility/private publication, summary correction/acceptance, approved SSR social metadata, reconnect recovery, verified discussion/follow permissions and migration/permalink continuity. Expand only for demonstrated risk or uncovered behavior.

Use deterministic providers/fixtures and an isolated test database. Run affected checks during development, broader integration checks at integration/launch gates and bounded live-provider smoke checks separately. A failed visual baseline is investigated; review intended design changes before updating it.

Done means acceptance criteria demonstrated, relevant checks pass, security/privacy and accessibility considered, docs/contracts/stories updated and recovery/operational consequences handled. Report concrete evidence and limitations. No arbitrary test-count or coverage-percentage target substitutes for this judgement.
