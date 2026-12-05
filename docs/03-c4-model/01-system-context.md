# C4 Level 1: System Context, JSON Converter

This diagram shows the app as one box, the person who uses it and the external systems it
touches. It is for everyone.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Drops PDF and image files and downloads JSON"])
    app["<b>JSON Converter</b><br/>[Software System]<br/>Converts PDFs and images to structured JSON in the browser"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the built static site"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the web fonts"]
    ocrdata["<b>OCR language data source</b><br/>[External System]<br/>Serves the English OCR language data (inferred default)"]

    pages -->|"Serves built static files using<br/>[HTTPS]"| app
    user -->|"Drops files and reads JSON using<br/>[Browser]"| app
    app -->|"Loads web fonts using<br/>[HTTPS]"| fonts
    app -->|"Loads OCR language data using<br/>[HTTPS] (inferred)"| ocrdata

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class app c4system
    class pages,fonts,ocrdata c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Browser | Converts files and downloads the JSON |
| JSON Converter | Software system | React, Vite, TypeScript | Converts PDFs and images to JSON without uploading them |
| GitHub Pages | External system | GitHub static hosting | Serves the built site over HTTPS |
| Google Fonts | External system | Web font service | Serves the Archivo and IBM Plex Mono fonts |
| OCR language data source | External system | Default tesseract.js data source (inferred) | Serves the English language data used by OCR |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| GitHub Pages | JSON Converter | Serves the built static files | HTTPS |
| End user | JSON Converter | Drops files, selects files or folders, reads and downloads JSON | Browser File API and downloads |
| JSON Converter | Google Fonts | Loads the font stylesheet and font files | HTTPS |
| JSON Converter | OCR language data source | Loads OCR language data at run time | HTTPS (inferred) |

User files are not sent to any external system. See [ADR-0003](../04-adr/0003-client-only-no-backend.md).

**Evidence:** `README.md`, `index.html`, `src/lib/ocr.ts`, `src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `.github/workflows/deploy.yml`
