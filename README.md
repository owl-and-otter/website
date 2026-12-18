# Owl & Otter Consulting GmbH – Website

Static website built with [Hugo](https://gohugo.io) and served via GitHub Pages at
<https://owl-and-otter.de>. The Hugo version is pinned with [devbox](https://www.jetify.com/devbox)
in `devbox.json` and is used both locally and in the deploy workflow.

## Local development

```sh
devbox run dev     # http://localhost:1313
devbox run build   # output in public/
```

To upgrade Hugo: `devbox add hugo@<version>`, then commit `devbox.json` and `devbox.lock`.

## Structure

- `content/`: page content as Markdown, one file per language (`*.de.md` served at `/`,
  `*.en.md` at `/en/`; `_index` is the home page)
- `i18n/`: UI strings per language
- `layouts/`: templates (`baseof.html`, `home.html`, `page.html`)
- `assets/css/main.css`: stylesheet
- `static/`: copied to the site as-is (favicon)

## Deployment

Every push to `main` builds and publishes the site via `.github/workflows/deploy.yml`.
The workflow sets the base URL from the GitHub Pages configuration at build time.

## Domain

The custom domain is configured in the GitHub Pages settings of this repository, which are
managed in the separate infrastructure repository. A `CNAME` file is not needed: GitHub ignores
it when Pages is deployed with GitHub Actions.

`baseURL` in `hugo.toml` should match the domain; it is used for local builds.

## Open items

- After registration: remove "i. G." and add the HRB number in the imprint and privacy policy (both languages); add the VAT ID once issued
- Have the privacy policy reviewed by a legal professional
