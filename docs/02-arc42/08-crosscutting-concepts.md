# 8. Crosscutting concepts

This section covers the concepts that run through several modules. Concepts the app does not have
are marked as not applicable.

## Authentication and authorisation

Not applicable: there are no users, accounts or server APIs. All processing happens in the
visitor's browser.

## Input validation

- File kind is decided by extension only: `pdf`, or one of `png`, `jpg`, `jpeg`, `webp`, `bmp`,
  `gif` or `avif`. Names with no extension are unsupported (`src/lib/treeBuilder.ts`).
- Junk files and dot-files are dropped before conversion (`src/lib/treeBuilder.ts`).
- The file picker sets `accept=".pdf,image/*"` (`src/components/DropZone.tsx`). The classifier
  does not use this MIME filter, so the two lists differ ([R-07](11-risks-and-technical-debt.md)).
- A drag outside the drop area is cancelled, so the browser does not open the file (`src/App.tsx`).

## Error handling

- Each file has a status: `queued`, `processing`, `done`, `error` or `skipped` (`src/types.ts`).
- A conversion error sets the status to `error` and stores the message. The output panel shows the
  message, and the tree shows `ERR` (`src/lib/convertController.ts`, `src/components/Inspector.tsx`,
  `src/components/FileTree.tsx`).
- PDF errors are mapped to readable messages for password-protected and invalid files
  (`src/lib/pdfConverter.ts`).
- Unreadable images get the message "Unsupported or corrupted image file." (`src/lib/imageConverter.ts`).
- Folder entries that cannot be read are counted and shown as a notice, not hidden
  (`src/lib/treeBuilder.ts`, `src/App.tsx`).
- The OCR worker is not cached if it fails to start, so the next call retries (`src/lib/ocr.ts`).
- No global error boundary is set up in the source.

## Logging and monitoring

Not applicable: no logging library, analytics or error reporting appears in `src/`.

## Persistence

Not applicable: state lives in memory for the current page session. Results are lost on reload.
The only output is a file download (`src/lib/exporter.ts`).

## Concurrency

- At most two conversions run at once (`CONCURRENCY` in `src/lib/convertController.ts`).
- OCR jobs run one at a time through a shared promise chain, so the language data loads once
  (`src/lib/ocr.ts`).
- Async results from an earlier run are dropped using the run counter `runRef`. The live state
  mirror `liveRef` gives the workspace download the latest state (`src/App.tsx`).

## Security

- The JSON preview escapes `&`, `<` and `>` before it adds colour spans (`src/lib/highlight.ts`).
  The Inspector injects this HTML with `dangerouslySetInnerHTML` (`src/components/Inspector.tsx`).
  The escape step keeps this safe ([R-10](11-risks-and-technical-debt.md)).
- No HTML from an uploaded file is rendered. Converted text is shown as text or as escaped JSON.

## Testing approach

Vitest runs 15 unit tests: 10 in `src/lib/structurer.test.ts` and 5 in `src/lib/treeBuilder.test.ts`.
The tests cover the structure rules and the tree builder only. The converters, the OCR service
and the UI have no tests ([R-01](11-risks-and-technical-debt.md)). The deploy workflow runs
`npm test` before the build.

## Internationalisation

Not applicable: UI strings are written in English in the components. No translation files or locale
logic exist.

## Styling

Global CSS in `src/styles.css`, imported from `src/main.tsx`. Components use class names from that
file. No CSS framework is listed in `package.json`.

## Accessibility

Partial. The tree uses `role="tree"` and `role="treeitem"`. Panels and counters have `aria-label` or
`role="status"` (`src/components/FileTree.tsx`, `src/App.tsx`). No accessibility audit is recorded
([R-11](11-risks-and-technical-debt.md)).

## Output format

The JSON shape is defined in `src/types.ts` and built in `src/lib/resultBuilder.ts`. The
[C4 Level 4 page](../03-c4-model/04-code.md) shows the data model. `README.md` shows an example.
Blocks carry `id`, `type`, `text` and `bbox`, plus type-specific fields. OCR blocks also carry a
`confidence` score from 0 to 100.

**Evidence:** `src/types.ts`, `src/lib/*.ts`, `src/components/*.tsx`, `src/App.tsx`, `src/styles.css`, `README.md`
