# 3. Context and scope

This section says who uses the app, which systems it talks to, and where its scope stops.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| End user | PDF files, images or folders, picked or dropped in the browser | A JSON document per file, a tree view, and an optional `workspace.json` download |
| Google Fonts | A font request from the page | Font files only |
| OCR language data source | A request for the `eng` language data (inferred default) | OCR language data, not user files |
| GitHub Pages | A browser request for the site | The built static files |

A person has PDFs or images, often scans, and wants the content as structured JSON for other
tools. The app does the conversion in the browser. Nothing is stored on a server
([README.md](../../README.md)).

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| File picker, drop area, folder picker | Browser File API and File System Entry API | `src/components/DropZone.tsx`, `src/lib/treeBuilder.ts` |
| JSON download and workspace download | Blob download of JSON text | `src/lib/exporter.ts` |
| Copy JSON | Clipboard API | `src/components/Inspector.tsx` |
| Google Fonts | HTTPS stylesheet and font requests | `index.html` |
| OCR language data | HTTPS fetch by the OCR library (default, inferred) | `src/lib/ocr.ts`, which sets no `langPath` |
| GitHub Pages | HTTPS static files | `.github/workflows/deploy.yml` |

The app reads no environment variables, so no endpoint is configured through them.

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

In scope:

- PDF files (`.pdf` extension).
- Image files with the extensions `png`, `jpg`, `jpeg`, `webp`, `bmp`, `gif` and `avif` (`src/lib/treeBuilder.ts`).
- Folder trees of such files, and the JSON output for each file and for the whole workspace.

Out of scope (not handled by the code):

- Other document types such as Word or Excel files. They are shown as skipped.
- Saving, accounts, sharing or any server-side processing.
- Password-protected PDFs. They show an error ([FR-16](../05-rtm/README.md#functional-requirements)).

**Evidence:** `README.md`, `src/components/DropZone.tsx`, `src/lib/treeBuilder.ts`, `src/lib/exporter.ts`, `src/components/Inspector.tsx`, `src/lib/ocr.ts`, `index.html`
