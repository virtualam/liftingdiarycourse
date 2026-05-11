# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # start dev server at http://localhost:3000
npm run build    # production build
npm run lint     # run ESLint
```

No test runner is configured yet.

## Stack

- **Next.js 16** with the App Router (`src/app/`)
- **React 19**
- **Tailwind CSS v4** (configured via `@tailwindcss/postcss` in `postcss.config.mjs`)
- **TypeScript**

## Architecture

This is a fresh `create-next-app` scaffold for a lifting diary application. The App Router root is `src/app/`:

- `layout.tsx` — root layout; loads Geist Sans and Geist Mono via `next/font/google`, applies them as CSS variables
- `page.tsx` — home route (`/`)
- `globals.css` — global styles

New routes go in `src/app/<route>/page.tsx`. Shared components should be placed in `src/components/`. There is currently no database, auth, or API layer.
