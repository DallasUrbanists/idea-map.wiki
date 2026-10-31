# V1 capability and migration matrix

Reference v1 repository: [DallasUrbanists/improvement-map](https://github.com/DallasUrbanists/improvement-map), inspected baseline commit [ee0552e](https://github.com/DallasUrbanists/improvement-map/tree/ee0552e3348a286b69e2540aa332217cdecd28cb). Local uncommitted work observed during planning is not part of that immutable baseline; audit it separately before migration. Treat this as an initial capability inventory requiring evidence in `12.matrix` and `12.backend`.

| Capability | V2 ownership / acceptance |
| --- | --- |
| Shared map workspace, retained view, navigation recovery | P05; `05.map` |
| Address search, geolocation, themes and map settings | P05; `05.search` |
| Markers, clustering, density and rail overlays | P05/P08; `05.markers`, `08.rail` |
| Browse list/map ordering and filters | P05; `05.browse` |
| Submission location/details, photos (up to 10), captions, refresh-safe drafts | P06; `06.wizard` |
| Browser dictation; grammar/spelling/clarity assistance | P06/P07; `06.speech`, `07.assist` |
| Idea detail permalink, gallery, sharing, metadata | P05; `05.details` |
| Bookmarks, saved recommended actions and representatives | P05; `05.saved` |
| Neighborhood/district boundaries and containing areas | P07 acquisition/P05 display; `07.boundaries`, `05.sections` |
| Representatives | P07 acquisition/P05 display/save; `07.reps`, `05.sections` |
| Recommended actions | P07 search/generation/P05 display/save; `07.actions`, `05.sections` |
| Street SVG geometry, labels, stops, rail and artwork | P08; `08.streets`, `08.rail`, `08.stops` |
| Developer renderer gallery /test | P08; `08.release` |
| Streetmix generation, replacement, previews | P09; `09.generate`, `09.images`, `09.integrate` |
| TV /tv, presenter /remote and audience /audience | P11; `11.contract`, `11.pairing`, `11.remote`, `11.tv`, `11.audience`, `11.sync` |
| Welcome, release notes, installation/PWA behavior | P05; `05.welcome` |
| Legacy cloud API contracts, provider behavior and datasets | P12; `12.backend` |
| Idea/media import and stable identifiers | P12; `12.import` |
| Stable /suggestion/:id URLs and domain transition | P12; `12.cutover` |
| Browser-local saved content and drafts | P12; `12.local` |
| Code/data/asset attribution and reuse permissions | P12; `12.license` |

Preserve capabilities and permanent links, while permitting redesigned screens. Explicitly record retained, intentionally changed and deferred behavior with reviewer approval and evidence. Do not silently drop a feature because its UI or external service is inconvenient to migrate.

Legacy localStorage is origin-bound. A new origin cannot directly read the old origin's storage; plan an old-origin export/bridge or user-assisted import where feasible and document limitations. Do not promise automatic recovery of every local draft. Preserve stable idea IDs, media provenance and approved publication state during imports; guest ownership requires email verification.

Pilot acceptance and full parity are separate gates. `12.pilot` owns pilot evidence; `12.parity` owns complete parity and retirement acceptance.
