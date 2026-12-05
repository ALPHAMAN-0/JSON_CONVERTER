# C4 Level 2: Container, JSON Converter

This diagram zooms into the system box. It shows the browser app and the two worker
containers that do the heavy work, with the external systems around them. It is for technical
readers.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    subgraph boundary ["JSON Converter [Software System]"]
        web["<b>Web App</b><br/>[Container: React 19, TypeScript, Vite]<br/>Single-page UI and conversion logic, runs in the browser"]
        pdfw["<b>PDF.js worker</b><br/>[Container: Web Worker, pdfjs-dist]<br/>Parses PDF documents off the main thread"]
        ocrw["<b>OCR worker</b><br/>[Container: Web Worker, tesseract.js]<br/>Recognises text in page and image bitmaps"]
    end
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the web fonts"]
    ocrdata["<b>OCR language data source</b><br/>[External System]<br/>Serves the English OCR language data (inferred default)"]

    user -->|"Drops files and reads JSON using<br/>[HTTPS, browser]"| web
    web -->|"Sends PDF bytes and reads page text using<br/>[Web Worker messages]"| pdfw
    web -->|"Sends page and image canvases for OCR using<br/>[Web Worker messages]"| ocrw
    ocrw -->|"Loads eng language data using<br/>[HTTPS] (inferred)"| ocrdata
    web -->|"Loads stylesheet and fonts using<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class web,pdfw,ocrw c4container
    class fonts,ocrdata c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Browser | Uses the app |
| Web App | Container | React 19, TypeScript, Vite 6 | Shows the UI, runs the conversion pipeline and builds downloads |
| PDF.js worker | Container | `pdfjs-dist` 5.x, Web Worker | Parses PDF documents; the app sets its source in `src/lib/pdfConverter.ts` |
| OCR worker | Container | `tesseract.js` 6.x, Web Worker (inferred from the library) | Runs OCR with the `eng` language |
| Google Fonts | External system | Web font service | Serves fonts |
| OCR language data source | External system | Default tesseract.js source (inferred) | Serves OCR language data |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Web App | Drops files and reads JSON | HTTPS, browser |
| Web App | PDF.js worker | Sends PDF bytes and reads text lines and page renders | Web Worker messages |
| Web App | OCR worker | Sends page and image canvases for text recognition | Web Worker messages |
| OCR worker | OCR language data source | Loads the `eng` language data once | HTTPS (inferred) |
| Web App | Google Fonts | Loads the font stylesheet | HTTPS |

Jobs on the OCR worker run one at a time, and at most two file conversions run at once in the
Web App ([C4 Level 3](03-component.md)).

**Evidence:** `src/lib/pdfConverter.ts`, `src/lib/ocr.ts`, `src/lib/convertController.ts`, `index.html`, `package.json`
