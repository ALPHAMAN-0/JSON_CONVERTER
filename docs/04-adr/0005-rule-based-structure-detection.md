---
status: accepted
date: 2026-07-10
decision-makers: project maintainers
---

# Use rule-based structure detection

## Context and Problem Statement

The README promises headings, paragraphs, list items, key-value pairs and tables. The input comes
from two sources, the PDF text layer and OCR, so the structurer only sees positioned lines of
text. Which method should turn those lines into typed blocks?

## Decision Drivers

* The same rules must work for PDF and OCR input
* The output must be deterministic and easy to test with small fixtures
* No model file: the bundle and the browser memory stay small
* The rules must be readable by a maintainer

## Considered Options

* Fixed rules and thresholds on font size, vertical gaps, regular expressions and column clustering
* A layout or machine learning model (inferred option)
* Plain text output only (inferred option)

## Decision Outcome

Chosen option: "Fixed rules and thresholds on font size, vertical gaps, regular expressions and
column clustering", because the rules are small enough to read, the tests can use line fixtures,
and the README makes structured output the main goal.

### Consequences

* Good, because behaviour is easy to read and to test with small line fixtures
  (`src/lib/structurer.test.ts`).
* Good, because the same rules apply to PDF and OCR input.
* Bad, because the thresholds (1.15, 1.9, 0.45 and others) are tuned by hand, and unusual
  layouts can be misclassified.
* Bad, because a change to one rule can change many outputs ([arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-09).

### Confirmation

`src/lib/structurer.ts` holds the rules, and `src/lib/structurer.test.ts` has ten test cases for
headings, paragraphs, key-value pairs, list items, tables, OCR confidence and block splits. The
repository has no machine learning model file.

## Pros and Cons of the Options

### A layout or machine learning model

* Good, because it could handle more layouts (inferred).
* Bad, because model files are large, harder to run in the browser, and harder to test (inferred).

### Plain text output only

* Good, because it is very simple and has no thresholds to tune (inferred).
* Bad, because it does not meet the structured-output goal in the README.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/structurer.ts`, `src/lib/structurer.test.ts`, `src/lib/pdfConverter.ts` (the line
grouping and the 12-character threshold), `README.md`. The date is the first commit with the
structurer (`53ea009`, 2026-07-10). The original reasoning was not recorded; points marked
(inferred) are reconstructed. Fixture tests from real samples would make threshold changes safer
([arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-09).
