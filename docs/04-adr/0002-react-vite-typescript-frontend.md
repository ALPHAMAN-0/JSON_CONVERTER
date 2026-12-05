---
status: accepted
date: 2026-07-10
decision-makers: project maintainers
---

# Use React, Vite and TypeScript for the frontend

## Context and Problem Statement

The app shows a folder tree, a drop zone, counters, a JSON preview and a conversion queue.
File states change often while files convert. The code must stay strictly typed, and the build
must produce static files for GitHub Pages ([ADR-0006](0006-github-pages-static-hosting.md)).
Which UI framework and build tool should it use?

## Decision Drivers

* Many small UI parts change while conversions run (tree, counters, output panel)
* Strict type checks on the code
* A static build with one command
* No server runtime ([ADR-0003](0003-client-only-no-backend.md))

## Considered Options

* React 19 with TSX components, Vite 6 and TypeScript 5.8 in strict mode
* Plain TypeScript with no UI framework (inferred)
* Next.js, a server-rendering framework (inferred)

## Decision Outcome

Chosen option: "React 19 with TSX components, Vite 6 and TypeScript 5.8 in strict mode", because
the UI is stateful and split into components, and Vite builds the static files that GitHub
Pages serves with `npm run build`.

### Consequences

* Good, because components in `src/components/` are small and typed.
* Good, because `npm run build` runs the type check and the bundle in one step.
* Bad, because React and Vite are dependencies to keep up to date.

### Confirmation

`package.json` lists `react`, `vite` and `typescript`. `tsconfig.json` sets `"strict": true`,
and `npm run build` runs `tsc --noEmit` before `vite build`. The root component in `src/App.tsx`
uses a typed reducer.

## Pros and Cons of the Options

### Plain TypeScript with no UI framework

* Good, because there is no framework to learn or update (inferred).
* Bad, because the drop zone, tree and preview would need manual DOM updates, and the state
  would need a custom store (inferred).

### Next.js

* Good, because routing and build tooling are included (inferred).
* Bad, because it needs a server or a static export step, and the app has one page and no
  server (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`package.json`, `tsconfig.json`, `vite.config.ts`, `src/App.tsx`, `src/main.tsx`. The date is the
first commit that added `package.json` with these dependencies (`53ea009`, 2026-07-10). The
original reasoning was not recorded; points marked (inferred) are reconstructed. The Vite base
path must match the repository name (`vite.config.ts`, see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-05).
