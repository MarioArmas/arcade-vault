# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault is an online platform for playing games and competing for the highest score. It is currently a fresh Create Next App scaffold; no game, scoring or persistence code exists yet.

Work follows **Spec Driven Design** using the `/spec` and `/spec-impl` skills from `Klerith/fernando-skills` (install with `npx skills@latest add Klerith/fernando-skills`). Prefer writing or updating a spec before implementing a feature.

## Commands

- `npm run dev`: dev server (Turbopack). Also rewrites the managed blocks in `AGENTS.md`.
- `npm run build`: production build; also the main type check (`npx tsc --noEmit` for types alone).
- `npm run lint`: ESLint 10 flat config (`eslint.config.mjs`, Next core-web-vitals + TypeScript rules).
- No test runner is configured yet.

## Stack and non-obvious configuration

- **Next.js 16.5 / React 19.3, App Router** (`app/`). The APIs differ from older Next.js: read the matching guide in `node_modules/next/dist/docs/` (`app/`, `architecture/`, `index.md`, `llms.txt`) before writing Next-specific code.
- `next.config.ts` enables `cacheComponents` and `partialPrefetching`. With Cache Components, dynamic data access must sit inside `<Suspense>` or be cached with `"use cache"`; check the docs before fetching data in server components.
- **Tailwind CSS v4** is wired through the `@tailwindcss/turbopack` loader in `next.config.ts` (`turbopack.rules` for `*.css`), not PostCSS: there is no `postcss.config` or `tailwind.config`. Theme tokens live in `app/globals.css` under `@theme inline` (ported from `references/templates/styles.css`; Press Start 2P, JetBrains Mono and Courier Prime from `next/font` in `app/layout.tsx`). Tailwind preflight is intentionally not imported, because the template relies on browser defaults.
- Route props use Next's global generated types (e.g. `LayoutProps<"/">`, `PageProps<...>`), produced in `.next/types` by dev/build.
- Path alias `@/*` maps to the repo root.

## Skills

Usa siempre /frontend-design para diseñar la interfaz de usuario.