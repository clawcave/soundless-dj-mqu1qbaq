# Soundless DJ

A playful “silent music” mixer where users build a track using only animated patterns: pick up to 8 loop cards (pulse, waves, dots, glitch, bounce), assign each a tempo and intensity, and watch the canvas visualize the combined rhythm. The app includes a timeline grid, start/stop/loop controls, preset packs, and the ability to save/share mixes via localStorage export/import JSON—all entirely client-side in a single React + Vite SPA with Tailwind and shadcn/ui.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
