# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Browser only. No server code, no API routes, no database. | `README.md`, `index.html`, `src/main.tsx` |
| React 19 and TypeScript 5.8 with JSX (`react-jsx`) | `package.json`, `tsconfig.json` |
| Vite 6 as build tool and dev server, with the React plugin | `package.json`, `vite.config.ts` |
| PDF parsing with `pdfjs-dist` 5.x in the browser | `package.json`, `src/lib/pdfConverter.ts` |
| OCR with `tesseract.js` 6.x in the browser, English (`eng`) only | `package.json`, `src/lib/ocr.ts` |
| ES modules throughout (`"type": "module"`) | `package.json` |
| Static hosting under the /JSON_CONVERTER/ base path | `vite.config.ts` |
| Strict TypeScript, unused locals and parameters are errors | `tsconfig.json` |
| CI runs on Node 20 | `.github/workflows/deploy.yml` |

## Organisational constraints

| Constraint | Source |
|------------|--------|
| Publish from the `main` branch to GitHub Pages through GitHub Actions. Pages must be set to the GitHub Actions source once. | `.github/workflows/deploy.yml`, `README.md` |
| No lint script is defined. Type checking (`tsc --noEmit`) is the only static check in scripts. | `package.json` |
| Architecture notes also exist at the repo root (`ARCHITECTURE.md`, `CLAUDE.md`). This set does not change them. | repo root |

## Conventions

These conventions are observed in the code and in `ARCHITECTURE.md`.

- React components are `.tsx` files under `src/components/`. Logic is `.ts` under `src/lib/`.
- Unit tests sit next to the source, with a .test.ts suffix (`src/lib/structurer.test.ts`, `src/lib/treeBuilder.test.ts`).
- Relative imports have no file extension (`src/App.tsx`, `src/main.tsx`).
- App state uses a typed reducer with a discriminated-union `Action` type (`src/App.tsx`).
- Async code guards against stale results with refs (`runRef`, `liveRef` in `src/App.tsx`).
