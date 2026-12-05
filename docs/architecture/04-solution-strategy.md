# 4. Solution strategy

The table lists the main choices. Each choice links to its ADR, or says why no ADR exists.

| Area | Choice | Why (short) | Record |
|------|--------|-------------|--------|
| UI framework | React 19 with TSX components | Component panels and a typed reducer in `src/App.tsx` | [ADR-0002](../adr/0002-react-vite-typescript-frontend.md) |
| Build and dev server | Vite 6 | Static build to `dist/` for GitHub Pages | [ADR-0002](../adr/0002-react-vite-typescript-frontend.md) |
| Deployment model | Client-only app, no backend | Privacy statement in `README.md` | [ADR-0003](../adr/0003-client-only-no-backend.md) |
| PDF text | pdf.js (`pdfjs-dist`) text layer with positions | Text items carry positions used for line and column detection | [ADR-0004](../adr/0004-pdfjs-and-tesseract-for-extraction.md) |
| OCR | Tesseract.js, one shared worker, jobs queued | Images and scanned pages | [ADR-0004](../adr/0004-pdfjs-and-tesseract-for-extraction.md) |
| Structure detection | Fixed rules and thresholds on positioned lines | Turns lines into typed blocks without a model | [ADR-0005](../adr/0005-rule-based-structure-detection.md) |
| Hosting | GitHub Pages through GitHub Actions on each push to `main` | Static site, no server | [ADR-0006](../adr/0006-github-pages-static-hosting.md) |
| Conversion pipeline | One converter per file kind that returns the same result type | Keeps PDF and image output the same shape (`src/lib/resultBuilder.ts`) | Not applicable: small, observed structure in `src/lib/`; no separate ADR |
| Concurrency | Two conversions in parallel, OCR serialized | Avoids too many parallel heavy jobs (`src/lib/convertController.ts`, `src/lib/ocr.ts`) | Not applicable: a code constant with a comment, no separate ADR |
| State | Typed reducer in `src/App.tsx`, no state library | Single root component owns all file state | Not applicable: no state library in `package.json`; no separate ADR |

## Decomposition

The app is split into three layers:

1. **UI** in `src/components/` and the root `src/App.tsx`.
2. **Conversion** in `src/lib/`: the controller picks a converter, the converters call OCR and the structurer, and the result builder makes the JSON.
3. **Workspace and export** in `src/lib/treeBuilder.ts` and `src/lib/exporter.ts`.

See [05-building-block-view.md](05-building-block-view.md) for the modules.
