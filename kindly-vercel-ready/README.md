# Kindly — Vercel-ready demo

This folder is the standalone Kindly demo exported from Claude and packaged
for static hosting on Vercel.

## Files

- `index.html` — Kindly application
- `kindly.css` — application styles
- `support.js` — Claude/DC runtime used by the exported application
- `vercel.json` — minimal Vercel static-site configuration

## Deploy with GitHub + Vercel

1. Create a new GitHub repository.
2. Upload **the contents of this folder** to the repository root.
3. In Vercel, choose **Add New → Project** and import that repository.
4. Framework Preset: **Other**
5. Build Command: leave blank
6. Output Directory: leave blank
7. Deploy.

## Local test

Because `support.js` fetches the current page at runtime, test with a local
HTTP server rather than double-clicking `index.html`.

For example:

    python -m http.server 8000

Then open:

    http://localhost:8000

## Note

`support.js` loads React/ReactDOM from unpkg.com at runtime, so the deployed
demo requires internet access in the browser.
