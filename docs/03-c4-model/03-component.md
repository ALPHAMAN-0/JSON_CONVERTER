# C4 Level 3: Component, Web App

This diagram zooms into the Web App container. It shows the React components and the TypeScript
modules inside it. It is for developers. The two worker containers are shown at the edge because
their code is third-party library code. No separate component diagram is drawn for them.

## Web App

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    pdfw["<b>PDF.js worker</b><br/>[Container: Web Worker]"]
    ocrw["<b>OCR worker</b><br/>[Container: Web Worker]"]
    subgraph webApp ["Web App [Container: React 19, TypeScript]"]
        appRoot["<b>App Root</b><br/>[Component: React reducer]<br/>Holds the tree, file states and selection"]
        dropzone["<b>Drop Zone</b><br/>[Component: React]<br/>Accepts drops and file or folder picks"]
        tree["<b>File Tree</b><br/>[Component: React]<br/>Shows folders and per-file status"]
        inspector["<b>Output Inspector</b><br/>[Component: React]<br/>Shows progress, errors and highlighted JSON"]
        treeBuilder["<b>Tree Builder</b><br/>[Component: TypeScript]<br/>Walks folders, drops junk files, classifies files"]
        controller["<b>Conversion Controller</b><br/>[Component: TypeScript]<br/>Runs at most two conversions at a time"]
        pdfConv["<b>PDF Converter</b><br/>[Component: TypeScript]<br/>Reads the text layer and falls back to OCR"]
        imgConv["<b>Image Converter</b><br/>[Component: TypeScript]<br/>Decodes and scales images for OCR"]
        ocrSvc["<b>OCR Service</b><br/>[Component: TypeScript]<br/>Queues OCR jobs on one worker"]
        structurer["<b>Structurer</b><br/>[Component: TypeScript]<br/>Turns positioned lines into typed blocks"]
        resultBuilder["<b>Result Builder</b><br/>[Component: TypeScript]<br/>Builds the JSON result and its stats"]
        exporter["<b>Exporter</b><br/>[Component: TypeScript]<br/>Builds the workspace JSON and triggers downloads"]
        highlighter["<b>JSON Highlighter</b><br/>[Component: TypeScript]<br/>Escapes and colours JSON for the preview"]
    end

    user -->|"Drops or picks files using<br/>[DOM events]"| dropzone
    dropzone -->|"Reads dropped entries using<br/>[File System Entry API]"| treeBuilder
    dropzone -->|"Passes files and read errors to"| appRoot
    appRoot -->|"Builds tree nodes with"| treeBuilder
    appRoot -->|"Starts conversions with"| controller
    appRoot -->|"Renders the tree with"| tree
    appRoot -->|"Renders the output with"| inspector
    appRoot -->|"Downloads the workspace with"| exporter
    controller -->|"Converts PDF files with"| pdfConv
    controller -->|"Converts image files with"| imgConv
    pdfConv -->|"Parses PDF pages using<br/>[Web Worker messages]"| pdfw
    pdfConv -->|"Sends scanned pages to"| ocrSvc
    imgConv -->|"Sends the image to"| ocrSvc
    ocrSvc -->|"Recognises text using<br/>[Web Worker messages]"| ocrw
    pdfConv -->|"Structures lines with"| structurer
    imgConv -->|"Structures lines with"| structurer
    pdfConv -->|"Builds the result with"| resultBuilder
    imgConv -->|"Builds the result with"| resultBuilder
    inspector -->|"Highlights JSON with"| highlighter
    inspector -->|"Downloads the file JSON with"| exporter

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class user c4person
    class pdfw,ocrw c4container
    class appRoot,dropzone,tree,inspector,treeBuilder,controller,pdfConv,imgConv,ocrSvc,structurer,resultBuilder,exporter,highlighter c4component
    style webApp fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| App Root | Component | React reducer | Owns roots, file states and selection; starts conversions; handles CLEAR and the workspace download | `src/App.tsx` |
| Drop Zone | Component | React | Drop area and file and folder pickers | `src/components/DropZone.tsx` |
| File Tree | Component | React | Collapsible folder tree with a status for each file | `src/components/FileTree.tsx` |
| Output Inspector | Component | React | Progress, error, JSON preview, copy and download | `src/components/Inspector.tsx` |
| Tree Builder | Component | TypeScript | Walks folders, skips junk, classifies files, builds tree nodes | `src/lib/treeBuilder.ts` |
| Conversion Controller | Component | TypeScript | Queue of PDF and image files, two at a time | `src/lib/convertController.ts` |
| PDF Converter | Component | TypeScript | Reads text lines per page, falls back to OCR for near-empty pages | `src/lib/pdfConverter.ts` |
| Image Converter | Component | TypeScript | Decodes an image, scales it, runs OCR on the whole image | `src/lib/imageConverter.ts` |
| OCR Service | Component | TypeScript | One shared OCR worker, jobs run one at a time | `src/lib/ocr.ts` |
| Structurer | Component | TypeScript | Turns positioned lines into headings, paragraphs, lists, key-value pairs and tables | `src/lib/structurer.ts` |
| Result Builder | Component | TypeScript | Builds the per-file JSON result and its stats | `src/lib/resultBuilder.ts` |
| Exporter | Component | TypeScript | Builds the workspace JSON and triggers downloads | `src/lib/exporter.ts` |
| JSON Highlighter | Component | TypeScript | Escapes and colours JSON text for the preview | `src/lib/highlight.ts` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Drop Zone | Drops or picks files and folders | DOM events |
| Drop Zone | Tree Builder | Reads dropped entries before the drop handler yields | File System Entry API |
| App Root | Conversion Controller | Starts conversions for the PDF and image nodes | Function call |
| Conversion Controller | PDF Converter, Image Converter | Converts one file | Function call |
| PDF Converter | PDF.js worker | Parses PDF pages | Web Worker messages |
| PDF Converter, Image Converter | OCR Service | Sends canvases for OCR | Function call |
| OCR Service | OCR worker | Recognises text | Web Worker messages |
| PDF Converter, Image Converter | Structurer, Result Builder | Structures lines and builds the result | Function call |
| Output Inspector | JSON Highlighter, Exporter | Colours the preview and downloads the file JSON | Function call |

## Notes

* The Web App has no store library. The App Root reducer is the only shared state
  ([arc42 §4](../02-arc42/04-solution-strategy.md)).
* `src/types.ts` is shared by most modules and is left out of the diagram.

**Evidence:** `src/App.tsx`, `src/components/*.tsx`, `src/lib/*.ts`, `src/types.ts`
