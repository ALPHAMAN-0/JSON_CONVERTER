# Requirements traceability matrix

## Sources

Requirements come from two places:

- `README.md` in the repo: the feature list, the output shape, the privacy statement and the deployment notes.
- Code and config files: rows marked `Inferred from code` describe behaviour the code shows but the README does not list.

Matrix written on 2026-12-05 from the files in the repo. The repo has no issue or requirements file.

## Status legend

- **Implemented**: the code for the requirement is present. Behaviour is checked by reading only, unless a test is listed.
- **Partial**: the code covers part of the requirement. The gap is named in the row or in the Gaps list.
- **Not implemented**: described in the docs but missing from the code.
- **Unverified**: cannot be told from static reading. No row has this status.

## Main table

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Convert text-based PDF pages to JSON with text positions | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-pdfjs-and-tesseract-for-extraction.md) | `src/lib/pdfConverter.ts` | None (no automated test) | Implemented |
| FR-02 | Convert PNG, JPG, WEBP, BMP, GIF and AVIF images to JSON through OCR. GIF and AVIF depend on browser support. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-pdfjs-and-tesseract-for-extraction.md) | `src/lib/imageConverter.ts`, `src/lib/ocr.ts` | None (no automated test) | Implemented |
| FR-03 | OCR a PDF page that has fewer than 12 text characters | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-pdfjs-and-tesseract-for-extraction.md) | `src/lib/pdfConverter.ts` | None (no automated test) | Implemented |
| FR-04 | Detect headings and give each a level from 1 to 6 | `README.md` | [§4](../architecture/04-solution-strategy.md), [ADR-0005](../adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-05 | Join wrapped paragraph lines and repair hyphenated line breaks | `README.md` | [§4](../architecture/04-solution-strategy.md), [ADR-0005](../adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-06 | Detect list items and remove the list marker from the text | `README.md` | [§4](../architecture/04-solution-strategy.md), [ADR-0005](../adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-07 | Detect `Key: value` lines as key-value blocks | `README.md` | [§4](../architecture/04-solution-strategy.md), [ADR-0005](../adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-08 | Detect tables from aligned columns | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-09 | Show a folder upload as a collapsible tree. Tests cover tree building only, not collapsing. | `README.md` | [§5](../architecture/05-building-block-view.md) | `src/lib/treeBuilder.ts`, `src/components/FileTree.tsx`, `src/components/DropZone.tsx` | `src/lib/treeBuilder.test.ts` | Implemented |
| FR-10 | Mark unsupported files as skipped and ignore junk files such as .DS_Store files | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/lib/treeBuilder.ts`, `src/App.tsx` | `src/lib/treeBuilder.test.ts` | Implemented |
| FR-11 | Output one JSON document per file with converter, source, pages, full text and stats | `README.md` | [§4](../architecture/04-solution-strategy.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/resultBuilder.ts`, `src/types.ts` | None (no automated test) | Implemented |
| FR-12 | Copy and download the JSON of the selected file | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/Inspector.tsx`, `src/lib/exporter.ts` | None (no automated test) | Implemented |
| FR-13 | Download one combined workspace.json that mirrors the folder tree | `README.md` | [§5](../architecture/05-building-block-view.md) | `src/lib/exporter.ts`, `src/App.tsx` | None (no automated test) | Implemented |
| FR-14 | Run at most two file conversions at the same time | Inferred from code | [§6](../architecture/06-runtime-view.md) | `src/lib/convertController.ts` | None (no automated test) | Implemented |
| FR-15 | CLEAR empties the workspace and ignores results from conversions that are still running. An OCR job already running is not stopped. | Inferred from code | [§6](../architecture/06-runtime-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `src/App.tsx`, `src/lib/convertController.ts` | None (no automated test) | Implemented |
| FR-16 | Show a readable message for password-protected or invalid PDFs and for unreadable images | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts` | None (no automated test) | Implemented |
| FR-17 | Show at most 400000 characters of JSON in the preview and say so when it is cut | Inferred from code | [§5](../architecture/05-building-block-view.md), [§10](../architecture/10-quality-requirements.md) | `src/components/Inspector.tsx` | None (no automated test) | Implemented |
| FR-18 | Give OCR blocks a confidence score from 0 to 100 | `README.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/ocr.ts`, `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| NFR-01 | Process files only in the browser. No upload of user files. | `README.md` | [§3](../architecture/03-context-and-scope.md), [ADR-0003](../adr/0003-client-only-no-backend.md) | `src/App.tsx`, `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts` | None (no automated test) | Implemented |
| NFR-02 | Run tests and build before each GitHub Pages deploy | `.github/workflows/deploy.yml` | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-github-pages-static-hosting.md) | `.github/workflows/deploy.yml` | `src/lib/structurer.test.ts`, `src/lib/treeBuilder.test.ts` (run by the CI test step) | Implemented |
| NFR-03 | Strict TypeScript checks with no emitted files | `tsconfig.json` | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-react-vite-typescript-frontend.md) | `tsconfig.json`, `package.json` | None (type check runs in the build step, not a test) | Implemented |
| NFR-04 | Cap the OCR render size and the preview size | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `src/components/Inspector.tsx` | None (no automated test) | Partial (caps exist, but there is no file size or page count limit) |
| NFR-05 | Expose controls and status to assistive technology with roles and labels | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `src/App.tsx`, `src/components/FileTree.tsx` | None (no automated test) | Partial (some roles and labels exist, no audit) |
| NFR-06 | Publish as a static site on GitHub Pages under the /JSON_CONVERTER/ base path | `README.md` | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-github-pages-static-hosting.md) | `vite.config.ts`, `.github/workflows/deploy.yml` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 24 in total, 18 functional (FR) and 6 non-functional (NFR).
- With automated tests: 9 (8 FR and 1 NFR). The tests are the 10 cases in `src/lib/structurer.test.ts` and the 5 cases in `src/lib/treeBuilder.test.ts`.
- Without automated tests: 15.
- Partial: 2 (NFR-04, NFR-05).
- Not implemented: 0.
- Unverified: 0.

## Gaps

Requirements without automated tests:

- FR-01, FR-02, FR-03: PDF and image conversion, and the OCR fallback.
- FR-11: result document shape.
- FR-12, FR-13: copy, download and workspace export.
- FR-14, FR-15: conversion concurrency and CLEAR.
- FR-16, FR-17: error messages and preview cap.
- NFR-01, NFR-03, NFR-04, NFR-05, NFR-06.

Partial requirements:

- NFR-04: no limit on file size or page count. See `docs/architecture/11-risks-and-technical-debt.md`, R-08.
- NFR-05: no accessibility audit. See R-11.

Documented features missing from the code: none found. One wording point: `README.md` says the OCR fallback is for pages with "no text layer". The code uses a threshold of fewer than 12 characters (`src/lib/pdfConverter.ts`). The row FR-03 follows the code.
