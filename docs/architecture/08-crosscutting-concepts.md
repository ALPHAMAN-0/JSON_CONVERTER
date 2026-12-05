# 8. Crosscutting concepts

## Authentication and authorisation

Not applicable: there are no users, accounts or server APIs. All processing happens in the visitor's browser.

## Input validation

- File kind is decided by extension only: `pdf`, or one of `png`, `jpg`, `jpeg`, `webp`, `bmp`, `gif`, `avif`. Names with no extension are unsupported (`src/lib/treeBuilder.ts`).
- Junk files and dot-files are dropped before conversion (`src/lib/treeBuilder.ts`).
- The file picker sets `accept=".pdf,image/*"` (`src/components/DropZone.tsx`). The classifier does not use this MIME filter, so the two lists differ (see [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md)).
- Drag and drop outside the drop area is cancelled so the browser does not open the file (`src/App.tsx`).

## Error handling

- Each file has a status `queued`, `processing`, `done`, `error` or `skipped` (`src/types.ts`).
- A conversion error sets the status to `error` and stores the message. The Inspector shows the message, and the tree shows `ERR` (`src/lib/convertController.ts`, `src/components/Inspector.tsx`, `src/components/FileTree.tsx`).
- PDF errors are mapped to readable messages for password-protected and invalid files (`src/lib/pdfConverter.ts`).
- Unreadable images give the message "Unsupported or corrupted image file." (`src/lib/imageConverter.ts`).
- Folder entries that cannot be read are counted and shown as a notice, not hidden (`src/lib/treeBuilder.ts`, `src/App.tsx`).
- The OCR worker is not cached if it fails to start, so the next call retries (`src/lib/ocr.ts`).
- No global error boundary is set up in the files read.

## Logging and monitoring

Not applicable: no logging library, analytics or error reporting appears in the source files read.

## Persistence

Not applicable: state lives in memory for the current page session. Results are lost on reload. The only output is a file download (`src/lib/exporter.ts`).

## Concurrency

- At most two conversions run at once (`src/lib/convertController.ts`).
- OCR jobs run one at a time through a shared promise chain, so the language data loads once (`src/lib/ocr.ts`).
- Stale async results are dropped using `runRef` and a live state mirror `liveRef` (`src/App.tsx`).

## Security

- The JSON preview escapes `&`, `<` and `>` before adding colour spans (`src/lib/highlight.ts`). The Inspector injects this HTML with `dangerouslySetInnerHTML` (`src/components/Inspector.tsx`). The escape step is what keeps this safe.
- No HTML from the uploaded file is rendered. Converted text is shown as text or as escaped JSON.

## Internationalisation

Not applicable: UI strings are written in English in the components. No translation files or locale logic exist.

## Styling

Global CSS in `src/styles.css`, imported from `src/main.tsx`. Components use class names from that file. No CSS framework is listed in `package.json`.

## Accessibility

Partial. The tree uses `role="tree"` and `role="treeitem"`. Panels and the counters have `aria-label` or `role="status"` (`src/components/FileTree.tsx`, `src/App.tsx`). No accessibility audit is recorded.

## Output format

The JSON shape is defined in `src/types.ts` and built in `src/lib/resultBuilder.ts`. `README.md` shows an example. Blocks carry `id`, `type`, `text` and `bbox`, plus type-specific fields.
