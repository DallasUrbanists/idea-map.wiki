# Roadmap and milestones

Milestones express completion gates; they have no invented dates or assignees. Work can proceed across areas as dependencies permit.

### Open MVP beta

The next public release is a lightly promoted open MVP beta. Its launch gate is
the scoped beta acceptance checklist, not completion of every moderation,
enrichment, contributor-platform or parity issue.

1. Complete the durable browse-and-submit journey and accessible core controls.
2. Implement explicit immediate publication with private-data and ownership
   boundaries, technical upload/rate limits, report/removal handling and a
   posting pause procedure.
3. Align public notices, policies and versioned submission consent, then
   demonstrate removal, rollback and restore for the release candidate.
4. Open the beta after a recorded acceptance and separately authorized
   deployment; invite stakeholders and collect feedback.
5. Use beta findings to prioritize full moderation, enrichment, community
   features and later parity/migration work.

Full scoring, trusted-history and timed approval retain their own acceptance
requirements and remain disabled during beta. See the
[beta release policy](https://github.com/DallasUrbanists/idea-map/blob/2332daca062204db15bb8677e07a51c0cba653d3/docs/policies/beta-release-policy.md)
and the reviewed dependency changes in the issue tracker.

The table below records the initial planning baseline; the live milestones and
open MVP beta scope above reflect subsequent decisions.

| Gate | Acceptance |
| --- | --- |
| [M0](https://github.com/DallasUrbanists/idea-map/milestone/1) Planning baseline | Linked projects, backlog, decision records and v1 capability matrix published. |
| [M1](https://github.com/DallasUrbanists/idea-map/milestone/2) Contributor-ready foundation | Native development, packages, components, focused CI, onboarding and agent guidance are usable from a clean checkout. |
| [M2](https://github.com/DallasUrbanists/idea-map/milestone/3) Deployable platform | Isolated resources, migrations, authenticated queue, deployment, monitoring and restore procedures demonstrated. |
| [M3](https://github.com/DallasUrbanists/idea-map/milestone/4) Private alpha | A draft can be saved, submitted, summarized, reviewed and rendered privately through the complete stack. |
| [M4](https://github.com/DallasUrbanists/idea-map/milestone/5) Public pilot | Public browse/submission/approval/sharing, persistence, accessibility and recovery acceptance pass. |
| [M5](https://github.com/DallasUrbanists/idea-map/milestone/6) Community and enrichment | Verified discussion, live updates, likes/follows, notifications and expanded enrichment are integrated. |
| [M6](https://github.com/DallasUrbanists/idea-map/milestone/7) Full parity and migration | Every retained v1 capability has evidence, legacy data/URLs transition safely and retirement has an approved runbook. |

Project workflow: Backlog → Needs decision → Ready → In Progress → In review → Done. Ready requires resolved prerequisites and concrete acceptance criteria. Done requires evidence appropriate to risk, documentation and security/privacy checks where relevant. Parent trackers close only after their scoped children are accepted. Priority labels P0–P3 distinguish blocking incidents, foundation/launch needs, follow-on work and deferred candidates.

Independent area Projects are navigation and ownership boundaries; shared milestones coordinate delivery. See [implementation issue index](Implementation-Issue-Index).
