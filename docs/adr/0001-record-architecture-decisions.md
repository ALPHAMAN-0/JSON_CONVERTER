# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is when this record was created.

## Context
The app has several structural choices that are not obvious from the code alone: a browser-only design, a rule-based structurer, and a GitHub Pages deployment. A future change could undo one of these choices without knowing why it was made. The repo had no ADR folder and no decision log before this set.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, in the Nygard format. An accepted ADR is not rewritten. A changed decision gets a new ADR that supersedes it.

## Alternatives Considered
### Alternative 1: Keep decisions only in ARCHITECTURE.md
- **Pros**: One file. Already present at the repo root.
- **Cons**: One file mixes the current state with the history. Decisions are hard to find and hard to supersede.
- **Why not**: The repo already has root notes that can drift (see `docs/architecture/11-risks-and-technical-debt.md`, R-13). A dated, numbered record is easier to keep current. (inferred)

### Alternative 2: Use a wiki or issue tracker
- **Pros**: Easy to edit and discuss.
- **Cons**: Lives outside the repo, so it can drift from the code and is not part of a pull request.
- **Why not**: The docs-as-code rule keeps docs next to the code. (inferred)

## Consequences
### Positive
- Decisions are visible in the repo and reviewed in pull requests.
- New contributors can see why the app is built as it is.

### Negative
- Each decision needs a short write-up. Small changes do not need an ADR.

### Risks
- ADRs for old decisions were reconstructed and may miss the original reasoning. They are marked as backfilled.
