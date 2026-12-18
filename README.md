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

- `content/`: page content as Markdown (`_index.md` is the home page)
- `layouts/`: templates (`baseof.html`, `home.html`, `page.html`)
- `assets/css/main.css`: stylesheet
- `static/`: copied to the site as-is (`CNAME`, favicon)

## Deployment

Every push to `main` builds and publishes the site via `.github/workflows/deploy.yml`.
One-time setup in the repository settings: **Settings → Pages → Source: GitHub Actions**.

## Domain

The domain appears in two places, which must match:

- `static/CNAME`
- `baseURL` in `hugo.toml`

## Open items

- Replace the highlighted placeholders in the imprint and privacy policy, and the contact email in `hugo.toml`
- Have the privacy policy reviewed by a legal professional
