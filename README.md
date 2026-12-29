# BotSec-Links

A self-hosted link-in-bio page for Aozora Kenzu (AKZ Team), in the style of
Linktree but fully owned: one static page, no third-party branding, no
tracking. Dark GitHub-style theme, IoskeleyMono typeface, Hugeicons
Stroke Rounded icons.

## Links

1. Download Apps — https://apps.botsec.dev
2. GitHub — https://github.com/aozora-kenzu
3. Website — https://botsec.dev
4. Temp Mail — https://temp.botsec.dev
5. My IP — https://myip.botsec.dev
6. Cronjob — https://cronjob.botsec.dev
7. Donate — https://sociabuzz.com/akz_team/tribe

To edit the list, change the `<a class="link-btn">` blocks in `index.html`
and push; GitHub Pages redeploys automatically.

## Deploy (staging on the github.io subdomain)

The site files live in the repository root, so GitHub Pages can serve them
directly from the branch — no build step and no workflow needed.

1. Create a new **public** repository named `BotSec-Links` (no bundled README).
2. Extract the staging zip, then from that folder:

   ```sh
   git init
   git add .
   git commit -m "Static link-in-bio page"
   git branch -M main
   git remote add origin https://github.com/aozora-kenzu/BotSec-Links.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages** and set
   **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute the page is live at
   https://aozora-kenzu.github.io/BotSec-Links/

All asset paths are relative, so the page works both under the
`/BotSec-Links/` subpath and at a domain root.

## Custom domain

The production domain is **akzhub.dev** (moved from akzteam.com on
2026-12-30). The `CNAME` file in the repository root contains
`akzhub.dev`, Cloudflare holds four apex A records pointing at the
GitHub Pages IPs plus a `www` CNAME to `aozora-kenzu.github.io`, all
**DNS only** (grey cloud) so GitHub can issue the HTTPS certificate,
and **Settings → Pages → Custom domain** is set to `akzhub.dev` with
**Enforce HTTPS** on.

The canonical and Open Graph URLs in `index.html` point at
`https://akzhub.dev/`.

## Structure

- `index.html` — the page (profile, six link buttons, footer)
- `style.css` — GitHub Dark theme, IoskeleyMono, entrance animation
- `logo.png`, `favicon.ico` — AKZ Team logo and favicon
- `fonts/` — IoskeleyMono Regular and Bold
