# 1. Introduction and goals

JSON Converter turns PDF files and images into structured JSON, and it does this in the visitor's
browser without an upload.

## Requirements overview

A visitor drops one file or a whole folder. Each convertible file becomes its own JSON document. A
folder is shown as a collapsible tree, and a combined `workspace.json` file mirrors that tree. The
full list with IDs is in the [RTM](../05-rtm/README.md).

Key features:

- PDF to JSON from the PDF text layer, keeping reading order and positions ([FR-01](../05-rtm/README.md#functional-requirements)).
- Image to JSON through OCR for PNG, JPG, WEBP, BMP, GIF and AVIF ([FR-02](../05-rtm/README.md#functional-requirements)).
- OCR fallback for PDF pages with fewer than 12 text characters ([FR-03](../05-rtm/README.md#functional-requirements)).
- Structure detection: headings with levels, paragraphs, list items, key-value pairs and tables ([FR-04](../05-rtm/README.md#functional-requirements) to [FR-08](../05-rtm/README.md#functional-requirements)).
- Folder upload shown as a tree, with one JSON document per file ([FR-09](../05-rtm/README.md#functional-requirements), [FR-11](../05-rtm/README.md#functional-requirements)).
- Combined `workspace.json` download that mirrors the tree ([FR-13](../05-rtm/README.md#functional-requirements)).
- Client-side only: no server and no upload of user files ([NFR-01](../05-rtm/README.md#non-functional-requirements)).

## Quality goals

| Priority | Quality goal | Motivation | RTM |
|----------|--------------|------------|-----|
| 1 | Security (privacy of user files) | The README says files never leave the machine. Inferred from the design: no code path uploads them. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Performance efficiency | Large batches and OCR are heavy. The code caps concurrency and render size (inferred from code). | FR-14 ([RTM](../05-rtm/README.md#functional-requirements)), NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Reliability | A bad file must not break the batch. Errors are shown per file, and CLEAR ignores late results (inferred from code). | FR-15, FR-16 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 4 | Maintainability | Strict type checks and unit tests run in CI before each deploy (inferred from code). | NFR-02, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Usability | The tree, the counters and the preview give the visitor status at each step (inferred from code). Accessibility is partial. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| End user | Converts a file or a folder, gets JSON, and trusts that the file stays on the device |
| Site owner | Publishes the site from `main`, and keeps the build and tests passing |
| Maintainer (developer) | Changes the structure rules and keeps the docs and the RTM current |

**Evidence:** `README.md`, `src/App.tsx`, `src/components/`, `src/lib/`, `.github/workflows/deploy.yml`
