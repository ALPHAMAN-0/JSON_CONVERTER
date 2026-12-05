# 6. Runtime view

This section shows four scenarios: the main flow, the two OCR paths, and the CLEAR edge case. The
participants use the names from [C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: visitor drops a folder

The visitor drops a folder on the Drop Zone. The app builds the tree and starts the conversions.

```mermaid
sequenceDiagram
    participant U as End user
    participant DZ as Drop Zone
    participant TB as Tree Builder
    participant AR as App Root
    participant CC as Conversion Controller
    U->>DZ: drops a folder
    DZ->>TB: collectEntries reads the entries synchronously
    DZ->>TB: filesFromEntries walks the folder
    TB-->>DZ: files with relative paths, and read errors
    DZ->>AR: onFiles with the files
    AR->>TB: buildTree and collectFileNodes
    AR->>AR: add to state, unsupported files marked skipped
    AR->>CC: runConversions for PDF and image nodes
    CC-->>AR: patch processing, then done or error
```

Notable points:

- Entries must be read before the drop handler yields (`src/components/DropZone.tsx` and the
  `collectEntries` comment in `src/lib/treeBuilder.ts`).
- Junk entries such as `.DS_Store`, `Thumbs.db`, `desktop.ini` and dot-files are skipped
  (`src/lib/treeBuilder.ts`).
- Folder entries that cannot be read are counted and shown as a notice (`src/lib/treeBuilder.ts`, `src/App.tsx`).
- The first convertible file is selected automatically (`src/App.tsx`).

## Scenario 2: PDF page falls back to OCR

The PDF Converter reads the text layer of each page. A page with fewer than 12 text characters is
rendered and sent to OCR.

```mermaid
sequenceDiagram
    participant CC as Conversion Controller
    participant PC as PDF Converter
    participant PW as PDF.js worker
    participant OS as OCR Service
    participant OW as OCR worker
    participant ST as Structurer
    participant RB as Result Builder
    CC->>PC: convertPdf with the file and a progress callback
    PC->>PW: open the document from the file bytes
    loop each page
        PC->>PW: read the text content of the page
        alt page has 12 or more text characters
            PC->>ST: structureLines on text-layer lines
        else page has fewer than 12 characters
            PC->>PW: render the page to a canvas, at most 3400 pixels and 2.5 times scale
            PC->>OS: ocrCanvas
            OS->>OW: recognise the canvas
            OW-->>OS: OCR lines in PDF units
            OS-->>PC: lines
            PC->>ST: structureLines on OCR lines
        end
    end
    PC->>RB: buildResult with pages and metadata
    RB-->>CC: ConversionResult
```

Notable points:

- A failed OCR on a scanned page makes the whole file fail, with a message that names the page
  (`src/lib/pdfConverter.ts`).
- Password-protected and invalid PDFs get readable messages (`src/lib/pdfConverter.ts`).
- The threshold of 12 characters is a fixed constant (`SCANNED_PAGE_CHAR_THRESHOLD`).

## Scenario 3: image is converted by OCR

The Image Converter decodes the image, scales it, and sends it to OCR on a white canvas.

```mermaid
sequenceDiagram
    participant CC as Conversion Controller
    participant IC as Image Converter
    participant OS as OCR Service
    participant OW as OCR worker
    participant ST as Structurer
    participant RB as Result Builder
    CC->>IC: convertImage with the file
    IC->>IC: createImageBitmap, scale down above 3800 pixels or up below 900 pixels
    IC->>IC: draw on a white canvas
    IC->>OS: ocrCanvas
    OS->>OW: recognise the canvas
    OW-->>OS: OCR lines
    OS-->>IC: lines
    IC->>IC: scale the lines back to the original size
    IC->>ST: structureLines
    IC->>RB: buildResult with one page
    RB-->>CC: ConversionResult
```

Notable points:

- An image that cannot be decoded fails with "Unsupported or corrupted image file."
  (`src/lib/imageConverter.ts`).
- Small images are upscaled to a 1600-pixel target, by at most 3 times (`src/lib/imageConverter.ts`).

## Scenario 4: visitor clicks CLEAR during conversion

CLEAR bumps a run counter, so the results of work started before the clear are ignored. An OCR job
that is already running is not stopped.

```mermaid
sequenceDiagram
    participant U as End user
    participant AR as App Root
    participant CC as Conversion Controller
    U->>AR: clicks CLEAR
    AR->>AR: increment runRef and reset state
    CC-->>AR: late patch from an in-flight conversion
    AR->>AR: patch ignored because runRef changed
    CC->>CC: next queued file is not started because isCancelled returns true
```

An OCR job that is already running is not stopped. Its result is dropped when it arrives. See
[§11 Risks and technical debt](11-risks-and-technical-debt.md), R-02.

**Evidence:** `src/App.tsx`, `src/components/DropZone.tsx`, `src/lib/convertController.ts`, `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `src/lib/ocr.ts`, `src/lib/treeBuilder.ts`
