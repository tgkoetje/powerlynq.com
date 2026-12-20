# powerlynq.com

Static website for **Powerlynq LLC**, North Bend, Washington.

## Pages

- **Home (`/`)** — minimal static homepage for Powerlynq LLC: technical sales representation, strategic sourcing, and business services. The footer links to "Other ventures" (`/atelier/`).
- **Kalos Atelier (`/atelier/`)** — founding-stage page for Kalos Atelier, an art-materials venture working with makers in Eastern Europe and the Middle East. Manufacturer contact is by email only (`engage@powerlynq.com`).

## Hosting

- Static files served by **GitHub Pages** from the `main` branch (root). A push or merge to `main` publishes the site.
- Custom domain `powerlynq.com` is set by the `CNAME` file; DNS is at Namecheap and points directly to GitHub Pages (`www` is a CNAME to `tgkoetje.github.io`). HTTPS is enforced.
- Work in progress lives on draft branches and draft pull requests and is not published until merged to `main`. See `DEPLOY.md` for the original setup notes.
- Analytics: Google Analytics 4 via `analytics-config.js` and `analytics.js`.

## Legacy URLs

Older pages remain in the repository and stay live by direct link only. They are not linked from the homepage and are not listed in `sitemap.xml`:

- `/analyzer/`
- `/line-card-index.html`
- `/method.html`
- `/disclaimer.html`
