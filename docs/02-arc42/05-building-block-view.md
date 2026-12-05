# 5. Building block view

This section describes the modules that make up the app and the job each one does.

## Level 1: white-box overview of the whole system

The system is one browser app. Its containers are the Web App and two Web Workers. See
[C4 Level 2: Container](../03-c4-model/02-container.md). The table below lists the modules of the
Web App. Edges come from the import statements, and `src/types.ts` is left out.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Bootstrap | Mounts the React app in strict mode and loads styles | `src/main.tsx` |
| App Root | Reducer state for roots, file states and selection. Starts conversions, shows counters, handles CLEAR and the workspace download. | `src/App.tsx` |
| Drop Zone | Drop area and file and folder pickers. Reads dropped entries synchronously, then asynchronously. | `src/components/DropZone.tsx` |
| File Tree | Collapsible folder tree with a status for each file | `src/components/FileTree.tsx` |
| Output Inspector | Output panel: progress, error, JSON preview, copy and download | `src/components/Inspector.tsx` |
| Tree Builder | Walks dropped folders, ignores junk files, classifies file kinds, builds tree nodes | `src/lib/treeBuilder.ts` |
| Conversion Controller | Queue of convertible files, two at a time, reports patches to state | `src/lib/convertController.ts` |
| PDF Converter | Reads PDF text lines per page, falls back to OCR for near-empty pages | `src/lib/pdfConverter.ts` |
| Image Converter | Decodes an image, scales it, runs OCR on the whole image | `src/lib/imageConverter.ts` |
| OCR Service | One shared Tesseract worker, jobs run one at a time, maps OCR lines | `src/lib/ocr.ts` |
| Structurer | Turns positioned lines into typed blocks | `src/lib/structurer.ts` |
| Result Builder | Builds the JSON result and its stats | `src/lib/resultBuilder.ts` |
| Exporter | Builds the combined workspace JSON and triggers downloads | `src/lib/exporter.ts` |
| JSON Highlighter | Escapes and colours JSON text for the preview | `src/lib/highlight.ts` |
| Types | Shared types for blocks, results, lines and tree nodes | `src/types.ts` |
| Styles | Global CSS | `src/styles.css` |

## Level 2: inside the Web App

The Web App is the container that [C4 Level 3](../03-c4-model/03-component.md) details. The
modules below are the ones that matter most.

### Structurer

The structurer is the largest rule-based module. Its main steps:

1. Normalise text and sort lines by position.
2. Find the body font size, weighted by text length (`dominantFontSize`).
3. Rank heading sizes to levels 1 to 6 (`rankHeadingSizes`).
4. Group lines by gaps, column jumps, style change and list markers (`groupIntoBlocks`).
5. Emit a block per group: table, key-value, heading, list item or paragraph (`emitBlocks`).

| Function | Role | Source path |
|----------|------|-------------|
| `structureLines` | Entry point. Returns blocks with ids `b1`, `b2` and so on. | `src/lib/structurer.ts` |
| `dominantFontSize` | Most common font size, weighted by text length | `src/lib/structurer.ts` |
| `rankHeadingSizes` | Largest heading size is level 1, up to level 6 | `src/lib/structurer.ts` |
| `groupIntoBlocks` | Splits on large vertical gaps, column jumps, style change and list starts | `src/lib/structurer.ts` |
| `emitBlocks` | Picks the block type for a group | `src/lib/structurer.ts` |
| `detectTable` | Clusters segment start positions into 2 to 12 columns | `src/lib/structurer.ts` |

**Evidence:** `src/main.tsx`, `src/App.tsx`, `src/components/*.tsx`, `src/lib/*.ts`, `src/types.ts`, `src/styles.css`
