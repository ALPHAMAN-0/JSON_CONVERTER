# JSON Converter documentation

This folder holds the project documentation. It is generated from the code and config as they were on 2026-12-05. The product overview is in [../README.md](../README.md).

## What is in each folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, sections 01 to 12 |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (design, code and test links) |

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to behaviour, structure or deployment changes the matching doc in the same pull request as the code.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes it and update the old one's status.
- Every new requirement gets a row in the traceability matrix.
- Links between docs are relative, so they work on GitHub and in local viewers.
