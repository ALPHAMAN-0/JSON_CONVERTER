# ADR-0004: Use pdf.js for PDF text and Tesseract.js for OCR

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
PDF files often have a text layer with positions. Scanned pages and images have no text layer, so they need OCR. Both must run in the browser (ADR-0003). The structurer needs lines with positions and font sizes (`src/types.ts`). The dependencies are `pdfjs-dist` and `tesseract.js` (`package.json`).

## Decision
We use `pdfjs-dist` to read the PDF text layer and its positions. We use `tesseract.js` for OCR. OCR runs for images, and for PDF pages with fewer than 12 text characters. All OCR jobs share one worker.

## Alternatives Considered
### Alternative 1: Run OCR on every PDF page
- **Pros**: One path for all pages.
- **Cons**: Much slower. Text-layer PDFs already have exact text. (inferred)
- **Why not**: The code uses the text layer first, and OCR only when the page is almost empty (`src/lib/pdfConverter.ts`).

### Alternative 2: A PDF text library that returns plain text only
- **Pros**: Simpler API.
- **Cons**: No item positions. The table and column detection needs positions (`src/lib/pdfConverter.ts`, `src/lib/structurer.ts`).
- **Why not**: The repo does not name the alternative. (inferred)

### Alternative 3: Server-side OCR service
- **Pros**: Stronger OCR models.
- **Cons**: Files would leave the browser. Conflicts with ADR-0003.
- **Why not**: Ruled out by ADR-0003.

## Consequences
### Positive
- Born-digital PDFs keep their exact text and reading order.
- Scanned pages and images are handled by the same OCR code.

### Negative
- OCR is heavy. Jobs are serialized (`src/lib/ocr.ts`), so a batch of scans takes a long time.
- The OCR language data is loaded at run time (see `docs/architecture/11-risks-and-technical-debt.md`, R-03).

### Risks
- The 12-character threshold can misclassify a page with little text. It is a fixed number (`src/lib/pdfConverter.ts`).
- Cancelling a running OCR job is not supported (R-02).
