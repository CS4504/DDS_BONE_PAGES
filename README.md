# Project site: Nanoparticle–Bone Knowledge Graph

This branch (`gh-pages`) holds only the project website. It shares no history with the code branches.

- `index.html`: the project page (background, questions, approach, findings, knowledge discovery study, AI extraction, limits, references)
- `explore/`: the interactive graph. `graph.html` is the notebook's own export (`nano_kg_interactive.html`, 331 nodes and 838 edges) and loads vis-network 9.1.9 from a public CDN
- `assets/`: stylesheet, a small script for the menu, and figures made by the team from the annotated papers
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Everything is static, with relative links, so it works from any GitHub Pages address.

To preview locally: `python -m http.server 8765` in this folder, then open http://127.0.0.1:8765/

To publish: in the repository's Settings, open Pages and choose "Deploy from a branch", branch `gh-pages`, folder `/ (root)`.

To update the interactive graph after a new notebook run, copy the run's `knowledge_graph/nano_kg_interactive.html` over `explore/graph.html`.
