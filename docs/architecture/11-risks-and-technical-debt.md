# 11. Risks and technical debt

Each item comes from a file in the repo. Mitigations are suggestions. None is already planned in the repo.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Few automated tests. Only the structurer and the tree builder are tested. PDF, OCR, controller, exporter, result builder and UI have no tests. | `src/lib/structurer.test.ts`, `src/lib/treeBuilder.test.ts` are the only test files | Test the pure modules first (`src/lib/resultBuilder.ts`, `src/lib/exporter.ts`). Then mock pdf.js and Tesseract.js for the converters. |
| R-02 | CLEAR does not stop a running OCR job. The worker keeps working and its result is dropped. The controller checks cancellation only before starting the next file. | `src/App.tsx` (`runRef`), `src/lib/convertController.ts`, `src/lib/ocr.ts` | Pass a cancel signal into OCR and reset or terminate the worker when cleared. |
| R-03 | OCR language data is fetched at run time from the default tesseract.js source. The repo does not set `langPath` (inferred from the default library behaviour). | `src/lib/ocr.ts` | Set `langPath` or vendor the `eng` data, and state the network use in `README.md`. |
| R-04 | Version is written twice: `version` in `package.json` and `CONVERTER_VERSION` in code. They can drift. | `package.json`, `src/lib/resultBuilder.ts` | Read one value into both places at build time. |
| R-05 | Base path is fixed to `/JSON_CONVERTER/`. A fork or another host needs a code change. | `vite.config.ts` | Make the base path configurable at build time, and document it. |
| R-06 | `node-fetch` is a dependency, but no source file imports it (inferred from the files read). | `package.json`, `src/` | Remove it if it is unused. Confirm with a search first. |
| R-07 | File picker and file classifier disagree. The picker accepts `image/*`, but the classifier accepts only a fixed list of extensions. Images with other extensions are skipped. | `src/components/DropZone.tsx`, `src/lib/treeBuilder.ts` | Use one list for both, or document the supported extensions in `README.md`. |
| R-08 | Memory use grows with file size. A PDF is read into one buffer. Every page is kept in memory. The whole result is stringified for the preview. | `src/lib/pdfConverter.ts`, `src/components/Inspector.tsx` | Set limits on file size or page count. Stringify the preview lazily. |
| R-09 | Structure rules use fixed thresholds (for example 1.15, 1.9, 0.45, 12). Unusual layouts may be misclassified. | `src/lib/structurer.ts`, `src/lib/pdfConverter.ts` | Add fixture-based tests from real samples before changing thresholds. |
| R-10 | Preview uses `dangerouslySetInnerHTML`. Safety depends on escaping before colouring. | `src/components/Inspector.tsx`, `src/lib/highlight.ts` | Keep the escape step. Add a test with markup in a value. |
| R-11 | Accessibility is partial. No audit is recorded. | `src/components/FileTree.tsx`, `src/App.tsx` | Test with keyboard and a screen reader, then fix gaps. |
| R-12 | No lint script. `tsc --noEmit` is the only static check. | `package.json` | Add a linter and a `lint` script, or record why not. |
| R-13 | Architecture notes are kept in several places: root `ARCHITECTURE.md`, `CLAUDE.md`, root component notes, and this `docs/` set. They can drift apart. | repo root files | Keep one source of truth, and link the others to it. |
