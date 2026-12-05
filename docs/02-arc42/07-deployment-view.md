# 7. Deployment view

This section shows how the app is built, tested and hosted. The diagram is in
[C4 Deployment](../03-c4-model/05-deployment.md).

## Build and run

These commands are the ones in `package.json` and `README.md`. They were not run for this docs set.

| Task | Command | What it does | Source |
|------|---------|--------------|--------|
| Install | `npm install` (CI uses `npm ci`) | Installs dependencies from `package-lock.json` | `README.md`, `.github/workflows/deploy.yml` |
| Dev server | `npm run dev` | Runs `vite` on port 5173 under the `/JSON_CONVERTER/` base path | `package.json`, `vite.config.ts`, `.claude/launch.json` |
| Unit tests | `npm test` | Runs `vitest run` | `package.json` |
| Type check | `npm run typecheck` | Runs `tsc --noEmit` | `package.json` |
| Production build | `npm run build` | Runs `tsc --noEmit` and then `vite build`, output in `dist/` | `package.json` |
| Preview build | `npm run preview` | Runs `vite preview` | `package.json` |

## Pipeline

```mermaid
flowchart LR
    Push["Push to main or manual run"] --> Checkout["Checkout"]
    Checkout --> Setup["Setup Pages and Node 20"]
    Setup --> Ci["npm ci"]
    Ci --> Test["npm test"]
    Test --> Build["npm run build"]
    Build --> Artifact["Upload dist as Pages artifact"]
    Artifact --> Deploy["Deploy to GitHub Pages job"]
    Deploy --> Site["Live static site"]
```

The `build` job and the `deploy` job are in `.github/workflows/deploy.yml`. The deploy job runs only
after the build job passes. Permissions are `contents: read`, `pages: write` and `id-token: write`.
The concurrency group `pages` is set without cancelling a running deploy.

## Infrastructure

- **Host:** GitHub Pages. The live URL is given in `README.md`.
- **Base path:** `/JSON_CONVERTER/`, set in `vite.config.ts`. Asset links depend on it.
- **Output:** a static `dist/` folder with `index.html` and built assets. No server runtime.
- **Environments:** local development (`npm run dev`) and production (GitHub Pages). The repository
  defines no preview environment.

## Configuration

Not applicable: the app source reads no environment variables. No `import.meta.env` or
`process.env` use appears in `src/`. The workflow uses no secrets and only the built-in Pages and
OIDC permissions.

## Local files and secrets

`.gitignore` excludes `node_modules/`, `dist/`, `*.local` files, `.DS_Store` and `coverage/`. No
environment file is tracked in the current tree. An environment file and other injected files were
removed from the history in commit `7678826` (see [§11](11-risks-and-technical-debt.md), R-14).

**Evidence:** `package.json`, `vite.config.ts`, `.github/workflows/deploy.yml`, `.gitignore`, `README.md`, `.claude/launch.json`
