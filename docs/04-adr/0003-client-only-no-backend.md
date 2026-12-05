---
status: accepted
date: 2026-07-10
decision-makers: project maintainers
---

# Run conversion in the browser with no backend

## Context and Problem Statement

Users convert documents that may be private. The README states that files never leave the
machine and that the app has no server. The code reads files with the browser File API, and no
code path uploads them. The app is served as static files. Where should PDF parsing and OCR run?

## Decision Drivers

* Private documents must not be uploaded
* No server to run, secure or pay for
* The privacy statement should be true by design, not only by policy

## Considered Options

* Parse and OCR in the browser, with no backend
* A server API that converts uploaded files (inferred)
* Browser conversion with an optional server step for hard files (inferred)

## Decision Outcome

Chosen option: "Parse and OCR in the browser, with no backend", because files are then read
locally and never leave the device, and the site is plain static hosting.

### Consequences

* Good, because the privacy statement holds by design: no code path sends a user file anywhere.
* Good, because there is no server to run (inferred from the static hosting).
* Bad, because conversion uses the user's device. Large files and OCR can be slow or use much
  memory ([arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-08).
* Bad, because each browser loads its own OCR language data ([R-03](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

No `fetch` call or upload code sends user files in `src/`. The only network requests are the
font stylesheet and the OCR language data, which are not user files
([arc42 §3](../02-arc42/03-context-and-scope.md)). The privacy statement is in `README.md`.

## Pros and Cons of the Options

### A server API that converts uploaded files

* Good, because heavier engines can run on the server, and the server controls versions and
  resources (inferred).
* Bad, because uploads contain private documents, and the server needs storage and privacy
  handling (inferred).

### Browser conversion with an optional server step for hard files

* Good, because hard scans could go to a stronger engine (inferred).
* Bad, because there are two code paths, and users must be told when a file leaves the browser
  (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/pdfConverter.ts`, `src/lib/imageConverter.ts`, `src/components/DropZone.tsx`,
`.github/workflows/deploy.yml`, `README.md`. The date is the first commit with the converter
modules (`53ea009`, 2026-07-10). The original reasoning was not recorded; points marked
(inferred) are reconstructed. Browser support for GIF and AVIF decoding through
`createImageBitmap` varies, and the repository has no test for them
([FR-02](../05-rtm/README.md#functional-requirements)).
