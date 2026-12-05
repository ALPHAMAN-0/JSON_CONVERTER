---
status: accepted
date: 2026-07-10
decision-makers: project maintainers
---

# Use pdf.js for PDF text and Tesseract.js for OCR

## Context and Problem Statement

PDF files often have a text layer with positions. Scanned pages and images have no text layer,
so they need OCR. Both steps must run in the browser ([ADR-0003](0003-client-only-no-backend.md)).
The structurer needs lines with positions and font sizes ([`src/types.ts`](../../src/types.ts)).
Which libraries should read PDF text and run OCR?

## Decision Drivers

* Keep exact text and reading order for born-digital PDFs
* Position data for every text run, for table and column detection
* Run in the browser with no server
* One OCR path for scanned pages and images

## Considered Options

* `pdfjs-dist` (pdf.js) for the text layer, and `tesseract.js` for OCR, with OCR only for
  near-empty PDF pages and for images
* Run OCR on every PDF page (inferred option)
* A PDF text library that returns plain text only (inferred option)
* A server-side OCR service (inferred option)

## Decision Outcome

Chosen option: "`pdfjs-dist` for the text layer, and `tesseract.js` for OCR, with OCR only for
near-empty PDF pages and for images", because the text layer keeps exact text and positions, and
OCR is needed only where the text layer is almost empty.

### Consequences

* Good, because born-digital PDFs keep their exact text and reading order.
* Good, because scanned pages and images go through the same OCR code.
* Bad, because OCR is heavy. Jobs run one at a time, so a batch of scans takes a long time
  (`src/lib/ocr.ts`).
* Bad, because the 12-character threshold is fixed and can misclassify a page with little text.

### Confirmation

`package.json` depends on `pdfjs-dist` and `tesseract.js`. `src/lib/pdfConverter.ts` uses
`SCANNED_PAGE_CHAR_THRESHOLD = 12`. `src/lib/ocr.ts` chains every job onto one promise, so jobs
run one at a time on one worker.

## Pros and Cons of the Options

### Run OCR on every PDF page

* Good, because there is one path for all pages (inferred).
* Bad, because it is much slower, and text-layer PDFs already have exact text (inferred).

### A PDF text library that returns plain text only

* Good, because the API is simpler (inferred).
* Bad, because there are no item positions, and the table and column detection needs them
  (`src/lib/pdfConverter.ts`, `src/lib/structurer.ts`).

### A server-side OCR service

* Good, because the OCR models can be stronger (inferred).
* Bad, because files would leave the browser, which conflicts with [ADR-0003](0003-client-only-no-backend.md).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `src/lib/ocr.ts`, `package.json`. The
date is the first commit with these dependencies (`53ea009`, 2026-07-10). The original reasoning
was not recorded; points marked (inferred) are reconstructed. The OCR language data is loaded at
run time ([arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-03). Cancelling a running
OCR job is not supported (R-02).
