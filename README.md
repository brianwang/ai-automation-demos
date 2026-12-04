# AI Automation Demos — GitHub Pages

A static page with the two demo videos, ready to publish.

## Deploy (public repo is required for free Pages)

1. Create a public repo, e.g. `ai-automation-demos`.
2. Copy this folder's contents to the repo root and push:

```bash
cd demo-site
git init
git add .
git commit -m "Add AI automation demos"
git branch -M main
git remote add origin https://github.com/brianwang/ai-automation-demos.git
git push -u origin main
```

3. GitHub → **Settings → Pages** → Source: **Deploy from a branch** → `main` / `/ (root)` → Save.
4. Wait ~1 minute. URL: `https://brianwang.github.io/ai-automation-demos/`

## Important

- Use the **Pages URL**, not `raw.githubusercontent.com`. Raw links often download instead of play.
- Free Pages requires a **public** repo. If you want the video unlisted, use YouTube unlisted for
  proposals and keep the repo private.
- GitHub is fine for a few MB of demo video. Do not use it as a high-traffic CDN.

## Files

- `index.html`
- `videos/lead-engine.mp4` (~0.9 MB)
- `videos/inbox-triage.mp4` (~1.0 MB)
- `videos/lead-poster.png`, `videos/triage-poster.png`
- `.nojekyll` — tells Pages not to run Jekyll

## Using it in Upwork proposals

Put the Pages URL in `[DEMO_LOOM_1]` / `[DEMO_LOOM_2]` if you prefer not to use Loom.
For the best conversion, use a Loom or unlisted YouTube link in proposals and keep the GitHub
Pages page as the portfolio link.
