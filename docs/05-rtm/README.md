# Requirements Traceability Matrix

The requirements come from two sources, in this order of trust: the written feature list, output
shape, privacy statement and deployment notes in `README.md`, and behaviour that the code clearly
implements (marked `Inferred from code`). The repository has no issue or requirements file. The
matrix was traced against commit `141eeac` (the repository HEAD on 2026-12-06). IDs are never
renumbered or reused.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Convert text-based PDF pages to JSON with text positions | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-pdfjs-and-tesseract-for-extraction.md) | `src/lib/pdfConverter.ts` | None (no automated test) | Implemented |
| FR-02 | Convert PNG, JPG, WEBP, BMP, GIF and AVIF images to JSON through OCR. GIF and AVIF depend on browser support. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-3-image-is-converted-by-ocr), [ADR-0004](../04-adr/0004-pdfjs-and-tesseract-for-extraction.md) | `src/lib/imageConverter.ts`, `src/lib/ocr.ts` | None (no automated test) | Implemented |
| FR-03 | OCR a PDF page that has fewer than 12 text characters | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-2-pdf-page-falls-back-to-ocr), [ADR-0004](../04-adr/0004-pdfjs-and-tesseract-for-extraction.md) | `src/lib/pdfConverter.ts` | None (no automated test) | Implemented |
| FR-04 | Detect headings and give each a level from 1 to 6 | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0005](../04-adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-05 | Join wrapped paragraph lines and repair hyphenated line breaks | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0005](../04-adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-06 | Detect list items and remove the list marker from the text | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0005](../04-adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-07 | Detect `Key: value` lines as key-value blocks | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0005](../04-adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-08 | Detect tables from aligned columns | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-rule-based-structure-detection.md) | `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-09 | Show a folder upload as a collapsible tree. Tests cover tree building only, not collapsing. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `src/lib/treeBuilder.ts`, `src/components/FileTree.tsx`, `src/components/DropZone.tsx` | `src/lib/treeBuilder.test.ts` | Implemented |
| FR-10 | Mark unsupported files as skipped and ignore junk files such as `.DS_Store` | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `src/lib/treeBuilder.ts`, `src/App.tsx` | `src/lib/treeBuilder.test.ts` (tests the extension classifier only, not junk filtering) | Implemented |
| FR-11 | Output one JSON document per file with converter, source, pages, full text and stats | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [§8](../02-arc42/08-crosscutting-concepts.md#output-format) | `src/lib/resultBuilder.ts`, `src/types.ts` | None (no automated test) | Implemented |
| FR-12 | Copy and download the JSON of the selected file | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/components/Inspector.tsx`, `src/lib/exporter.ts` | None (no automated test) | Implemented |
| FR-13 | Download one combined `workspace.json` that mirrors the folder tree | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/lib/exporter.ts`, `src/App.tsx` | None (no automated test) | Implemented |
| FR-14 | Run at most two file conversions at the same time | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#concurrency) | `src/lib/convertController.ts` | None (no automated test) | Implemented |
| FR-15 | CLEAR empties the workspace and ignores results from conversions that are still running. An OCR job already running is not stopped. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-4-visitor-clicks-clear-during-conversion), [§11](../02-arc42/11-risks-and-technical-debt.md) | `src/App.tsx`, `src/lib/convertController.ts` | None (no automated test) | Implemented |
| FR-16 | Show a readable message for password-protected or invalid PDFs and for unreadable images | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts` | None (no automated test) | Implemented |
| FR-17 | Show at most 400000 characters of JSON in the preview and say so when it is cut | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§10](../02-arc42/10-quality-requirements.md) | `src/components/Inspector.tsx` | None (no automated test) | Implemented |
| FR-18 | Give OCR blocks a confidence score from 0 to 100 | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#output-format) | `src/lib/ocr.ts`, `src/lib/structurer.ts` | `src/lib/structurer.test.ts` | Implemented |
| FR-19 | Show each file's status (queued, processing, done, error, skipped) in the tree and its progress in the output panel, with counters for files, done, blocks, words and errors | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md#scenario-1-visitor-drops-a-folder) | `src/components/FileTree.tsx`, `src/components/Inspector.tsx`, `src/App.tsx` | None (no automated test) | Implemented |
| FR-20 | Report folder entries that cannot be read, and skip them without stopping the rest of the drop | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `src/lib/treeBuilder.ts`, `src/components/DropZone.tsx`, `src/App.tsx` | None (no automated test) | Implemented |
| FR-21 | Accept a dropped or picked single file, or a dropped or picked folder, through the drop area and the SELECT buttons | `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `src/components/DropZone.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Process files only in the browser. No upload of user files. | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [ADR-0003](../04-adr/0003-client-only-no-backend.md) | `src/App.tsx`, `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts` | None (no automated test) | Implemented |
| NFR-02 | Run tests and build before each GitHub Pages deploy | `.github/workflows/deploy.yml` | [§7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-github-pages-static-hosting.md) | `.github/workflows/deploy.yml` | `src/lib/structurer.test.ts`, `src/lib/treeBuilder.test.ts` (run by the CI test step) | Implemented |
| NFR-03 | Strict TypeScript checks with no emitted files | `tsconfig.json` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-react-vite-typescript-frontend.md) | `tsconfig.json`, `package.json` | None (type check runs in the build step, not a test) | Implemented |
| NFR-04 | Cap the OCR render size and the preview size | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#concurrency), [§11](../02-arc42/11-risks-and-technical-debt.md) | `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `src/components/Inspector.tsx` | None (no automated test) | Partial |
| NFR-05 | Expose controls and status to assistive technology with roles and labels | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#accessibility), [§10](../02-arc42/10-quality-requirements.md) | `src/App.tsx`, `src/components/FileTree.tsx` | None (no automated test) | Partial |
| NFR-06 | Publish as a static site on GitHub Pages under the `/JSON_CONVERTER/` base path | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-github-pages-static-hosting.md) | `vite.config.ts`, `.github/workflows/deploy.yml` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 27 (21 FR, 6 NFR) |
| With an automated test | 9 (8 FR, 1 NFR) |
| Implemented / Partial / Not implemented / Unverified / Removed | 25 / 2 / 0 / 0 / 0 |

## Gaps

Requirements without an automated test (18): FR-01, FR-02, FR-03, FR-11, FR-12, FR-13, FR-14,
FR-15, FR-16, FR-17, FR-19, FR-20, FR-21, NFR-01, NFR-03, NFR-04, NFR-05, NFR-06.

Partial requirements:

- NFR-04: no limit on file size or page count. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-08.
- NFR-05: no accessibility audit. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-11.

Other gaps:

- FR-03: `README.md` says the OCR fallback is for pages with "no text layer". The code uses a
  threshold of fewer than 12 characters (`src/lib/pdfConverter.ts`). The row follows the code.
- FR-10: the junk-file filter (`.DS_Store`, `Thumbs.db`, `desktop.ini`, dot-files) has no test.
- FR-02: GIF and AVIF decoding depends on the browser, and no test covers either format.
- FR-09: the tests cover tree building only. Collapsing in `FileTree.tsx` has no test.
- No requirement is stated in the README and missing from the code.
