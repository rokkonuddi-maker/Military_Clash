# Military Clash — upgraded static website

A responsive, no-build HTML/CSS/JavaScript project designed for GitHub Pages.

## Files
- `index.html` — page structure, SEO metadata and structured data
- `style.css` — responsive dark intelligence theme
- `script.js` — search, country directory, comparison and equipment filters
- `data/countries.json` — editable country records
- `data/equipment.json` — equipment catalogue
- `assets/favicon.svg` — site icon

## Important data policy
The original site contained several numeric military figures with mixed or indirect citations. This upgrade does **not** carry those numbers forward as verified facts. Numeric fields are blank until a specific source, reporting year and definition have been checked. Do not fill figures from social posts or unsourced rankings.

For every numeric field, add an object like:
```json
"activePersonnel": {
  "value": 123456,
  "sourceName": "Name of original publication",
  "sourceUrl": "https://example.org/report",
  "year": "2025"
}
```
Use a real source URL and record the exact definition/year. Keep unknown values as `null`.

## Run locally
Open `index.html` in a browser. If your browser blocks local JSON files, use VS Code with the Live Server extension, or publish to GitHub Pages.

## Publish/update on GitHub
1. Open your repository: https://github.com/rokkonuddi-maker/military-clashbd
2. Download this ZIP and extract it on your computer.
3. Open the extracted `military-clash-upgrade` folder.
4. In GitHub, open the repository and click **Add file → Upload files**.
5. Drag the *contents* of the extracted folder (not the outer folder) into the upload area. Ensure `data/` and `assets/` folders are included.
6. Choose **Commit directly to the main branch** and click **Commit changes**.
7. Open **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
8. Wait for the Pages deployment to finish. Visit https://rokkonuddi-maker.github.io/military-clashbd/

## Before replacing
GitHub keeps commit history, but make a backup first: repository → Code → Download ZIP. This is a static website; it has no server, login system, database backend or live news feed. The search and comparison features work on the included JSON data.
