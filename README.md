# Owl & Otter Consulting GmbH – Website

Statische Website, gebaut mit [Hugo](https://gohugo.io) und über GitHub Pages ausgeliefert.
Die Hugo-Version ist über [devbox](https://www.jetify.com/devbox) in `devbox.json` festgelegt
und gilt lokal wie im Deploy-Workflow.

## Lokal entwickeln

```sh
devbox run dev     # http://localhost:1313
devbox run build   # Ausgabe in public/
```

Hugo aktualisieren: `devbox add hugo@<version>`. Danach `devbox.json` und `devbox.lock` committen.

## Struktur

- `content/`: Seiteninhalte als Markdown (`_index.md` = Startseite)
- `layouts/`: Templates (`baseof.html`, `home.html`, `page.html`)
- `assets/css/main.css`: Stylesheet
- `static/`: wird unverändert ausgeliefert (`CNAME`, Favicon)

## Deployment

Jeder Push auf `main` baut die Seite über `.github/workflows/deploy.yml` und veröffentlicht sie.
Einmalig in den Repo-Einstellungen: **Settings → Pages → Source: GitHub Actions**.

## Domain

Die Website läuft unter `owl-and-otter.de`. Die Domain steht an zwei Stellen, die übereinstimmen müssen:

- `static/CNAME`
- `baseURL` in `hugo.toml`

DNS-Einträge beim Domain-Anbieter:

| Name  | Typ   | Wert |
|-------|-------|------|
| `@`   | A     | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| `@`   | AAAA  | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| `www` | CNAME | `owl-and-otter.github.io` |

GitHub leitet `www.owl-and-otter.de` dann automatisch auf `owl-and-otter.de` um.
Danach unter Settings → Pages „Enforce HTTPS“ aktivieren. Empfohlen: die Domain in den
Organisations-Einstellungen unter „Verified domains“ verifizieren, damit sie niemand anderes
auf GitHub Pages beanspruchen kann.

## Offene Punkte

- Platzhalter (hervorgehoben) in Impressum und Datenschutz ersetzen, Kontakt-E-Mail in `hugo.toml`
- Datenschutzerklärung rechtlich prüfen lassen
