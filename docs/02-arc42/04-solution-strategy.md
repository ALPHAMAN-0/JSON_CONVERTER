# 4. Solution strategy

This section lists the main choices, how the quality goals are met, and how the system is split.
Each choice links to its ADR, or says why no ADR exists.

## Technology and decision summary

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Stateful UI with typed components | React 19 with TSX components and a typed reducer in `src/App.tsx` | [ADR-0002](../04-adr/0002-react-vite-typescript-frontend.md) |
| Static build for GitHub Pages | Vite 6 builds to `dist/` | [ADR-0002](../04-adr/0002-react-vite-typescript-frontend.md) |
| Private files stay on the device | Client-only app, no backend, no upload code | [ADR-0003](../04-adr/0003-client-only-no-backend.md) |
| Exact text from PDFs, with positions | `pdfjs-dist` text layer | [ADR-0004](../04-adr/0004-pdfjs-and-tesseract-for-extraction.md) |
| OCR for images and scanned pages | Tesseract.js, one shared worker, jobs run one at a time | [ADR-0004](../04-adr/0004-pdfjs-and-tesseract-for-extraction.md) |
| Structured blocks without a model | Fixed rules and thresholds on positioned lines | [ADR-0005](../04-adr/0005-rule-based-structure-detection.md) |
| Publish on each change to `main`, after tests | GitHub Actions builds and GitHub Pages hosts | [ADR-0006](../04-adr/0006-github-pages-static-hosting.md) |
| One output shape for PDF and image | One converter per file kind that returns the same result type (`src/lib/resultBuilder.ts`) | Not applicable: a small, observed structure in `src/lib/`; no separate ADR |
| Limit the load of heavy jobs | Two conversions at once, OCR serialised (`src/lib/convertController.ts`, `src/lib/ocr.ts`) | Not applicable: a code constant with a comment; no separate ADR |
| Keep the state simple | Typed reducer, no state library | Not applicable: no state library in `package.json`; no separate ADR |

## How the quality goals are met

- **Security (privacy):** no upload code path, and the output is written only to a download
  ([arc42 §10](10-quality-requirements.md), QS-01).
- **Performance efficiency:** at most two conversions at once, OCR serialised, render and preview
  caps ([arc42 §8](08-crosscutting-concepts.md)).
- **Reliability:** errors stay on the file that failed, and CLEAR makes late results inert.
- **Maintainability:** strict TypeScript, unit tests and a build in the deploy workflow.
- **Usability:** a tree with per-file status, counters and a preview. Accessibility is partial.

## Decomposition

The app is split into three layers:

1. **UI** in `src/components/` and the root `src/App.tsx`.
2. **Conversion** in `src/lib/`: the controller picks a converter, the converters call OCR and the
   structurer, and the result builder makes the JSON.
3. **Workspace and export** in `src/lib/treeBuilder.ts` and `src/lib/exporter.ts`.

See [§5 Building block view](05-building-block-view.md) for the modules and
[C4 Level 3](../03-c4-model/03-component.md) for the diagram.

**Evidence:** `src/App.tsx`, `src/lib/convertController.ts`, `src/lib/ocr.ts`, `src/lib/resultBuilder.ts`, `package.json`, `vite.config.ts`
