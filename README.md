# Family Web · Chakra Garden

An interactive 3D family and connection graph built with Three.js and HTML5 Canvas, hosted at **[kva-kva.web.app](https://kva-kva.web.app)**.

## Live App

Visit **[https://kva-kva.web.app](https://kva-kva.web.app)** to explore the interactive family web.

## Features

* **Interactive 3D Force-Directed Web:** Renders family members alongside connected places, schools, work/industries, and friends on a full-screen 3D canvas with touch and pointer controls (`touch-action: none`)[cite: 3].
* **Floating Labels & Detail Drawer:** Displays live projected labels over nodes and opens a slide-up detail sheet (`#sh`) when a node is selected, showing roles, notes, family stories, and linked photos[cite: 3].
* **Photo Strip & Lightbox:** Includes horizontal photo strips with captions and a full-screen lightbox viewer (`#lb`) for inspecting family photos[cite: 3].
* **Category Legend & Filtering:** Color-coded legend and bottom filter controls (`#fl`) for toggling node types such as family (`fam`), cities (`city`), schools (`school`), work (`work`), and friends (`friend`)[cite: 3].
* **Multi-Language Support:** Includes localized node names and stories across English (`en`), Russian (`ru`), and Ukrainian (`uk`), with a language toggle button (`#lng`) in the top bar[cite: 3].
* **Self-Contained Single-File Build:** Runs directly from `index.html` with embedded JSON data (`D`), inline photo data URIs (`PH`), and Three.js (`r128`)[cite: 3].
