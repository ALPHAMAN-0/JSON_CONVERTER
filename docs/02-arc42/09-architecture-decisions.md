# 9. Architecture decisions

Each ADR records one decision. The full index is in [../04-adr/README.md](../04-adr/README.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-react-vite-typescript-frontend.md) | Use React, Vite and TypeScript for the frontend | accepted | 2026-07-10 |
| [0003](../04-adr/0003-client-only-no-backend.md) | Run conversion in the browser with no backend | accepted | 2026-07-10 |
| [0004](../04-adr/0004-pdfjs-and-tesseract-for-extraction.md) | Use pdf.js for PDF text and Tesseract.js for OCR | accepted | 2026-07-10 |
| [0005](../04-adr/0005-rule-based-structure-detection.md) | Use rule-based structure detection | accepted | 2026-07-10 |
| [0006](../04-adr/0006-github-pages-static-hosting.md) | Publish with GitHub Pages through GitHub Actions | accepted | 2026-07-10 |

The dates are the earliest git evidence for each decision. For ADRs 0002 to 0006 that is the first
commit of the project (`53ea009`). The original decision dates were not recorded, so these are not
the dates the decisions were discussed.

**Evidence:** `docs/04-adr/`, git history of `package.json`, `src/`, `.github/workflows/deploy.yml`
