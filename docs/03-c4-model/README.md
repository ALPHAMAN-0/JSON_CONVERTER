# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels, from the whole
system down to its code. These pages hold the diagrams. The [arc42 pages](../02-arc42/README.md)
link here instead of copying them.

| Level | Diagram | Page | Audience |
|-------|---------|------|----------|
| 1 | System Context: the app, its users and the external systems | [01-system-context.md](01-system-context.md) | Everyone |
| 2 | Container: the browser app and its two workers | [02-container.md](02-container.md) | Technical people |
| 3 | Component: the parts inside the Web App | [03-component.md](03-component.md) | Developers |
| 4 | Code: the output data model | [04-code.md](04-code.md) | Developers |
| + | Deployment: how the site is built and published | [05-deployment.md](05-deployment.md) | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase plus the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. The same names are used on every level, in arc42 and in the RTM. The list below is the
   source for those names.
6. Only what exists in the code or its configuration is drawn. Platform behaviour that the code
   relies on (the browser runs the bundle, the browser runs Web Workers) is labelled `(inferred)`
   where the code does not show it directly.

## Names used in these docs

| Name | Type | Level | Where it is in the code |
|------|------|-------|-------------------------|
| End user | Person | 1 | Anyone with a browser |
| Site owner | Person | 5 | The owner who pushes to `main` |
| JSON Converter | Software system | 1 | The whole repository |
| GitHub Pages | External system | 1, 5 | Static hosting from `.github/workflows/deploy.yml` |
| Google Fonts | External system | 1, 2 | `index.html` |
| OCR language data source | External system | 1, 2 | Default source of tesseract.js (inferred) |
| GitHub Actions | External system | 5 | `.github/workflows/deploy.yml` |
| Web App | Container | 2, 3, 5 | React app built by Vite, `src/` |
| PDF.js worker | Container | 2, 3 | `pdfjs-dist` worker set in `src/lib/pdfConverter.ts` |
| OCR worker | Container | 2, 3 | Tesseract.js worker created in `src/lib/ocr.ts` |
| App Root | Component | 3 | `src/App.tsx` |
| Drop Zone | Component | 3 | `src/components/DropZone.tsx` |
| File Tree | Component | 3 | `src/components/FileTree.tsx` |
| Output Inspector | Component | 3 | `src/components/Inspector.tsx` |
| Tree Builder | Component | 3 | `src/lib/treeBuilder.ts` |
| Conversion Controller | Component | 3 | `src/lib/convertController.ts` |
| PDF Converter | Component | 3 | `src/lib/pdfConverter.ts` |
| Image Converter | Component | 3 | `src/lib/imageConverter.ts` |
| OCR Service | Component | 3 | `src/lib/ocr.ts` |
| Structurer | Component | 3 | `src/lib/structurer.ts` |
| Result Builder | Component | 3 | `src/lib/resultBuilder.ts` |
| Exporter | Component | 3 | `src/lib/exporter.ts` |
| JSON Highlighter | Component | 3 | `src/lib/highlight.ts` |

**Evidence:** `src/App.tsx`, `src/lib/pdfConverter.ts`, `src/lib/ocr.ts`, `index.html`, `.github/workflows/deploy.yml`
