# Classic Solution — website

Static website for Classic Solution (home and property inspection, Rajkot, Gujarat).

- `index.html` — the whole site (pages are switched with `#` links, no build step)
- `img/` — logo and the rendered damp / thermal / repaired wall frames used in the scroll story
- `vercel.json` — Vercel settings (clean URLs, long caching for images)

## Deploy on Vercel
Import this repository in Vercel → Framework Preset **Other** → no build command → Deploy.

## Run locally
Open `index.html` in a browser, or run `npx serve .` in this folder.
