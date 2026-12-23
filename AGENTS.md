# AGENTS.md

## Project

Canfly VZM is a minimal Next.js 14 + React Three Fiber room gallery. The only substantive application code is:

- `app/page.tsx` — mounts the gallery.
- `3d-room-gallery.tsx` — Canvas, environment, lighting preset, and orbit controls.
- `Room.tsx` — procedural room geometry with placeholder artwork textures.

Everything under `components/ui/`, plus `hooks/use-mobile.tsx`, `hooks/use-toast.ts`, and `lib/utils.ts`, is a vendored shadcn/ui layer generated for the scaffold. Treat it as third-party/scaffold code unless a task specifically targets it. The current gallery does not render any of those components.

## Constraints and conventions

- Do not claim the placeholder room has features that are not implemented (no artwork metadata, uploads, routing, persistence, or backend).
- The room textures intentionally point at `/placeholder.svg` in `public/`.
- `app/layout.tsx` still has v0 placeholder metadata and imports `app/globals.css`; `styles/globals.css` is currently unused but tracked.
- `next.config.mjs` suppresses ESLint and TypeScript build failures and optionally merges `v0-user-next.config` if present.
- No package lock, installed dependencies, environment files, or license file are tracked. Do not install packages or run builds unless explicitly asked.
- Keep edits focused and preserve existing authorship, commit history, and any license/attribution notices.
- There are no tests configured in the tracked source.

## Verification

Static inspection of the files above is sufficient for documentation-only changes. If code changes are requested, check the affected files for TypeScript and runtime consistency without assuming a dependency install exists.
