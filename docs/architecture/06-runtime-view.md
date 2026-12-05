# 6. Runtime view

Four scenarios cover the main runtime paths. They are read from `src/App.tsx`, `src/components/DropZone.tsx`, `src/lib/convertController.ts`, `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts` and `src/lib/ocr.ts`.

## Scenario 1: user drops a folder

```mermaid
sequenceDiagram
  participant U as User
  participant D as DropZone
  participant T as treeBuilder
  participant A as App
  participant C as convertController
  U->>D: drops a folder
  D->>T: collectEntries reads entries synchronously
  D->>T: filesFromEntries walks the folder
  T-->>D: files with relative paths and read errors
  D->>A: onFiles with entries
  A->>T: buildTree and collectFileNodes
  A->>A: add to state, unsupported files marked skipped
  A->>C: runConversions for PDF and image nodes
  C-->>A: patch processing, then done or error
```

Notes:

- Entries must be read before the drop handler yields (`src/components/DropZone.tsx` and `src/lib/treeBuilder.ts` comments).
- Junk entries such as .DS_Store files, Thumbs.db, desktop.ini and dot-files are skipped (`src/lib/treeBuilder.ts`).
- The first convertible file is selected automatically (`src/App.tsx`).

## Scenario 2: PDF page falls back to OCR

```mermaid
sequenceDiagram
  participant C as convertController
  participant P as pdfConverter
  participant J as pdfjs-dist
  participant O as ocr
  participant S as structurer
  participant R as resultBuilder
  C->>P: convertPdf with file and progress callback
  P->>J: getDocument from file bytes
  loop each page
    P->>J: getPage and getTextContent
    alt page has 12 or more text characters
      P->>S: structureLines on text-layer lines
    else page has fewer than 12 characters
      P->>J: render page to canvas at up to 3400 pixels
      P->>O: ocrCanvas
      O-->>P: OCR lines in PDF units
      P->>S: structureLines on OCR lines
    end
  end
  P->>R: buildResult with pages and metadata
  R-->>C: ConversionResult
```

A failed OCR on a scanned page makes the whole file fail with a message that names the page (`src/lib/pdfConverter.ts`).

## Scenario 3: image is converted by OCR

```mermaid
sequenceDiagram
  participant C as convertController
  participant I as imageConverter
  participant O as ocr
  participant S as structurer
  participant R as resultBuilder
  C->>I: convertImage with file
  I->>I: createImageBitmap, scale to fit 3800 pixels or upscale small images
  I->>I: draw on white canvas
  I->>O: ocrCanvas
  O-->>I: OCR lines
  I->>I: scale lines back to original size
  I->>S: structureLines
  I->>R: buildResult with one page
  R-->>C: ConversionResult
```

## Scenario 4: user clicks CLEAR during conversion

```mermaid
sequenceDiagram
  participant U as User
  participant A as App
  participant C as convertController
  U->>A: clicks CLEAR
  A->>A: increment runRef and reset state
  C-->>A: late patch from an in-flight conversion
  A->>A: patch ignored because runRef changed
  C->>C: next queued file is not started (isCancelled returns true)
```

An OCR job that is already running is not stopped. Its result is dropped when it arrives. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).
