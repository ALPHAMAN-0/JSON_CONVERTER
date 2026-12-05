# ADR-0002: Use React, Vite and TypeScript for the frontend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app has a file tree, drop zone, counters, a preview panel and a conversion queue. The state changes often as files convert. The codebase is typed and strict (`tsconfig.json`). The output is static files for GitHub Pages (`vite.config.ts`). The dependencies are React 19, Vite 6, TypeScript 5.8 and the Vite React plugin (`package.json`).

## Decision
We build the UI with React 19 components written in TSX, in a Vite 6 project, with TypeScript in strict mode.

## Alternatives Considered
### Alternative 1: Plain TypeScript or JavaScript with no UI framework
- **Pros**: No framework to learn or update. Smaller bundle. (inferred)
- **Cons**: The drop zone, tree and preview need manual DOM updates. The state would need a custom store.
- **Why not**: The repo does not say. (inferred) The reducer in `src/App.tsx` is written in React terms.

### Alternative 2: A server-rendering framework such as Next.js
- **Pros**: Routing and build tooling included.
- **Cons**: Needs a server or a static export step. The app has one page and no server.
- **Why not**: The repo does not say. (inferred) The static build with Vite is simpler for GitHub Pages.

## Consequences
### Positive
- Components in `src/components/` are small and typed.
- The build is one command (`npm run build`).

### Negative
- React and Vite are dependencies to keep up to date.

### Risks
- Vite's base path must match the repo name (`vite.config.ts`). See `docs/architecture/11-risks-and-technical-debt.md`, R-05.
