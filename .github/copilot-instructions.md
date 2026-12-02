# Copilot Instructions for this repository

## Project snapshot

This repository is a small static website for Twin Cities Animal Rescue. The site is built as plain HTML pages with shared branding and media assets, not a framework-based app.

Relevant top-level files:
- `index.html` — landing page / home
- `about.html` — story and media content
- `services.html` — adoption / fostering / volunteer services
- `contact.html` — volunteer/foster contact form and operating information
- `media/` — logos, photos, audio, and video assets

## Build, test, and lint commands

There is no package manifest, build toolchain, lint config, or automated test suite configured in this repository.

Preview locally with a static server:

```bash
cd /workspaces/codespaces-blank
python3 -m http.server 8000
```

Then open:
- `http://localhost:8000/`
- or directly open a page such as `http://localhost:8000/about.html`

Validation is currently manual: load the page(s) in a browser and verify that internal links, media assets, and the form still render correctly. There are no single-test or full-suite commands to run.

## High-level architecture

The site is organized as a set of standalone HTML pages that share the same overall structure and navigation pattern:

- Each page has its own `<!DOCTYPE html>`, `<head>`, and `<body>`.
- Navigation is repeated across pages and links between `index.html`, `about.html`, `services.html`, and `contact.html`.
- Media files live in `media/` and are referenced with relative paths such as `media/rescue-logo_c.png`.
- There is no CSS framework or JavaScript bundler; content is authored directly in HTML.
- The contact page includes a form with a placeholder `action="/test"` submission target, but there is no backend or server-side logic in this repository.

## Project conventions

Follow the existing patterns already used in the codebase:

- Keep page structure consistent with the current HTML pattern: header, main content, and footer with the same navigation links.
- Use relative paths for assets and page links so the site works when served directly from the repo root.
- Preserve the existing branding and naming conventions (`Twin Cities Animal Rescue`, logo, and page titles).
- Keep accessibility basics in place when editing markup, including `alt` text, `label`/`for` associations, and `aria-label` on navigation.
- When adding new content or assets, place them alongside the current pattern: static files in the repo root or `media/`, not in a framework-specific build output directory.

## Editing guidance

When making changes:

- Prefer small, page-local HTML edits over introducing a build system or framework.
- If you add a new page, mirror the same navigation/footer structure used elsewhere.
- If you add new media, keep it under `media/` and reference it with a relative path.
- Do not assume a backend or JS runtime exists; anything new should remain static and browser-rendered unless the project expands intentionally.
