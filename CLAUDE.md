# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo exists to share AI-project mocks and designs with Paul (invrt.co) by hosting
them as static pages on **GitHub Pages**. Emailing the files rendered them incorrectly;
serving them over HTTPS from GitHub renders them as intended. The repo is delivery
infrastructure, not an application — each file is a finished, self-contained artifact.

Remote: `https://github.com/niallfogarty/invrt-share` (account: niallfogarty, not the
SynergySuite work account).

## Architecture

Each `.html` file at the repo root is a **standalone, fully self-contained page** — open
one directly in a browser and it works with no server, build step, or sibling files.

- **`AI Agent Console (Standalone).html`** — a bundled single-file app (~1.7 MB). The
  `#__bundler_*` elements (`__bundler_thumbnail`, `__bundler_loading`) are a loading/
  thumbnail shell injected by the bundler that produced it; the real app boots from inline
  JS once loaded. It is generated output — edit the source it was exported from, then
  re-export, rather than hand-editing the bundle.
- **`dashboard-overhaul-demo.html`** — a hand-authored design mock (~69 KB). All styling is
  inline `<style>` driven by CSS custom properties in `:root`; fonts load from Google Fonts
  CDN, so this page needs network access to render with its intended typography.

`index.html` is a hand-authored landing page (warm cream / Fraunces serif aesthetic,
matching `dashboard-overhaul-demo.html`) that links to each mock — it exists so the repo
root URL is shareable without exposing percent-encoded filenames. When adding a new mock,
add a matching card to `index.html` (use the percent-encoded path in the `href` if the
filename has spaces or parens). Otherwise the mocks are independent; adding one does not
affect the others, and there is no shared layout or asset pipeline.

## Workflow

There are **no build, lint, or test commands** — these are static files served verbatim.

To publish or update a mock:
1. Add or replace the `.html` file at the repo root.
2. Commit and push to `main`.
3. GitHub Pages serves it from `main` (configure Pages → Deploy from branch → `main` /
   root if not already enabled). The published URL is
   `https://niallfogarty.github.io/invrt-share/<filename>`.

### Filenames and shareable links

GitHub Pages URLs must be percent-encoded. `AI Agent Console (Standalone).html` becomes
`AI%20Agent%20Console%20(Standalone).html` in a link. Spaces and parentheses in filenames
are a recurring friction point when sending links — prefer hyphenated, lowercase names
(like `dashboard-overhaul-demo.html`) for new files to keep URLs clean.

When the task is "share file X with Paul," the deliverable is the encoded Pages URL, not
the file itself.
