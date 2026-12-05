# JSON Converter: documentation

JSON Converter is a static, browser-only web app. It converts PDF files and images into structured
JSON, entirely in the visitor's browser. It is built with React 19, TypeScript and Vite, uses
pdf.js and Tesseract.js, and is published on GitHub Pages. The product overview is in
[../README.md](../README.md).

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files were written before this docs set. They are kept as they are.

- [../README.md](../README.md): product overview, features, output shape, development and deployment steps.
- [../ARCHITECTURE.md](../ARCHITECTURE.md): an older architecture note at the repository root. It can drift from these docs ([arc42 §11](02-arc42/11-risks-and-technical-debt.md), R-13).
- [../CLAUDE.md](../CLAUDE.md): notes for coding assistants about commands and key files.
- [../Instruction.md](../Instruction.md): a setup note for generating the root notes. It is not product documentation.
- Root component notes, one per source module, with the same names as the modules: `App.md`, `DropZone.md`, `FileTree.md`, `Inspector.md`, `TreeBuilder.md`, `ConvertController.md`, `PdfConverter.md`, `ImageConverter.md`, `OCR.md`, `Structurer.md`, `ResultBuilder.md`, `Exporter.md`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `141eeac` | Whole repository: the docs moved to the five-pillar layout (Migrate) and checked against the code |
