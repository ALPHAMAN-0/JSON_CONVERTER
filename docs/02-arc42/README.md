# arc42 architecture documentation

JSON Converter is a static, browser-only web app. It is a React 19 and TypeScript single-page app
built with Vite. A visitor drops PDF files, images or a whole folder. The app reads the text of
PDFs with pdf.js, runs OCR on images and scanned pages with Tesseract.js, groups the text into
headings, paragraphs, list items, key-value pairs and tables, and offers the result as JSON. There
is no backend. The site is published to GitHub Pages.

The C4 diagrams are in [03-c4-model](../03-c4-model/README.md). The decisions are in
[04-adr](../04-adr/README.md). The requirements and their status are in the [RTM](../05-rtm/README.md).

## Sections

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the app does for a visitor, and its top five quality goals |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Browser-only, React 19, Vite 6, strict TypeScript, base path, and CI on Node 20 |
| 3 | [Context and scope](03-context-and-scope.md) | Who uses the app, what leaves the browser (nothing with user files), and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | The main technology choices and the three-layer split |
| 5 | [Building block view](05-building-block-view.md) | Each module under `src/` and its job |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: folder drop, OCR fallback, image OCR and CLEAR |
| 7 | [Deployment view](07-deployment-view.md) | Build commands, the GitHub Actions pipeline and GitHub Pages hosting |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Input checks, errors, concurrency, escaping and output format |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The ADR list with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and eight measurable scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Fourteen known risks, highest priority first |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and the docs |

## Quick tour

For a ten-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks).

**Evidence:** `README.md`, `package.json`, `src/App.tsx`, `src/lib/`, `vite.config.ts`, `.github/workflows/deploy.yml`
