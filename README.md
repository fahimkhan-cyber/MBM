# Milk by Mom — Freedom Toolkit™

A private, customer-only digital hub that helps moms plan, protect, and confidently
use their breast milk. Built module by module as self-contained, mobile-first pages.

## Structure
- `index.html` — the Toolkit hub (module selection)
- `module-1-build-my-reserve/` — Module 1: Build My Reserve™
- `module-2-protect-my-stash/` — Module 2: Protect My Stash™
- `assets/fonts/` — brand web fonts (Thrift, Gotham Medium)

## Local preview
```bash
node serve.js   # serves the hub at http://localhost:4178
```

## Deployment
Hosted on **GitHub Pages** (deploy from the `main` branch, root folder). Every push to
`main` republishes the site. Pages renders the HTML directly and resolves directory
`index.html`, so all module links work.

> Note: Supabase Storage was evaluated but cannot host this — its public endpoint serves
> `.html` as `text/plain`, so pages show raw source instead of rendering. Supabase is a
> good fit later for the **backend** (customer auth + saving plans/estimates).
