# Hexwright

Paint or generate a fantasy hex map with coastlines, rivers, roads and named towns, then export it for your next campaign.

**Live site:** https://vadym-rogynskyi.github.io/hexwright/

![Screenshot of Hexwright](cover.jpg)

## What it does

- One-click world generator with moisture and height
- Terrain brush, towns, roads and labels
- Name maker for places in four flavors
- Travel-day calculator between any two hexes
- PNG export

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
