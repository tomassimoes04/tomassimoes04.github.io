# Personal page — Tomás Simões

A single static `index.html`. No build step, no dependencies.

## Edit
Open `index.html` in any editor.
- **Text & projects:** edit the HTML directly (each project is one `<li>`).
- **Link colors:** change `--link` / `--link-visited` at the top of the `<style>` block.
- **Email / social:** update the `mailto:` link and the GitHub / LinkedIn `href`s in the Contact section.

## Preview locally
Just double-click `index.html`, or serve the folder:
```
python3 -m http.server
```
then open http://localhost:8000

## Deploy (pick one)
- **GitHub Pages:** push this folder to a repo, then Settings → Pages → deploy from the `main` branch (root). Done.
- **Netlify / Vercel / Cloudflare Pages:** drag-and-drop the folder, or connect the repo. No build command needed; publish directory is the root.
