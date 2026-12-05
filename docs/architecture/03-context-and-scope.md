# 3. Context and scope

## Business context

A person has PDF files or images, often scans, and wants the content as structured JSON for other tools. The app does the conversion in the user's browser. Nothing is stored on a server. (Source: `README.md`)

## Technical context

```mermaid
flowchart LR
  User["Person using a browser"] -->|"drops or selects files"| App["JSON Converter web app"]
  Host["GitHub Pages static host"] -->|"serves the built site"| App
  App -->|"downloads JSON files"| User
  App -->|"loads stylesheet"| Fonts["Google Fonts"]
  App -->|"loads OCR language data by default (inferred)"| OcrData["tesseract.js language data source"]
```

## External interfaces

| Partner | Channel | What is exchanged | Source |
|---------|---------|-------------------|--------|
| User | Drag and drop, file picker, folder picker | Local PDF and image files | `src/components/DropZone.tsx` |
| User | Blob download and clipboard copy | JSON text | `src/lib/exporter.ts`, `src/components/Inspector.tsx` |
| Google Fonts | HTTPS stylesheet and font requests | Font files only | `index.html` |
| tesseract.js data source | HTTPS fetch by the OCR library (default, inferred) | OCR language data, not user files | `src/lib/ocr.ts` (no `langPath` set) |
| GitHub Pages | HTTPS static files | Built app files | `.github/workflows/deploy.yml` |

User files are read with the browser File API. They are not sent to any of the partners above. (Source: `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `README.md`)

## Scope

In scope:

- PDF files (.pdf extension).
- Image files with the extensions png, jpg, jpeg, webp, bmp, gif and avif (`src/lib/treeBuilder.ts`).
- Folder trees of such files.
- A JSON download for each file and one combined workspace file.

Out of scope (not handled by the code):

- Other document types such as Word or Excel files. They are shown as skipped.
- Saving, accounts, sharing or any server-side processing.
- PDFs with passwords. They show an error.
