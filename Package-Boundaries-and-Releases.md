# Package boundaries and releases

Start with one pnpm monorepo and independently versioned/publishable packages for the SVG street diagram renderer and Streetmix generator. Separate repositories are not required for code reuse or isolated tests. Reconsider repository splits only when ownership, release lifecycle or external consumers justify the coordination cost.

Each package owns a documented public API, exports/types, license/asset provenance, fixtures, targeted tests, changelog and release procedure. Keep app authentication, database access and framework globals outside package cores; inject provider clients/configuration through explicit contracts. A small app adapter owns queue integration, credentials and persistence.

Renderer scope includes street geometry, road cleanup, labels, rail shared corridors, stops, agency artwork and developer workbench/gallery. Prefer deterministic fixtures and focused geometry/SVG assertions; rasterize safe outputs for social previews where needed. Audit imported artwork and geographic source licenses independently of the app's Apache license.

Streetmix scope includes generation/replacement, provider authorization, quotas, retry-safe operations, safe thumbnail retrieval/storage and app/presentation integration. Tests use provider contracts/mocks by default; live provider checks are bounded and opt-in.

Use independent versions and a reviewed release mechanism such as Changesets. Publishing to npm is a later authorized release operation, not part of this planning pass. Keep dependency direction explicit and prevent app imports from package cores.
