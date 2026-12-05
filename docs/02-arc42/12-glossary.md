# 12. Glossary

Terms sorted alphabetically. Each one is used in the code or in these docs.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. Here, a MADR 4.0 file in [../04-adr/](../04-adr/README.md). |
| arc42 | The 12-section template for architecture documentation used in this folder. |
| bbox | A box with `x`, `y`, `width` and `height` in the page's coordinate space (`src/types.ts`). |
| Block | One structured piece of output: heading, paragraph, list item, key-value or table (`src/types.ts`). |
| Block id | An id such as `b1`, `b2`, unique within a page (`src/lib/structurer.ts`). |
| Body size | The most common font size, weighted by text length (`src/lib/structurer.ts`). |
| C4 model | The four-level (plus deployment) diagram set in [../03-c4-model/](../03-c4-model/README.md). |
| Confidence | An OCR score from 0 to 100. Present only on OCR output (`src/types.ts`). |
| Conversion result | The JSON document for one file (`src/types.ts`, `src/lib/resultBuilder.ts`). |
| Extraction method | `text-layer` or `ocr`. Says how a page's text was read (`src/types.ts`). |
| File state | The status, progress, error and result for one file (`src/types.ts`). |
| Heading level | The rank of a heading size, from 1 (largest) to 6 (`src/lib/structurer.ts`). |
| Key-value | A line of the form `Key: value` (`src/lib/structurer.ts`). |
| Line | A row of text with position, font size, bold flag and segments (`src/types.ts`). |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4.0). |
| OCR | Optical character recognition. Text is read from a picture of a page. |
| pdf.js | The PDF rendering and text library (`pdfjs-dist`) used by `src/lib/pdfConverter.ts`. |
| Run counter | `runRef` in `src/App.tsx`. CLEAR bumps it, so late results are ignored. |
| Segment | A run of text in a line, split on wide horizontal gaps. A possible table column (`src/types.ts`). |
| Tesseract.js | The browser OCR library used by `src/lib/ocr.ts`. |
| Text layer | Text stored in a PDF page with positions. pdf.js reads it. |
| Tree node | A folder or file in the workspace tree, with an id and a path (`src/types.ts`). |
| Workspace | The set of files and folders in the current session (`src/App.tsx`). |
| Workspace export | The combined JSON file that mirrors the tree (`src/lib/exporter.ts`). |

**Evidence:** `src/types.ts`, `src/lib/`, `src/App.tsx`, `README.md`
