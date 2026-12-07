# Terminal Portfolio — Chukwudumebi Onwusah

A playable, terminal-style developer portfolio with a level-up screen look and a light VHS filter.
Plain HTML, CSS and JavaScript; no build step.

## Structure
- `public/index.html` — the whole site
- `vercel.json` — Vercel config (serves `public/`)
- `firebase.json` — Firebase Hosting config (serves `public/`)

## Run locally
Open `public/index.html` in a browser, or run `npx serve public`.

## Editing content
All content lives near the top of the `<script>` in `public/index.html`:
- `ME` — name, role, email, GitHub, LinkedIn
- `S.about`, `S.projects`, `S.industries`, `S.skills`, `S.experience`, `S.contact`
- Project live links: set `u:"https://..."` on each project
- Donation link: set `const DONATE="https://..."`

## Deploy
**Vercel:** import this repo at vercel.com/new — Framework preset "Other", no build command. Every push to `main` redeploys.

**Firebase:**
```
npm i -g firebase-tools
firebase login
firebase init hosting   # pick your project, keep public = "public", say No to overwriting index.html
firebase deploy
```

## Controls
A / D or ← → switch screens · ↑ ↓ pick items · 1–7 jump · Terminal: `help`, `play`, and a few secrets.
