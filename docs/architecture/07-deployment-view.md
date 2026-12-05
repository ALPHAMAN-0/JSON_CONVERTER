# 7. Deployment view

## Build and run

| Task | Command | What it does | Source |
|------|---------|--------------|--------|
| Install | `npm install` (CI uses `npm ci`) | Installs dependencies from `package-lock.json` in CI | `README.md`, `.github/workflows/deploy.yml` |
| Dev server | `npm run dev` | Runs `vite` on port 5173 under the /JSON_CONVERTER/ base path | `package.json`, `vite.config.ts`, `.claude/launch.json` |
| Unit tests | `npm test` | Runs `vitest run` | `package.json` |
| Type check | `npm run typecheck` | Runs `tsc --noEmit` | `package.json` |
| Production build | `npm run build` | Runs `tsc --noEmit` then `vite build`, output in the dist folder | `package.json` |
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

The `build` job and the `deploy` job are in `.github/workflows/deploy.yml`. The deploy job runs only after the build job passes. Permissions are `contents: read`, `pages: write` and `id-token: write`. Concurrency group `pages` is set without cancelling a running deploy.

## Hosting

- Host: GitHub Pages. The live URL is given in `README.md`.
- Base path: /JSON_CONVERTER/, set in `vite.config.ts`. Asset links depend on it.
- Output: a static dist folder with `index.html` and built assets. No server runtime.

## Configuration

Not applicable: the app source reads no environment variables. No `import.meta.env` or `process.env` use was seen in the files read. The workflow uses no secrets. It uses the built-in Pages and OIDC permissions only.

## Local files and secrets

`.gitignore` excludes the node_modules and dist folders, local override files, DS_Store files and the coverage folder. No env files are present in the repo.
