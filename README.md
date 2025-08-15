# 5WhyPro — Self-Healing Build (fixes `pages` file issue)

This package includes a prebuild script that *guarantees* a real `pages/` directory:
- If a **file** named `pages` exists, it is renamed to `pages_file_backup`.
- A proper `pages/` folder is created and populated from `./payload/pages` **before** `next build` runs.

## Deploy
1) Upload all files at the repo root (do **not** nest in another folder).
2) Vercel → New Project → import → Build: `next build` (auto).
3) Optional: set `NEXT_PUBLIC_COMPANY_NAME` for the footer.

## Pages
- `/` (landing), `/problem-statement`, `/summary`, `/diagnostics`, `/api/health`
