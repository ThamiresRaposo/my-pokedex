# AI Agent Guide for my-pokedex

## Purpose
This file helps AI coding agents understand the repository, its conventions, and how to work safely in the codebase.

## Project overview
- Framework: Next.js 15 with TypeScript
- Styling: Tailwind CSS
- Data source: PokeAPI via a local API route
- Core app: `src/app/page.tsx` renders `PokedexApp`, which is a client component with search, selection, and pagination.

## Key files
- `src/app/page.tsx` — root page, server component that loads the first batch of Pokémon
- `src/app/components/PokedexApp.tsx` — client component for interactive UI state
- `src/app/components/Header.tsx` — search bar and counters
- `src/app/components/PokemonCard.tsx` — Pokémon card UI and selection behavior
- `src/app/api/pokemon/route.ts` — app route proxying requests to the PokeAPI
- `src/lib/api.ts` — shared fetch helpers and data loading logic
- `src/lib/types.ts` — TypeScript definitions for Pokémon data
- `next.config.ts` — remote image host config for `next/image`

## Commands
- `npm install`
- `npm run dev` — start local dev server
- `npm run build` — production build
- `npm run lint` — run ESLint
- `npm test` — run Jest tests
- `npm run serve-docs` — serve workshop docs locally on port 4000

## CI behavior
The repository CI runs on the `main` branch and executes:
- `npm ci`
- `npm run lint`
- `npm run build`

## Conventions
- Use the `@/` alias for imports from `src/`
- `use client` is required for interactive components in `src/app/components`
- Keep UI state in `PokedexApp` and avoid mixing it into server-rendered components
- The API route should handle network failures gracefully and return JSON errors
- Prefer linking to existing docs in `README.md` and `docs/` rather than duplicating workshop material

## Notes for agents
- Do not modify `workshop/` or `docs/` unless the task explicitly involves workshop content or documentation.
- Focus feature work on the app under `src/app` and shared code under `src/lib`.
- The app currently has starter scope: search, card selection, pagination, and initial Pokémon loading.
- If tests are added, follow the existing Jest configuration in `jest.config.js`.
- Existing `.github/agents` files define specialized TDD agents; use root guidance here for general repository context.

## Useful links
- [README](./README.md)
- [Workshop docs](./docs/)
