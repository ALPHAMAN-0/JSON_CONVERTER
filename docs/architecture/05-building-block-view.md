# 5. Building block view

## Level 1: white-box overview

```mermaid
flowchart TD
  Main["main.tsx bootstrap"] --> App["App.tsx root state"]
  App --> DropZone["DropZone.tsx"]
  App --> FileTree["FileTree.tsx"]
  App --> Inspector["Inspector.tsx"]
  App --> TreeBuilder["treeBuilder.ts"]
  App --> ConvertController["convertController.ts"]
  App --> Exporter["exporter.ts"]
  DropZone --> TreeBuilder
  Inspector --> Exporter
  Inspector --> Highlight["highlight.ts"]
  ConvertController --> PdfConverter["pdfConverter.ts"]
  ConvertController --> ImageConverter["imageConverter.ts"]
  PdfConverter --> Ocr["ocr.ts"]
  ImageConverter --> Ocr
  PdfConverter --> Structurer["structurer.ts"]
  ImageConverter --> Structurer
  PdfConverter --> ResultBuilder["resultBuilder.ts"]
  ImageConverter --> ResultBuilder
  Exporter --> ResultBuilder
```

Edges come from the import statements in each file. `src/types.ts` is imported by most modules and is left out of the diagram.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Bootstrap | Mounts the React app in strict mode and loads styles | `src/main.tsx` |
| Root component | Reducer state for roots, file states and selection. Starts conversions, shows counters, handles CLEAR and workspace download. | `src/App.tsx` |
| DropZone | Drop area and file and folder pickers. Reads dropped entries synchronously, then asynchronously. | `src/components/DropZone.tsx` |
| FileTree | Collapsible folder tree with a status for each file | `src/components/FileTree.tsx` |
| Inspector | Output panel: progress, error, JSON preview, copy and download | `src/components/Inspector.tsx` |
| Tree builder | Walks dropped folders, ignores junk files, classifies file kinds, builds tree nodes | `src/lib/treeBuilder.ts` |
| Conversion controller | Queue of convertible files, two at a time, reports patches to state | `src/lib/convertController.ts` |
| PDF converter | Reads PDF text lines per page, falls back to OCR for near-empty pages | `src/lib/pdfConverter.ts` |
| Image converter | Decodes an image, scales it, runs OCR on the whole image | `src/lib/imageConverter.ts` |
| OCR | One shared Tesseract worker, jobs queued one at a time, maps OCR lines | `src/lib/ocr.ts` |
| Structurer | Turns positioned lines into typed blocks | `src/lib/structurer.ts` |
| Result builder | Builds the JSON result and its stats | `src/lib/resultBuilder.ts` |
| Exporter | Builds the combined workspace JSON and triggers downloads | `src/lib/exporter.ts` |
| Highlighter | Escapes and colours JSON text for the preview | `src/lib/highlight.ts` |
| Types | Shared types for blocks, results, lines and tree nodes | `src/types.ts` |
| Styles | Global CSS | `src/styles.css` |

## Level 2: structurer

Level 2 is given only for `src/lib/structurer.ts`, the largest rule-based module. The other modules are small enough for the level 1 table.

```mermaid
flowchart TD
  Input["Positioned lines"] --> Normalise["Normalise text and sort by position"]
  Normalise --> BodySize["Find body font size by weighted length"]
  BodySize --> Levels["Rank heading sizes to levels 1 to 6"]
  Levels --> Group["Group lines by gaps, style change and list markers"]
  Group --> Emit["Emit blocks for each group"]
  Emit --> Table["Table if columns align"]
  Emit --> KV["Key-value if every line has a colon pair"]
  Emit --> Head["Heading if size or bold rule matches"]
  Emit --> List["List item if a marker matches"]
  Emit --> Para["Paragraph otherwise"]
```

| Function | Role | Source path |
|----------|------|-------------|
| `structureLines` | Entry point. Returns blocks with ids `b1`, `b2` and so on. | `src/lib/structurer.ts` |
| `dominantFontSize` | Most common font size, weighted by text length | `src/lib/structurer.ts` |
| `rankHeadingSizes` | Largest heading size is level 1, up to level 6 | `src/lib/structurer.ts` |
| `groupIntoBlocks` | Splits on large vertical gaps, column jumps, style change and list starts | `src/lib/structurer.ts` |
| `emitBlocks` | Picks the block type for a group | `src/lib/structurer.ts` |
| `detectTable` | Clusters segment start positions into columns (2 to 12) | `src/lib/structurer.ts` |
