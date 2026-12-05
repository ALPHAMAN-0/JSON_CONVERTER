---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Several structural choices in this project are not obvious from the code alone: a browser-only
design, a rule-based structurer, and a GitHub Pages deployment. A future change could undo one
of them without anyone knowing why it was made. The repository had no decision log before the
docs set was added. How should decisions be recorded so they stay next to the code and are
easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code it describes, and has a known structure that records the
options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the
code change. The [ADR index](README.md) lists every record, and [arc42 §9](../02-arc42/09-architecture-decisions.md)
repeats the index.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`,
which had the same decision and the same number. The decisions in ADRs 0002 to 0006 were
backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. The first git
evidence for this decision is the docs commit `141eeac` (2026-12-05). See the [ADR index](README.md).
MADR: https://adr.github.io/madr/
