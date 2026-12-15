<div align="center">

# Atrium

**One front door for ten separate reasoning apps: ten repositories, ten builds, one address.**

![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=nodedotjs&logoColor=white)
![Dependencies](https://img.shields.io/badge/runtime_dependencies-0-2ea44f)
![Static output](https://img.shields.io/badge/output-static_site-2ea44f)

[![Stars](https://img.shields.io/github/stars/zenithal-410/atrium?style=flat&logo=github&label=stars)](https://github.com/zenithal-410/atrium/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/zenithal-410/atrium?style=flat)](https://github.com/zenithal-410/atrium/commits)

[The rooms](#the-ten-rooms) · [Build](#build) · [Data boundary](#data-boundary) · [Running the backends](#running-the-backends)

</div>

---

Atrium is a portal, not a monolith. Each of the ten apps keeps its own frontend, its own FastAPI backend, and its own SQLite database. Atrium builds every frontend with that app's own Astro config, copies the result into `site/<slug>/`, and puts one shared index page and one floating navigation tab in front of them.

> One entrance. Ten separate data sets.

## Features

| Feature | What it does |
|---|---|
| **One front door** | A generated portal at `/` lists all ten rooms with taglines, routes, page counts, and API ports. |
| **Build isolation** | Copies only `frontend/dist/` per app; backend directories, databases, and `.env` files never enter `site/`. |
| **Injected nav tab** | `/_shell/shell.js` adds a floating Atrium tab to every page. It navigates and reads nothing. |
| **Fast rebuilds** | `npm run build:fast` reuses existing `frontend/dist/` folders and only reassembles the portal. |
| **Zero runtime dependencies** | The build and the local server use Node's built-in `fs`, `path`, `http`, and `child_process` only. |
| **Isolation checks** | The build fails if a database, an `.env`, another app's API port, or a shared storage key leaks into `site/`. |

No live demo is configured for this repository: `site/` is a static tree you host yourself, and the ten backends must be deployed separately.

## The ten rooms

| # | Room | Repository | API | Pages |
|---|---|---|---|---|
| 01 | Socratic Debate Partner | [socratic-debate-partner](https://github.com/zenithal-410/socratic-debate-partner) | `8001` | 5 |
| 02 | Bias Mirror | [cognitive-bias-detector](https://github.com/zenithal-410/cognitive-bias-detector) | `8002` | 6 |
| 03 | ContraLens | [contradiction-finder](https://github.com/zenithal-410/contradiction-finder) | `8003` | 6 |
| 04 | Unknown Engine | [unknown-research-engine](https://github.com/zenithal-410/unknown-research-engine) | `8004` | 6 |
| 05 | AI Showrunner | [ai-showrunner](https://github.com/zenithal-410/ai-showrunner) | `8005` | 6 |
| 06 | Counterfactual History | [counterfactual-history](https://github.com/zenithal-410/counterfactual-history) | `8006` | 6 |
| 07 | Architecture Archaeologist | [architecture-archaeologist](https://github.com/zenithal-410/architecture-archaeologist) | `8007` | 6 |
| 08 | Code Optimizer | [code-optimizer](https://github.com/zenithal-410/code-optimizer) | `8008` | 6 |
| 09 | Policy Simulator | [policy-simulator](https://github.com/zenithal-410/policy-simulator) | `8009` | 6 |
| 10 | Premortem Engine | [premortem-engine](https://github.com/zenithal-410/premortem-engine) | `8010` | 7 |

The page counts come from each app's built `dist/` tree; the portal writes them to `site/_portal/build.json` at build time.

## How it works

`src/apps.mjs` is the single source of metadata: slug, display name, tagline, description, route list, accent colors, API port, and repository URL. Everything else is generated from it.

```mermaid
flowchart LR
  R["Ten sibling frontends"] --> B["npm run build per app"]
  B --> D["frontend/dist"]
  D --> C["copy into site/slug/"]
  A["src/apps.mjs"] --> P["portal from src/index.html"]
  P --> I["site/index.html"]
  C --> S["inject _shell/shell.js"]
  I --> S
  S --> Q{"isolation checks"}
  Q -->|pass| L["site/ static tree"]
  Q -->|fail| F["build exits 1"]
  L --> V["serve.mjs on :4400"]
```

The build in `scripts/build.mjs` runs six steps:

1. Installs each frontend's dependencies when `node_modules/` is missing (`npm ci` if a lockfile exists, otherwise `npm install`).
2. Runs each app's own `npm run build`, falling back to its local `astro build` only when the app's type-check step fails.
3. Copies only `frontend/dist/` into `site/<slug>/`.
4. Renders the portal from `src/index.html`, replacing placeholders with content from `src/apps.mjs`, and writes `site/_portal/build.json`.
5. Injects `<script src="/_shell/shell.js" defer>` into every built HTML page.
6. Runs the isolation checks and exits non-zero on any violation.

`scripts/serve.mjs` is a zero-dependency static server for `site/`: it serves HTML with `no-store`, assets with a one-hour cache, redirects `/room` to `/room/`, and renders a room index on 404.

## Quick start

Requires Node.js 20+ and npm. The ten sibling repositories must be checked out next to `atrium/`, each with a `frontend/` directory:

```text
parent/
  atrium/
  socratic-debate-partner/
  cognitive-bias-detector/
  contradiction-finder/
  unknown-research-engine/
  ai-showrunner/
  counterfactual-history/
  architecture-archaeologist/
  code-optimizer/
  policy-simulator/
  premortem-engine/
```

Then:

```bash
git clone https://github.com/zenithal-410/atrium.git
cd atrium
npm run build     # build all ten frontends, then assemble site/
npm start         # http://localhost:4400
```

Other scripts:

```bash
npm run build:fast   # reuse existing frontend/dist folders, reassemble only
npm run dev          # alias for npm start
npm run preview      # alias for npm start
```

The server reads `PORT` (default `4400`) and `HOST` (default `localhost`) from the environment.

## Project structure

```text
src/
  apps.mjs        Metadata for the ten rooms: names, routes, ports, accents, repos
  index.html      Portal template with {{ROOMS}}, {{SPECTRUM}}, {{TOTAL_PAGES}} tokens
  portal.css      Portal styles
  shell.js        Injected navigation tab, templated with __ATRIUM_APPS__
  favicon.svg     Portal icon
scripts/
  build.mjs       Build orchestration, assembly, and isolation checks
  serve.mjs       Static file server for site/
site/             Generated output (gitignored)
```

## Data boundary

| Concern | Atrium | Each room |
|---|---|---|
| URL space | `/` only | `/<slug>/` |
| Build | portal + shell | its own Astro build |
| Backend | none | its own FastAPI process on `8001`–`8010` |
| Database | none | its own SQLite file inside `backend/` |
| Search | none | its own index |
| Browser storage | none | `codebase_id` in Architecture Archaeologist only |
| Deployment | static `site/` | its own API deployment |

The portal reads only each app's name, tagline, description, route list, port, and built page count. It never reads a database, a search index, or a saved session, and the injected tab makes no requests.

The build enforces this. It fails when `site/` contains a `backend/` directory, a `.env*` file, a `*.db`/`*.sqlite`/`*.sqlite3` file, a reference to another app's localhost port, or a `localStorage` key shared by two apps.

## Running the backends

Atrium does not start or proxy the backends. Start each one in its own repository, allowing the portal origin:

```bash
cd ../socratic-debate-partner/backend
FRONTEND_ORIGIN=http://localhost:4400 uvicorn app.main:app --port 8001
```

Repeat for the other nine, using the ports from the table. Each app's default `FRONTEND_ORIGIN` is its own Astro dev port (`4321`–`4330`), which is why the portal needs the override.

Use `http://localhost:4400`, not `http://127.0.0.1:4400`: the CORS configuration is built from `FRONTEND_ORIGIN`, and `127.0.0.1` is a different origin.

## Deployment

`site/` is a static tree. Serve it at the root of a domain with any static host. The frontends load, but each room's API still has to be reachable at the URL in its own `frontend/src/lib/apiClient.ts` (default `http://localhost:<port>`) or overridden at build time with that app's `PUBLIC_API_BASE`.

## Contributing

The portal is intentionally thin; most changes belong in the individual room repositories. Open an issue in [atrium](https://github.com/zenithal-410/atrium/issues) for portal, build, or isolation-check problems.

No license file is included in this repository.
