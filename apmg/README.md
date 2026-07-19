# apmg — Anchor Point Marine Group landing page

First implementation. Single-page marketing site with a **Login** button into the TylerYacht
app. Originally a Squarespace site; this is an HTTrack static export, then modified.

## What was changed from the original export

Nav (all three renderings — desktop, mobile header, mobile menu):

- **Home** → scrolls to top (`#header`)
- **Services** (was "Request Service") → scrolls to the service pictures
- **Boat Types** (was "Vendors & Crew") → scrolls to the Boat Types section
- **Login** → `https://tyler-yacht-ai.replit.app/login` (de-wired from Squarespace accounts;
  label forced to "Login" and forced visible, since the dead Squarespace JS otherwise left it
  invisible)
- **Contact Us** → scrolls to the bottom of the page

Also: logo scrolls to top; smooth-scrolling with sticky-header offset added; footer
"Work / Schedule Now / Contact Us" links removed; all sub-pages deleted (request-service,
vendors-crew, services, contact, cart). All overrides live in a single `<style>` block near
the top of the page (search `apmg-landing-overrides`).

## Deploying

- Publish/root directory: **this folder (`apmg/`)**.
- Landing page: `www.anchorpointmarinegroup.com/index.html` (its assets are referenced as
  `../assets...`, one level up, so they must be served from the `apmg/` root).
- Add a host rewrite from `/` to that page for a clean root URL, or flatten the structure.

## Caveats

- Machine-generated Squarespace markup (~19 MB, heavily JS-dependent). It renders as static
  files but has benign console errors from missing Squarespace JS chunks (gallery, lightbox,
  floating cart). Images below the fold lazy-load.
- Not a good base to template from — see the repo README; a clean `_template/` should replace
  this approach before rolling out more companies.
