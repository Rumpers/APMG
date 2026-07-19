# _template — reusable landing page (to be built)

Placeholder. This will become the clean, hand-authored landing-page template that every
company site is stamped from.

Goal: a small, self-contained static page (no Squarespace dependency) where these are
variables, not hard-coded:

- Company name + logo
- Color palette / fonts
- Hero copy + photos
- Services section (title, blurb, image per service)
- Boat Types section
- Contact info (address, email, map)
- **Login URL** (the per-company link into the TylerYacht app — see repo README)

Nav behavior to preserve from the APMG first cut:

- **Home** → scroll to top
- **Services** → scroll to the service pictures
- **Boat Types** → scroll to the Boat Types section
- **Login** → the app login URL (new tab or same tab, TBD)
- **Contact Us** → scroll to the bottom
- Single page only; smooth scroll with sticky-header offset.

Until this exists, `apmg/` is the reference implementation.
