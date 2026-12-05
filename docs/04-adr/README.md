# Architecture Decision Records

This folder records the significant technical decisions of JSON Converter in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-react-vite-typescript-frontend.md) | Use React, Vite and TypeScript for the frontend | accepted | 2026-07-10 |
| [0003](0003-client-only-no-backend.md) | Run conversion in the browser with no backend | accepted | 2026-07-10 |
| [0004](0004-pdfjs-and-tesseract-for-extraction.md) | Use pdf.js for PDF text and Tesseract.js for OCR | accepted | 2026-07-10 |
| [0005](0005-rule-based-structure-detection.md) | Use rule-based structure detection | accepted | 2026-07-10 |
| [0006](0006-github-pages-static-hosting.md) | Publish with GitHub Pages through GitHub Actions | accepted | 2026-07-10 |

The dates are the earliest git evidence for each decision. ADRs 0002 to 0006 were written
from the code on 2026-12-05 and converted to MADR on 2026-12-06. Their "More Information"
sections name the evidence.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change it belongs to (or
   open a pull request with that change).
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
