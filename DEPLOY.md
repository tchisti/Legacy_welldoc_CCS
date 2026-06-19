# Deploy the verification app (private) — ~2 minutes

This folder is a complete static site. Only `index.html` + `vercel.json` ship.
The app is 100% client-side — well data loaded in the browser is never uploaded.

## Option A — Vercel CLI (fastest)
1. Install once:   `npm i -g vercel`
2. From THIS folder:   `vercel deploy --prod`
   - First run prompts `vercel login` (email or GitHub) and project setup — accept defaults
     (Framework: Other; it auto-detects a static site; no build command).
3. Make it private:  Vercel Dashboard -> your Project -> Settings -> Deployment Protection
   - "Vercel Authentication" = restrict to your Vercel team (free)
   - "Password Protection" = shared password (Pro plan)
   Until you enable one of these, the URL is non-guessable but technically reachable.

## Option B — Git integration
1. Push this folder to a (private) GitHub repo.
2. vercel.com -> Add New -> Project -> Import the repo -> Deploy.
3. Enable Deployment Protection as above.

## GitHub Pages (note)
Works too, but Pages is PUBLIC on free GitHub. Use Vercel protection (or GitHub Enterprise) if this must stay internal.

## Don't change
- Keep the jsPDF-AutoTable CDN pinned at 3.8.2 (v5 changed the API and breaks PDF export).
