# PLAN.md

## Current state

The repository is an initial 3D room gallery prototype:

- Next.js 14 App Router page rendering a full-screen React Three Fiber canvas.
- A procedurally built 10×10×4 room: textured floor, white ceiling, four light-gray walls, and three 2×2 artworks on the back, left, and right walls.
- All artwork and floor textures use the bundled `/placeholder.svg` asset with size query parameters.
- `OrbitControls` allow rotation around the room with a maximum polar angle of π/2; the camera starts at `[0, 1.5, 5]` with a 75° field of view.
- Drei's `Environment` uses the `apartment` preset with a visible background.
- A vendored shadcn/ui component library, toast/mobile hooks, and Tailwind theme are present from the v0 scaffold but unused by the page.
- Page metadata and public images remain placeholder content.

## Completed

- Initial repository setup and README title (commit `522f5d7`).
- 3D gallery implementation and scaffold files (commit `5f9744b`).

## Open follow-ups

These are reasonable next steps, not implemented functionality:

- Replace placeholder artwork URLs and textures with real gallery assets or configurable image sources.
- Add gallery content such as artwork titles/descriptions and selection behavior if desired.
- Replace placeholder metadata in `app/layout.tsx` and remove unused scaffold files if they are not needed.
- Decide whether to commit a lockfile and add tests/lint checks; `next.config.mjs` currently ignores build-time ESLint and TypeScript errors.
- Add a license if one is intended. No license currently exists in the tracked repository.

## Working rules

- Keep changes aligned with the existing minimal Next.js/TypeScript/Tailwind setup.
- Do not add dependencies, builds, secrets, or functionality speculation without explicit user direction.
