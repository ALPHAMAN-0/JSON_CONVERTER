# C4 Deployment diagram, JSON Converter

This supplementary diagram shows where the app is built, published and run. It is drawn from
the workflow in `.github/workflows/deploy.yml`. It is for developers and operators.

```mermaid
flowchart TB
    owner(["<b>Site owner</b><br/>[Person]<br/>Pushes to main"])
    subgraph gha ["GitHub Actions runner [Deployment node: ubuntu-latest, Node 20]"]
        build["<b>Build job</b><br/>[Container: GitHub Actions job]<br/>npm ci, npm test, npm run build, upload dist"]
        deploy["<b>Deploy job</b><br/>[Container: GitHub Actions job]<br/>Publishes the uploaded Pages artifact"]
    end
    subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
        site["<b>Static site</b><br/>[Container: dist folder]<br/>index.html and built assets"]
    end
    subgraph visitor ["Visitor device [Deployment node: web browser]"]
        browserApp["<b>Web App</b><br/>[Container: React 19 single-page app]"]
    end

    owner -->|"Pushes to main using<br/>[git]"| build
    build -->|"Uploads dist as Pages artifact using<br/>[actions/upload-pages-artifact]"| deploy
    deploy -->|"Publishes the site using<br/>[actions/deploy-pages, OIDC]"| site
    site -->|"Serves files to the browser using<br/>[HTTPS]"| browserApp

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class owner c4person
    class build,deploy,site,browserApp c4container
    style gha fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
    style visitor fill:none,stroke:#444444
```

The build job runs on pushes to `main` and on manual runs. The deploy job runs only after the
build job passes. The Pages source must be set to GitHub Actions once, in the repository
settings (`README.md`). The Vite base path `/JSON_CONVERTER/` is set in `vite.config.ts`.

Local development runs `npm run dev`, which starts the Vite dev server on port 5173 under the
same base path (`.claude/launch.json`, `package.json`). No other deployment target is in the
repository.

**Evidence:** `.github/workflows/deploy.yml`, `vite.config.ts`, `README.md`, `package.json`
