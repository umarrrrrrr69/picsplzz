# Umar & Alisha — Cat Story

A tiny click-through story built with plain HTML/CSS/JS (no build step, no dependencies).

## Run it locally in VS Code

1. Open this folder in VS Code: `File → Open Folder...` → select `cat-story`.
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`), if you don't already have it.
3. Right-click `index.html` in the file explorer → **Open with Live Server**.
   - This opens the page at something like `http://127.0.0.1:5500/index.html` and auto-reloads whenever you save.
4. (Alternative, no extension needed) Just double-click `index.html` in your file explorer — it'll open directly in your browser. Live Server is only needed for auto-reload while editing.

## Push it to GitHub

From VS Code's built-in terminal (`` Ctrl+` ``), inside the `cat-story` folder:

```bash
git init
git add .
git commit -m "Initial commit: cat story"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

Replace `<your-username>/<your-repo-name>` with your actual GitHub repo (create an empty repo on github.com first, without a README, so there's no merge conflict).

VS Code also has this built in without the terminal: **Source Control panel** (`Ctrl+Shift+G`) → `Initialize Repository` → stage/commit → click **Publish Branch** and pick GitHub. It'll create the repo for you if it doesn't exist yet.

## Host it live for free (GitHub Pages)

1. On GitHub, go to your repo → **Settings → Pages**.
2. Under "Build and deployment", set **Source** to `Deploy from a branch`.
3. Branch: `main`, folder: `/ (root)` → **Save**.
4. Wait ~1 minute, then your story is live at:
   `https://<your-username>.github.io/<your-repo-name>/`

Every time you `git push` after that, the live site updates automatically in a minute or two.

## Editing the story

Everything lives in `index.html`:

- **Dialogue script** — search for `const script = [` near the bottom. Each line is one tap/beat: `speaker`, `text`, and an `action` that triggers an animation.
- **Colors** — top of the `<style>` block, under `:root`, edit `--umar-main` / `--alisha-main` etc.
- **Sprites** — currently drawn with CSS shapes (`.body`, `.head`, `.ear`, etc.) so no image files are needed. To swap in real sprite art later, replace those divs with a single `<img>` per cat and point `runAction()` at different image frames per story beat.
