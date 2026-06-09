# Ki Landscapes

A pure-visual, self-contained generative landscape piece — the Ki brand-world, auto-rolling. No audio, no
build step, no dependencies. Calm cream sky, painterly razor-grain ridges in the five Ki biome worlds; the
terrain morphs through smooth → rolling → peaks → valleys → dunes on a slow, music-like intensity that rotates
on its own, and the worlds auto-rotate through it.

## Files
- **`index.html`** — the site (this is the GitHub Pages root).
- **`ki_landscape_visualizer.html`** — the editable Landscape Visualizer tool. The button in the top-right of
  the main page opens it (relative link, so it works both locally and on Pages).
- `README.md`, `.gitignore`.

## Controls
- **World pucks** — click to jump; they also **auto-rotate** (~20s).
- **Atmos** — atmospheric haze / misty depth. **Speed** — scroll pace.
- **⏸ / ▶** — pause/play motion. **⤓** — save the frame as PNG. **⛶** — fullscreen.
- **Landscape Visualizer ↗** (top-right) — opens the tool.

Respects `prefers-reduced-motion`.

## Publish on GitHub Pages
Run these from a terminal **on your Mac** (it has your SSH key — the assistant's sandbox does not, and the
synced folder can't host a working `.git`):

```bash
cd "/Users/juliacompton/Documents/Claude/Projects/Ki Brand/03_Visualizers/Ki-Landscapes"
rm -rf .git                       # clear the half-initialised .git left by the sandbox
git init
git add index.html ki_landscape_visualizer.html README.md .gitignore
git commit -m "Ki Landscapes — pure-visual generative landscape + visualizer"
git branch -M main
git remote add origin git@github.com:jalulia/Ki-Landscapes.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.**
Live at **https://jalulia.github.io/Ki-Landscapes/** in a minute or two; the tool at
`…/Ki-Landscapes/ki_landscape_visualizer.html`.

> If you later edit the visualizer tool in `Landscape Visualizer/`, re-copy it in here and re-push to update
> the hosted copy. The button links to this folder's copy, not your live working file.
