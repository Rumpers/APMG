# TylerYacht landing sites

Marketing landing pages for companies using the TylerYacht service. Each company gets a
one-page site whose **Login** button sends users into the TylerYacht app.

This repo is intentionally **separate from the app** (`Rumpers/TylerYachtAI`): the sites and
the app have different tech, lifecycles, and deploy targets. Edit sites here without touching
the app, and vice-versa.

## Layout

```
_template/   Reusable landing-page template (branding as variables). Build once, reuse per company.
apmg/        Anchor Point Marine Group — the first implementation (currently a Squarespace export).
<company>/   Each additional company = its own folder.
```

## Adding a company

1. Copy `_template/` to `<company>/`.
2. Swap branding: name, logo, colors, photos, contact info.
3. Set the **Login** link to the app login URL (see note below).
4. Deploy that folder to the company's domain.

## The Login link (multi-tenant note)

Every site's Login button points at the TylerYacht app login. Today APMG uses:

```
https://tyler-yacht-ai.replit.app/login
```

For multiple companies you will likely want the app to know **which** company is signing in —
e.g. `.../login?company=apmg` or a per-company subdomain. Decide the scheme before the second
site ships, then set each company's Login URL accordingly.

## Per-site deploy notes

- **apmg/** — this is a Squarespace HTTrack export (machine-generated, ~19 MB, JS-dependent).
  It renders as static files. The publish/root directory is `apmg/`; the landing page lives at
  `apmg/www.anchorpointmarinegroup.com/index.html` (its assets are referenced one level up as
  `../assets...`). Point the host at `apmg/` and add a rewrite from `/` to the page, or flatten
  the structure when the clean template is built. See `apmg/README.md`.

## Status / next step

`apmg/` is the working first cut. The Squarespace export is a poor base to template from (it
fights you — dead JS, giant asset tree). Before company #2, build a clean hand-authored
`_template/` where name/logo/colors/photos/Login-URL are real variables.
