# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Arcade Vault: online platform to play games and compete for highest score (per README, written in Spanish). Currently a fresh Create Next App scaffold (`app/page.tsx`, `app/layout.tsx` still default). README says the project follows spec-driven design (`/spec` and `/spec-impl` skills from `Klerith/fernando-skills`, installed via `npx skills@latest add Klerith/fernando-skills`).

## Commands

```bash
npm run dev      # next dev
npm run build    # next build
npm run start    # next start
npm run lint     # eslint (flat config, eslint.config.mjs)
npx tsc --noEmit # typecheck
```

No test runner configured.

## Next.js version warning

Next 16.5.1 / React 19.3.1. Has breaking changes vs. training data. Read relevant guide in `node_modules/next/dist/docs/` (`app/`, `architecture/`, `pages/`, `messages/`, `index.md`, `llms.txt`) before writing Next code. Heed deprecation notices. `AGENTS.md` is auto-written by `next dev`; commit it, do not strip it.

## Architecture notes

- App Router only (`app/`). Path alias `@/*` maps to repo root.
- `next.config.ts` enables `cacheComponents: true`, `partialPrefetching: true`, and `experimental.agentFeedback`. `cacheComponents` changes caching/dynamic-rendering semantics: check docs before fetching data or using request APIs in components.
- Root layout uses typed global `LayoutProps<"/">` (no import needed) and `next/font/google` Geist fonts exposed as `--font-geist-sans` / `--font-geist-mono`.
- Tailwind v4 via `@import "tailwindcss"` in `app/globals.css`, with theme tokens in `@theme inline`. Wired through a Turbopack rule using `@tailwindcss/turbopack` in `next.config.ts` (not PostCSS). Dark mode via `prefers-color-scheme` CSS variables.
