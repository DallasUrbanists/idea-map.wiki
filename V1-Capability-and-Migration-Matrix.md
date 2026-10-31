# V1 capability and migration matrix

Reference v1 repository: [DallasUrbanists/improvement-map](https://github.com/DallasUrbanists/improvement-map), committed staging baseline [ee0552e](https://github.com/DallasUrbanists/improvement-map/tree/ee0552e3348a286b69e2540aa332217cdecd28cb). The [pinned route, service and documentation inventory](https://github.com/DallasUrbanists/idea-map/blob/d796261de358e5b218fc6723d80246ba8aa5d53b/docs/migration/v1-parity-matrix.md) in [PR #117](https://github.com/DallasUrbanists/idea-map/pull/117) uses committed source only; classifications and redesign intent remain subject to maintainer review. Committed code alone does not establish the deployed revision or enabled features. [#92](https://github.com/DallasUrbanists/idea-map/issues/92) tracks deeper backend and dataset evidence.

| Capability | V2 ownership / acceptance |
| --- | --- |
| Shared map workspace, retained view, navigation recovery | P05; [#41](https://github.com/DallasUrbanists/idea-map/issues/41) |
| Address search, geolocation, themes and map settings | P05; [#43](https://github.com/DallasUrbanists/idea-map/issues/43) |
| Markers, clustering, density and rail overlays | P05/P08; [#97](https://github.com/DallasUrbanists/idea-map/issues/97), [#96](https://github.com/DallasUrbanists/idea-map/issues/96) |
| Browse list/map ordering and filters | P05; [#44](https://github.com/DallasUrbanists/idea-map/issues/44) |
| Submission location/details, photos (up to 10), captions, refresh-safe drafts | P06; [#50](https://github.com/DallasUrbanists/idea-map/issues/50) |
| Browser dictation; grammar/spelling/clarity assistance | P06/P07; [#51](https://github.com/DallasUrbanists/idea-map/issues/51), [#66](https://github.com/DallasUrbanists/idea-map/issues/66) |
| Idea detail permalink, gallery, sharing, metadata | P05; [#45](https://github.com/DallasUrbanists/idea-map/issues/45) |
| Bookmarks, saved recommended actions and representatives | P05; [#64](https://github.com/DallasUrbanists/idea-map/issues/64) |
| Neighborhood/district boundaries and containing areas | P07 acquisition/P05 display; [#61](https://github.com/DallasUrbanists/idea-map/issues/61), [#65](https://github.com/DallasUrbanists/idea-map/issues/65) |
| Representatives | P07 acquisition/P05 display/save; [#62](https://github.com/DallasUrbanists/idea-map/issues/62), [#65](https://github.com/DallasUrbanists/idea-map/issues/65) |
| Recommended actions | P07 search/generation/P05 display/save; [#63](https://github.com/DallasUrbanists/idea-map/issues/63), [#65](https://github.com/DallasUrbanists/idea-map/issues/65) |
| Street SVG geometry, labels, stops, rail and artwork | P08; [#95](https://github.com/DallasUrbanists/idea-map/issues/95), [#96](https://github.com/DallasUrbanists/idea-map/issues/96), [#98](https://github.com/DallasUrbanists/idea-map/issues/98) |
| Developer renderer gallery /test | P08; [#99](https://github.com/DallasUrbanists/idea-map/issues/99) |
| Streetmix generation, replacement, previews | P09; [#70](https://github.com/DallasUrbanists/idea-map/issues/70), [#72](https://github.com/DallasUrbanists/idea-map/issues/72), [#73](https://github.com/DallasUrbanists/idea-map/issues/73) |
| TV /tv, presenter /remote and audience /audience | P11; [#85](https://github.com/DallasUrbanists/idea-map/issues/85), [#86](https://github.com/DallasUrbanists/idea-map/issues/86), [#87](https://github.com/DallasUrbanists/idea-map/issues/87), [#88](https://github.com/DallasUrbanists/idea-map/issues/88), [#89](https://github.com/DallasUrbanists/idea-map/issues/89), [#90](https://github.com/DallasUrbanists/idea-map/issues/90) |
| Welcome, release notes, installation/PWA behavior | P05; [#46](https://github.com/DallasUrbanists/idea-map/issues/46) |
| Legacy cloud API contracts, provider behavior and datasets | P12; [#92](https://github.com/DallasUrbanists/idea-map/issues/92) |
| Idea/media import and stable identifiers | P12; [#100](https://github.com/DallasUrbanists/idea-map/issues/100) |
| Stable /suggestion/:id URLs and domain transition | P12; [#102](https://github.com/DallasUrbanists/idea-map/issues/102) |
| Browser-local saved content and drafts | P12; [#101](https://github.com/DallasUrbanists/idea-map/issues/101) |
| Code/data/asset attribution and reuse permissions | P12; [#93](https://github.com/DallasUrbanists/idea-map/issues/93) |

Preserve capabilities and permanent links, while permitting redesigned screens. Explicitly record retained, intentionally changed and deferred behavior with reviewer approval and evidence. Do not silently drop a feature because its UI or external service is inconvenient to migrate.

Legacy localStorage is origin-bound. A new origin cannot directly read the old origin's storage; plan an old-origin export/bridge or user-assisted import where feasible and document limitations. Do not promise automatic recovery of every local draft. Preserve stable idea IDs, media provenance and approved publication state during imports; guest ownership requires email verification.

Pilot acceptance and full parity are separate gates. [#103](https://github.com/DallasUrbanists/idea-map/issues/103) owns pilot evidence; [#104](https://github.com/DallasUrbanists/idea-map/issues/104) owns complete parity and retirement acceptance.
