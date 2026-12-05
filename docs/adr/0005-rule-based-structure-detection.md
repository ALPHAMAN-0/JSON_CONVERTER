# ADR-0005: Use rule-based structure detection

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The README promises headings, paragraphs, list items, key-value pairs and tables. These come from both PDF text layers and OCR, so the input is only positioned lines of text. The rules are visible in `src/lib/structurer.ts`. The tests are in `src/lib/structurer.test.ts`. The repo has no machine learning model and no model file.

## Decision
We classify lines with fixed rules. The rules use font size ratios, vertical gaps, regular expressions for list markers and key-value pairs, and clustering of segment start positions for tables.

## Alternatives Considered
### Alternative 1: A layout or machine learning model
- **Pros**: Could handle more layouts.
- **Cons**: Model files are large. Harder to run in the browser. Harder to test.
- **Why not**: The repo does not say. (inferred)

### Alternative 2: Output plain text only
- **Pros**: Very simple. No thresholds to tune.
- **Cons**: Does not meet the structured-output goal in the README.
- **Why not**: The README makes structure the main output. (`README.md`)

## Consequences
### Positive
- Behaviour is easy to read and to test with small line fixtures (`src/lib/structurer.test.ts`).
- The same rules apply to PDF and OCR input.

### Negative
- Thresholds such as 1.15, 1.9 and 0.45 are tuned by hand. Unusual layouts can be misclassified.

### Risks
- Changing one rule can change many outputs. Tests cover only ten cases.
- See `docs/architecture/11-risks-and-technical-debt.md`, R-09.
