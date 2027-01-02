# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with content in this repository.

## Project Overview

The wiki and developer documentation for Betaflight, published at https://betaflight.com/docs. The website itself is built from a separate private repository that includes this one as a git submodule, so this repository cannot build the site on its own.

Requires Node.js ≥ 20.10.

## Commands

```bash
npm ci                 # Install the check dependencies
npm run check          # Title case, file names, internal links and signal flow diagram
npm run signal-flow    # Validate and re-render the signal flow diagram SVGs
npm run pg-msp -- --firmware-path <path-to-betaflight-repo>   # Regenerate the PG and MSP reference pages
```

## Layout

- `docs/wiki/` — end-user guides and wiki content
- `docs/development/` — contributor docs for the firmware and, in `app/`, for the Betaflight App; exempt from the file name checker
- `docs/manufacturer/` — hardware policy, design guidelines, connector standard and board config submission
- `docs/static/` — images and downloads served from the site root, so `docs/static/img/x.png` is linked as `/img/x.png`
- `tools/` — checks and generators for the docs

`.github/workflows/preview.yml` requests a site preview for each pull request push by someone with write access to their own pull request, or when one of them adds the `Preview` label (removed again once used). It runs from master via `workflow_run` after `preview-request.yml`, which runs on the pull request with no secrets and is not trusted. It needs the `PREVIEW_APP_CLIENT_ID` and `PREVIEW_SITE_REPO` variables and the `PREVIEW_APP_KEY` secret.

Sidebars are auto-generated from the folder structure (`_category_.json` sets category labels and order).

## Conventions

- H1 headers (`# Title`) in `.md` and `.mdx` files under `docs/` must be Title Case
- New doc files outside `docs/development` and `docs/wiki` must use only alphanumeric characters, hyphens, underscores, and dots in filenames
- Mermaid diagrams are supported; math via KaTeX
- `@mentions` link to GitHub profiles automatically
- MDX pages can import website components through `@site/src/components/...` (for example `SpecGrid` on board pages); these resolve only in the website build
- Docs misplaced in `docs/development/` for user audiences belong in `docs/wiki/guides/current/`
- Static downloadable files (PDFs, ZIPs) belong in `docs/static/resources/`
- `docs/development/assets/` contains dev-only subdirs (`building-in-eclipse/`, `eclipse-gdb-debugging/`, `hardware/`) used by remaining dev docs — do not move those
- Always use `git mv` when moving files, so git records a rename
- `.md` extension in links (e.g. `[foo](/docs/bar.md#anchor)`) causes broken link errors — use extensionless paths
