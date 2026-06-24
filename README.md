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
Pushing to `main` triggers `.github/workflows/deploy.yml`, which uploads the static
files to a public Supabase Storage bucket named `toolkit`. See the workflow file for
the required repo secret/variable and the one-time public-bucket setup.
