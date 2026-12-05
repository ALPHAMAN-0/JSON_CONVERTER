# ADR-0003: Run conversion in the browser with no backend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Users convert documents that may be private. The README says that files never leave the machine and that there is no server. The code reads files with the browser File API and has no upload code path (`src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `src/components/DropZone.tsx`). The app is hosted as static files (`.github/workflows/deploy.yml`).

## Decision
We run all parsing and OCR in the browser. Files are read locally and are never uploaded.

## Alternatives Considered
### Alternative 1: A server API that converts uploaded files
- **Pros**: Can use heavier engines. Server controls versions and resources.
- **Cons**: Uploads private documents. Needs a server, storage and privacy handling.
- **Why not**: The README states the no-upload design as a feature. (inferred for the reasons beyond that)

### Alternative 2: Browser conversion with an optional server step for hard files
- **Pros**: Hard scans could go to a stronger engine.
- **Cons**: Two code paths. Users must be told when a file leaves the browser.
- **Why not**: Not in the repo. (inferred)

## Consequences
### Positive
- The privacy statement is true by design, not only by policy.
- No server to run or pay for. (inferred from the static hosting)

### Negative
- Conversion uses the user's device. Large files and OCR can be slow or use much memory.
- Each browser must do its own OCR setup.

### Risks
- Browser support differs for image formats such as GIF and AVIF through `createImageBitmap` (`src/lib/imageConverter.ts`). The repo has no test for them.
