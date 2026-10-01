**English** | [简体中文](Installation.zh-CN)

# Installation

[Home](Home) · [Usage](Usage) · [FAQ](FAQ)

QR Studio is a static web app. For normal use you do not install anything — open the hosted app at https://nuoyax.github.io/qr-studio/. Install locally only if you want to run, modify, or self-host it.

## Prerequisites

- Node.js **18+** (tested on Node 22)
- npm 9+

## Install and run

Commands are taken verbatim from `package.json`:

```bash
# install dependencies
npm install

# start the dev server (http://localhost:5173)
npm run dev

# type-check + production build
npm run build

# preview the production build locally
npm run preview
```

| Script | Command run | Purpose |
| --- | --- | --- |
| `npm run dev` | `vite` | Start the dev server at http://localhost:5173 |
| `npm run build` | `tsc -b && vite build` | Type-check, then build for production |
| `npm run preview` | `vite preview` | Serve the production build locally |
| `npm test` | `vitest run` | Run the test suite once |
| `npm run test:watch` | `vitest` | Run tests in watch mode |
| `npm run lint` | `eslint .` | Lint the source |

## Build output

The production output is written to `dist/`. The Vite config uses `base: "./"` (relative base) so the built site works from subpaths such as a GitHub Pages project page.

## Deploy

### GitHub Pages (automated)

Pushing to `master` / `main` (or running the workflow manually) triggers `.github/workflows/deploy.yml`, which:

1. Installs dependencies (`npm ci`).
2. Builds the production bundle (`npm run build`).
3. Uploads `dist/` as a Pages artifact and deploys it to GitHub Pages.

The published site is served at https://nuoyax.github.io/qr-studio/.

### Any static host

Because the app is fully client-side, you can serve the contents of `dist/` from any static host — GitHub Pages, Netlify, Vercel, Nginx, etc.

## Releases

Pushing a version tag (`v1.0.0`, `v1.1.0-rc.1`, …) triggers `.github/workflows/release.yml`, which:

1. Builds the production bundle (`npm run build`).
2. Zips `dist/` into `qr-studio-<tag>.zip`.
3. Generates a SHA256 checksum (`checksums-sha256.txt`).
4. Creates a GitHub Release with the zip + checksum attached, and auto-generated notes (commit log since the previous tag). Pre-release tags (containing `-`) are marked as pre-release.

```bash
# create and push a tag to cut a release
git tag v1.1.0
git push origin v1.1.0
```

Artifacts appear under **Releases** on the GitHub repo page.

## Uninstall

There is nothing to uninstall for the hosted app. For a local checkout, delete the cloned directory (and the `node_modules/` and `dist/` folders inside it).
