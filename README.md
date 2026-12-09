# Sunny Kumar — Personal Portfolio

Single-page personal portfolio website. Dark theme with purple accent.
Built with plain HTML, CSS and vanilla JavaScript — no frameworks, no build step.

**Live on GitHub Pages:** `https://<your-username>.github.io/portfolio/` (after deployment below)

## Files

| File | Purpose |
|---|---|
| `index.html` | Page structure and content |
| `style.css` | Dark theme, purple accent, responsive layout |
| `script.js` | Hamburger menu, smooth scroll, active nav, fade-in animations |

## Deploy to GitHub Pages (step by step)

1. Create a new repository on GitHub, e.g. named `portfolio` (keep it **Public**).
2. Put these 4 files (`index.html`, `style.css`, `script.js`, `README.md`) at the **root** of the repo — no subfolders.
3. Push the files:

   ```bash
   git init
   git add .
   git commit -m "Add portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio.git
   git push -u origin main
   ```

   (Or simply upload the files via the GitHub web UI: *Add file → Upload files → Commit*.)

4. In the repo: **Settings → Pages** → under *Build and deployment*:
   - Source: **Deploy from a branch**
   - Branch: `main` / folder: `/(root)` → **Save**
5. Wait 1–2 minutes, refresh the Pages screen — your live URL appears at the top.

## Updating later

- **Project links:** in `index.html`, search for `class="project-link"` and replace `href="#"` with your real project URLs (GitHub repos, LinkedIn demo video, etc.).
- **Add GitHub icon to Contact:** copy one `contact-card` block in `#contact`, change the `href` to your GitHub profile and swap the SVG for a GitHub icon.
- **Content edits:** all text is plain HTML in `index.html` — no code changes needed.

---

© 2026 Sunny Kumar — *Data by passion, Anchor by stage.*
