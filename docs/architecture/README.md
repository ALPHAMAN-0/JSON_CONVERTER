# arc42 architecture documentation

JSON Converter is a static, browser-only web app. It is a React 19 and TypeScript single-page app built with Vite. A user drops PDF files or images, or a whole folder. The app extracts text and layout in the browser (pdf.js for PDF text, Tesseract.js for OCR), groups the text into blocks such as headings, paragraphs, lists, key-value pairs and tables, and offers the result as JSON. There is no backend. The site is published to GitHub Pages.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)
