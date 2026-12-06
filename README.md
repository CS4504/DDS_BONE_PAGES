# Project site: Mapping How Nanoparticles Affect Bone Density

This branch (`gh-pages`) holds only the project website. It shares no history with the code branches.

- `index.html`: the project page (background, research questions, approach, findings, knowledge discovery study, AI extraction)
- `explore/`: the interactive graph. `graph.html` started as the notebook's export (`nano_kg_interactive.html`, 331 nodes and 838 edges) and was simplified for the site: no text on the lines, repeated claims merged into one thicker line, particle properties and "no effect" links off by default, three Show toggles instead of type and layer checkboxes, and the Paper filter opening on Beck 2012. It loads vis-network 9.1.9 from a public CDN
- `assets/css/site.css` is the base layout; `assets/css/story.css` is the Story theme on top of it (black and gold, full-screen chapters). Remove the `story.css` link to fall back to the plain cream design
- `assets/img/`: figures made by the team from the annotated papers
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Everything is static, with relative links, so it works from any GitHub Pages address.

To preview locally: `python -m http.server 8765` in this folder, then open http://127.0.0.1:8765/

To publish: in the repository's Settings, open Pages and choose "Deploy from a branch", branch `gh-pages`, folder `/ (root)`.

To update the graph after a new notebook run, copy the run's `knowledge_graph/nano_kg_interactive.html` over `explore/graph.html`, then reapply the simplifications above (a plain copy brings back the busy default view).
