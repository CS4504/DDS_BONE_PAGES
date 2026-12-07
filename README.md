# Project site: Mapping How Nanoparticles Affect Bone Density

This holds only the project website, published from two places: the `main` branch of CS4504/DDS_BONE_PAGES (public) and the `gh-pages` branch of TomitakaLab/Project_DDS-Bone. It shares no history with the code branches.

- `index.html`: the project page (background, research questions, approach, findings, knowledge discovery study, AI extraction)
- `explore/`: the interactive graph. `graph.html` is the notebook's own export (`nano_kg_interactive.html`, 331 nodes and 838 edges) with one change: the Paper filter opens on Beck2012_Nanomedicine (`DEFAULT_PAPER`). It loads vis-network 9.1.9 from a public CDN
- `assets/css/site.css` is the base layout; `assets/css/story.css` is the Story theme on top of it (black and gold, full-screen chapters). Remove the `story.css` link to fall back to the plain cream design
- `assets/css/landing.css`: the first-screen section (project ID, course, team photos, document and GitHub links)
- `assets/img/`: figures made by the team from the annotated papers; `assets/img/team/` holds the team photos
- `docs/`: the final report as a PDF
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Everything is static, with relative links, so it works from any GitHub Pages address.

To preview locally: `python -m http.server 8765` in this folder, then open http://127.0.0.1:8765/

To publish: in the repository's Settings, open Pages and choose "Deploy from a branch", folder `/ (root)`, branch `main` in CS4504/DDS_BONE_PAGES (site at https://cs4504.github.io/DDS_BONE_PAGES/) or `gh-pages` in TomitakaLab/Project_DDS-Bone.

To update the graph after a new notebook run, copy the run's `knowledge_graph/nano_kg_interactive.html` over `explore/graph.html` and set `DEFAULT_PAPER` again.
