# ADR-0006: Publish with GitHub Pages through GitHub Actions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is a static site with no server (ADR-0003). The repo is on GitHub. The README documents a live site on GitHub Pages and the one-time Pages setting. The workflow runs on each push to `main` (`.github/workflows/deploy.yml`).

## Decision
We build the site in GitHub Actions and publish the dist folder to GitHub Pages with the official Pages actions. The build and tests must pass before the deploy job runs.

## Alternatives Considered
### Alternative 1: A separate static host such as Netlify or Vercel
- **Pros**: Preview deploys and other features.
- **Cons**: Another account and service to manage.
- **Why not**: The repo does not say. (inferred)

### Alternative 2: Publish from a `gh-pages` branch by hand
- **Pros**: Simple, no workflow file.
- **Cons**: Manual step. Risk of publishing a build that was not tested.
- **Why not**: The repo does not say. (inferred) The workflow runs tests and build first.

## Consequences
### Positive
- Every push to `main` is tested, built and published with no manual step.
- The deploy only runs after the build job passes.

### Negative
- The Pages source must be set to GitHub Actions once, in the repository settings (`README.md`).
- The base path /JSON_CONVERTER/ is fixed in `vite.config.ts` (R-05).

### Risks
- A change to `main` goes live without a review step in the workflow. Branch protection is outside the repo and not visible here.
