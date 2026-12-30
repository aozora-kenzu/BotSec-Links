# Changelog

## [Unreleased]

### Added
- Donate link button (Sociabuzz) after the six existing links.
- KryonWeb Browser link button (kryonweb.akzhub.dev) with the real
  KryonWeb logo, before the Donate link.

### Changed
- Custom domain moved from akzteam.com to akzhub.dev (CNAME file,
  canonical and Open Graph metadata updated).

## [1.1.0] - 2026-12-23

### Changed
- Custom domain live at akzteam.com (CNAME file added; canonical and
  Open Graph metadata point to https://akzteam.com/).
- Header now mirrors the GitHub profile: profile photo with circular
  ring, tagline, botsec.dev + Kolaka chips, tech badges, and an intro
  covering portable apps, websites, and APIs (no view counters).
- botsec.dev link relabeled from "Website" to "BotSec API".

## [1.0.0] - 2026-12-23

### Added
- Static link-in-bio page for Aozora Kenzu (AKZ Team): logo, name, bio,
  and six link buttons (Download Apps, GitHub, Website, Temp Mail,
  My IP, Cronjob) with Hugeicons Stroke Rounded icons.
- GitHub Dark theme with IoskeleyMono, mobile-first centered column,
  hover states, and a gentle staggered entrance animation
  (disabled under `prefers-reduced-motion`).
- SEO/meta: title, description, canonical, Open Graph and Twitter cards.
- Relative asset paths and no `CNAME`, ready for staging on
  aozora-kenzu.github.io/BotSec-Links/ before the custom domain
  links.botsec.dev is wired up.
