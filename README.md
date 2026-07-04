# 🐦 Flappy Bird

A fun, lightweight clone of Flappy Bird built with plain HTML5 Canvas and JavaScript — no dependencies, no build step, just one file.

Play it by opening `index.html` in any browser, or host it for free with GitHub Pages (instructions below).

## How to play

- **Click, tap, or press Space** to flap and stay airborne.
- Avoid hitting the pipes or the ground.
- Each pipe you pass gives you 1 point.
- Your best score is saved automatically in your browser.

## Running locally

Just open `index.html` in your browser. That's it — no installation needed.

## Putting it on GitHub

```bash
# 1. Create a new repo on GitHub (via the website), then locally:
git init
git add .
git commit -m "Add Flappy Bird game"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

## Hosting it live with GitHub Pages (free)

1. Push the code to GitHub (see above).
2. On GitHub, go to your repo → **Settings** → **Pages**.
3. Under "Build and deployment", set **Source** to `Deploy from a branch`.
4. Choose the `main` branch and `/ (root)` folder, then click **Save**.
5. After a minute or two, your game will be live at:
   `https://<your-username>.github.io/<your-repo-name>/`

## Customizing

Everything lives in `index.html` — game logic, styling, and rendering are all in one file to keep it simple to read and tweak. A few easy things to try:

- Change `GRAVITY` or `FLAP` to make the bird feel floatier or snappier.
- Adjust `PIPE_GAP` and `PIPE_SPEED` for an easier or harder game.
- Swap the colors in `drawBird()` and the background gradient for a different look.

Have fun! 🎮
