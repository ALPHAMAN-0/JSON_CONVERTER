# 2. Architecture constraints

This section lists the limits that shape the design: the technology, the organisation and the
coding conventions.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Browser only. No server code, no API routes, no database. | `README.md`, `index.html`, `src/main.tsx` |
| React 19.1 and TypeScript 5.8 with JSX (`react-jsx`) | `package.json`, `tsconfig.json` |
| Vite 6 as build tool and dev server, with `@vitejs/plugin-react` | `package.json`, `vite.config.ts` |
| PDF parsing with `pdfjs-dist` 5.3 in the browser | `package.json`, `src/lib/pdfConverter.ts` |
| OCR with `tesseract.js` 6 in the browser, English (`eng`) only | `package.json`, `src/lib/ocr.ts` |
| ES modules throughout (`"type": "module"`) | `package.json` |
| Static hosting under the `/JSON_CONVERTER/` base path | `vite.config.ts` |
| Strict TypeScript, with unused locals and parameters as errors | `tsconfig.json` |
| CI runs on Node 20 | `.github/workflows/deploy.yml` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Publish from `main` to GitHub Pages through GitHub Actions. Pages must be set to the GitHub Actions source once. | `.github/workflows/deploy.yml`, `README.md` |
| No lint script is defined. `tsc --noEmit` is the only static check in the scripts. | `package.json` |
| Architecture notes also exist at the repository root (`ARCHITECTURE.md`, `CLAUDE.md`). This docs set does not change them. | Repository root |
| The site is public. Docs must not contain secrets or personal data. | `README.md` (public live site) |

## Conventions

These conventions are seen in the code and in the root `ARCHITECTURE.md`.

| Convention | Background / evidence |
|------------|-----------------------|
| React components are `.tsx` files under `src/components/`. Logic is `.ts` under `src/lib/`. | `src/components/`, `src/lib/` |
| Unit tests sit next to the source, with a `.test.ts` suffix. | `src/lib/structurer.test.ts`, `src/lib/treeBuilder.test.ts` |
| Relative imports have no file extension. | `src/App.tsx`, `src/main.tsx` |
| App state uses a typed reducer with a discriminated-union `Action` type. | `src/App.tsx` |
| Async code guards against stale results with a run counter (`runRef`). A live state mirror (`liveRef`) gives the export the latest state. | `src/App.tsx` |

**Evidence:** `package.json`, `tsconfig.json`, `vite.config.ts`, `.github/workflows/deploy.yml`, `src/App.tsx`
