# VHDL Bench Studio

Write VHDL, press run, and see the waveform, schematic and state diagram. It runs fully in your browser. Nothing to install.

## What is in this folder

| File | What it is |
|------|-----------|
| `index.html` | The front page. A 3D animated preview and the list of features. |
| `app.html` | The simulator itself. The "Start Simulation" buttons open this. |
| `LICENSE` | MIT licence. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

No build step. No server code. Just static files.

## Deploy (pick one)

**GitHub Pages**
1. Create a new repo and upload all files in this folder to the root.
2. Go to Settings > Pages. Set the source to the `main` branch and `/ (root)`.
3. Your site will be at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

**Netlify / Vercel / Cloudflare Pages**
Drag the folder in, or connect the repo. Leave the build command empty and set the output folder to the root.

## Before you publish

Open `index.html` and replace `YOUR-USERNAME` with your real GitHub name in the GitHub links. (Search for `YOUR-USERNAME`.)

## Notes

- The preview is plain HTML, CSS and JavaScript. It needs no outside library. Only the fonts come from Google Fonts, and the page falls back to system fonts if they are blocked.
- The simulator saves your files, circuit, layout and last view in your own browser (localStorage). Nothing is sent anywhere.
- Saved files: VHDL as `.vhd` / `.vhdl` (UTF-8), circuits as `.gates.json`, drawings as `.svg` and `.png`, full backup as `vhdl-workspace.json`.

## Licence

MIT. Made by Genesis.
