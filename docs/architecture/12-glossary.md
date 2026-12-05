# 12. Glossary

| Term | Meaning in this repo | Where |
|------|----------------------|-------|
| Text layer | Text stored in a PDF page with positions. pdf.js reads it. | `src/lib/pdfConverter.ts` |
| OCR | Optical character recognition. Text is read from a picture of a page. | `src/lib/ocr.ts` |
| Tesseract.js | Browser OCR library used for OCR. | `src/lib/ocr.ts` |
| pdf.js | PDF rendering and text extraction library (`pdfjs-dist`). | `src/lib/pdfConverter.ts` |
| Line | A row of text with position, font size, bold flag and segments | `src/types.ts` |
| Segment | A run of text in a line, split on wide horizontal gaps. Used as a possible table column. | `src/types.ts` |
| Block | One structured piece of output: heading, paragraph, list-item, key-value or table | `src/types.ts` |
| Block id | Id `b1`, `b2` and so on, unique within a page | `src/lib/structurer.ts` |
| bbox | Box with `x`, `y`, `width` and `height` in the page's coordinate space | `src/types.ts` |
| Body size | The most common font size, weighted by text length | `src/lib/structurer.ts` |
| Heading level | Rank of a heading size, from 1 (largest) to 6 | `src/lib/structurer.ts` |
| Key-value | A line of the form `Key: value` | `src/lib/structurer.ts` |
| Extraction method | `text-layer` or `ocr`. Says how a page's text was read. | `src/types.ts` |
| Confidence | OCR score from 0 to 100. Present only on OCR output. | `src/types.ts` |
| Workspace | The set of files and folders in the current session | `src/App.tsx` |
| Tree node | A folder or file in the workspace tree, with an id and path | `src/types.ts` |
| Batch | One drop or selection. Used in node ids. | `src/lib/treeBuilder.ts` |
| File state | Status, progress, error and result for one file | `src/types.ts` |
| Conversion result | The JSON document for one file | `src/types.ts`, `src/lib/resultBuilder.ts` |
| Workspace export | The combined JSON file that mirrors the tree | `src/lib/exporter.ts` |
| ADR | Architecture Decision Record | [../adr/README.md](../adr/README.md) |
| arc42 | Template for architecture documentation used in this folder | [README.md](README.md) |
