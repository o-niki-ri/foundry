# foundry

A GitHub Pages site, built by GitHub's own Jekyll.

- `artefact/artefact.md` is the essay, served at `/artefact/`. Its images sit next to it.
- `_layouts/default.html` wraps every page. `{{ content }}` is where the page text goes.
- `assets/css/style.css` is the stylesheet.
- `index.md` is the home page.

To apply a new design, put its HTML shell in `_layouts/default.html`, with `{{ content }}` where the text goes, and its CSS in `assets/css/style.css`.
