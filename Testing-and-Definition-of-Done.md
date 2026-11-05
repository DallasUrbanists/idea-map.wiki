# Testing and definition of done

Choose the lowest layer that proves a meaningful requirement. Vitest-style unit tests suit pure/domain/package behavior; component/Storybook interaction tests suit shared UI contracts; database/API integration tests suit authorization, state transitions and idempotency; a small Playwright suite covers essential cross-system journeys.

Do not copy the hundreds of v1 tests wholesale. Audit their purpose and retain useful requirements as focused acceptance cases. Each test should name the failure it prevents and its owner/layer. Avoid multiple tests proving the same behavior through every UI path, implementation-shaped tests and brittle timing/screenshot assertions.

The beta's essential journeys cover guest/account submission, draft and upload
recovery, registered-email login interruption, verified ownership, immediate
publication, map/list browsing, stable detail links, private-data isolation,
accessible core controls, authorized removal and operational recovery.
Reviewers should use the [beta acceptance procedure](https://github.com/DallasUrbanists/idea-map/blob/2332daca062204db15bb8677e07a51c0cba653d3/docs/test-procedures/beta-acceptance.md).

Score-based review, summary clarification, discussion/follow permissions,
richer previews, migration and permalink continuity remain covered by their
own feature and later-release gates. The beta does not require the superseded
fixed six-hour guest review rule. Deferred features should retain focused
tests without becoming blanket beta prerequisites.

Use deterministic providers/fixtures and an isolated test database. Run affected checks during development, broader integration checks at integration/launch gates and bounded live-provider smoke checks separately. A failed visual baseline is investigated; review intended design changes before updating it.

Done means acceptance criteria demonstrated, relevant checks pass, security/privacy and accessibility considered, docs/contracts/stories updated and recovery/operational consequences handled. Report concrete evidence and limitations. No arbitrary test-count or coverage-percentage target substitutes for this judgement.
