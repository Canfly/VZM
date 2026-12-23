# Canfly VZM

A Next.js 14 application that displays a simple 3D room gallery in the browser. The current scene is a placeholder: a square room with a textured floor, four walls, a ceiling, and three square artworks, all using the bundled placeholder SVG images. The camera can orbit around the room.

## Stack and structure

- **Next.js** (`app/` router) with React 18, TypeScript, and Tailwind CSS.
- **React Three Fiber** and **Drei** for the 3D scene (`@react-three/fiber`, `@react-three/drei`).
- `app/page.tsx` renders `RoomGallery` from `3d-room-gallery.tsx`.
- `3d-room-gallery.tsx` sets up the `<Canvas>`, an `apartment` environment background, the room, and `OrbitControls`.
- `Room.tsx` builds the floor, ceiling, walls, and three artworks. The textures are loaded from `/placeholder.svg` with query-string size hints.
- `components/ui/`, `hooks/use-toast.ts`, `hooks/use-mobile.tsx`, and `lib/utils.ts` are the standard shadcn/ui component layer and helpers. They are not used by the current gallery page.
- `public/` contains the placeholder image assets.
- `app/globals.css` and `styles/globals.css` define Tailwind directives and theme variables. Both files exist; only `app/globals.css` is imported by `app/layout.tsx`.
- `next.config.mjs` ignores ESLint and TypeScript errors during builds, leaves Next.js image optimization disabled, merges an optional untracked `v0-user-next.config`, and enables several experimental build options.
- `components.json` records the shadcn/ui configuration (neutral base color, CSS variables, `@/` path alias).

## Running locally

The project has no lockfile and no committed `node_modules`. Install dependencies with your package manager of choice, then use the scripts in `package.json`:

```bash
npm run dev    # start the Next.js development server
npm run build  # production build
npm run start  # serve the production build
npm run lint   # run Next.js lint
```

The page metadata currently uses the default v0 placeholders (`title: "v0 App"` and `description: "Created with v0"`).

## Repository history

Tracked history contains two commits from January 2025 by Adiom Timur:

1. `522f5d7` (`first commit`) — added this README title.
2. `5f9744b` (`3D gallery`) — added the Next.js app, shadcn/ui components, and initial room gallery.

No license file is included in the tracked repository.
