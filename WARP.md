# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Commands and Development Workflow

This is a minimal Astro 5 project using `pnpm` and the Astro CLI.

### Install dependencies

```sh
pnpm install
```

### Run the dev server

Starts Astro’s local dev server on `http://localhost:4321/` (default from the starter README).

```sh
pnpm dev
```

### Build for production

Outputs the static site into `dist/`.

```sh
pnpm build
```

### Preview the production build

Serves the contents of `dist/` locally.

```sh
pnpm preview
```

### Astro CLI utilities

The `astro` CLI is exposed via a script:

```sh
pnpm astro -- --help
```

Commonly useful:

```sh
pnpm astro check     # Type-checks / validates the project
```

### Tests and linting

There is currently **no test runner or linter configured** (no `test`/`lint` scripts in `package.json`).

If you need to add tests or linting, first introduce the appropriate tooling (e.g. Vitest/Playwright/ESLint via `astro add` or manual setup) and then add corresponding `scripts` to `package.json` before relying on test/lint commands.

## High-Level Architecture

This repo is essentially the default **Astro Basics starter** with a single page and a simple layout/component structure.

### Project layout

- `public/`
  - Static assets served at the site root (e.g. `public/favicon.svg` is available as `/favicon.svg`).
- `src/`
  - `assets/`
    - Static assets imported by components (e.g. `astro.svg`, `background.svg`).
  - `components/`
    - Reusable Astro components.
    - `Welcome.astro` – main hero/landing content for the home page, including links to Astro docs and Discord and a simple promotional card.
  - `layouts/`
    - Layout shells that wrap pages.
    - `Layout.astro` – defines the overall HTML document structure (doctype, `<html>`, `<head>`, `<body>`), sets the favicon, viewport, and page title, and renders a `<slot />` where page content is injected.
  - `pages/`
    - Route-based pages: each `.astro` file under `pages` becomes a route.
    - `index.astro` – the home route (`/`). Imports `Layout.astro` and `Welcome.astro`, and renders:
      - `<Layout>` as the outer shell
      - `<Welcome />` as the page content inside the layout’s `<slot />`

### Configuration

- `package.json`
  - `"type": "module"` – project uses ES modules.
  - `scripts`:
    - `dev`: `astro dev`
    - `build`: `astro build`
    - `preview`: `astro preview`
    - `astro`: `astro`
  - `dependencies`:
    - `astro@^5.16.3` – core framework.

- `astro.config.mjs`
  - Uses `defineConfig({})` with no extra options, meaning default Astro behavior (no integrations, adapters, or custom config yet).

- `tsconfig.json`
  - Extends `astro/tsconfigs/strict`, enabling Astro’s strict TypeScript/JS type-checking defaults.
  - `include`: `".astro/types.d.ts"` and all files under the project.
  - `exclude`: `dist` build output.

### Rendering model

- The site is currently **purely static**:
  - One static route (`/`) defined by `src/pages/index.astro`.
  - No server endpoints, no API routes, and no dynamic data fetching.
- Page composition:
  - `index.astro` (route) → wraps content with `Layout.astro` (document shell) → renders `Welcome.astro` (main UI and styling) and image assets.

This structure is a good starting point for adding additional pages, layouts, and components; new routes should generally be added under `src/pages/`, and shared structure should be factored into `src/layouts/` and `src/components/`.