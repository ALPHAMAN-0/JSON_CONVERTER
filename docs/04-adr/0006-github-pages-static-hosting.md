---
status: accepted
date: 2026-07-10
decision-makers: project maintainers
---

# Publish with GitHub Pages through GitHub Actions

## Context and Problem Statement

The app is a static site with no server ([ADR-0003](0003-client-only-no-backend.md)), and the
source is on GitHub. The live site must update on each change to `main`, and a build that fails
its tests must not be published. How should the site be built and published?

## Decision Drivers

* No manual publish step
* Tests and the build must pass before anything is published
* No server or paid host

## Considered Options

* GitHub Actions builds the site and deploys it to GitHub Pages with the official Pages actions
* A separate static host such as Netlify or Vercel (inferred option)
* A hand-published `gh-pages` branch (inferred option)

## Decision Outcome

Chosen option: "GitHub Actions builds the site and deploys it to GitHub Pages with the official
Pages actions", because every push to `main` is then tested, built and published with no manual
step, and the deploy job runs only after the build job passes.

### Consequences

* Good, because every push to `main` is tested, built and published with no manual step.
* Good, because the deploy job depends on the build job, so a failed test stops the deploy.
* Bad, because the Pages source must be set to GitHub Actions once, in the repository settings
  (`README.md`).
* Bad, because the base path `/JSON_CONVERTER/` is fixed in `vite.config.ts` ([R-05](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`.github/workflows/deploy.yml` has a `build` job (checkout, `npm ci`, `npm test`, `npm run build`,
upload of `dist`) and a `deploy` job with `needs: build`. The workflow runs on pushes to `main`
and on manual runs.

## Pros and Cons of the Options

### A separate static host such as Netlify or Vercel

* Good, because preview deploys and other features are included (inferred).
* Bad, because it needs another account and service (inferred).

### Publish from a `gh-pages` branch by hand

* Good, because it is simple and needs no workflow file (inferred).
* Bad, because it is a manual step, and a build that was not tested could be published (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`.github/workflows/deploy.yml`, `vite.config.ts`, `README.md`. The date is the first commit with the
workflow (`53ea009`, 2026-07-10). The original reasoning was not recorded; points marked
(inferred) are reconstructed. Branch protection on `main` is set outside the repository and is not
visible here, so a change to `main` goes live without a review step in the workflow.
