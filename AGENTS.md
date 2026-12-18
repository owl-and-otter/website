# AGENTS.md

Guidance for coding agents working in this repository.

## Project

Website of Owl & Otter Consulting GmbH, a static Hugo site deployed to GitHub Pages at
<https://owl-and-otter.de>. It currently consists of a launch announcement (January 1, 2027),
an imprint and a privacy policy, in German (default, served at `/`) and English (at `/en/`).

## Tooling

- Hugo is pinned via devbox (`devbox.json`, `devbox.lock`). Always run Hugo through devbox,
  never a globally installed binary:
  - `devbox run dev`: local server at http://localhost:1313
  - `devbox run build`: production build into `public/`
  - `devbox run -- hugo <args>`: anything else
- No Node.js, npm or other package managers. Do not add a build toolchain or a theme without
  asking first.
- Deployment runs in `.github/workflows/deploy.yml` on every push to `main`.

## Layout

- `content/`: Markdown pages, one file per language with a language suffix (`_index.de.md`,
  `_index.en.md`, ...). `_index` is the home page; every other file becomes `/<name>/` (German)
  or `/en/<name>/` (English). Translations with different file names (`impressum.de.md` /
  `imprint.en.md`) are linked by the same `translationKey` in their front matter.
- `i18n/`: UI strings per language (`de.toml`, `en.toml`).
- Footer links are menus per language in `hugo.toml` (`languages.<lang>.menus.footer`).
- `layouts/`: templates using Hugo's current template system (`baseof.html`, `home.html`,
  `page.html`). Do not reintroduce `layouts/_default/`.
- `assets/css/main.css`: the single stylesheet, minified and fingerprinted at build time.
- `static/`: served as-is. Do not add a `CNAME` file: with Actions-based deployment GitHub ignores
  it. The custom domain lives in the Pages settings, managed in the separate infrastructure
  repository.
- `public/` is build output and is git-ignored.

## Conventions

- Site content exists in German and English; every page needs both versions, kept in sync.
  Everything else is in English: code comments, README, commit messages.
- Keep the site free of cookies, tracking, analytics and third-party resources (fonts, CDNs,
  embeds). The privacy policy states this; any change here requires updating it.
- Legal pages (`impressum.de.md` / `imprint.en.md`, `datenschutz.de.md` / `privacy.en.md`)
  contain placeholders marked with
  `<span class="placeholder">`. Never invent company details (address, register number, VAT ID,
  names, email addresses); leave the placeholder and say what is missing.
- Do not record DNS or domain registrar configuration in this repository.

## Before finishing a change

1. `devbox run build` completes without errors or warnings (Hugo deprecation warnings count).
2. Check the affected pages in `public/` or with `devbox run dev`.
