# gcsesims

Interactive, touch-friendly simulations for GCSE OCR Computer Science (J277), hosted on GitHub Pages.

## Simulations

| Spec point | Topic | Link |
| --- | --- | --- |
| 1.1.1 | Architecture of the CPU (Von Neumann architecture, Fetch-Decode-Execute cycle) | [1-1-1-cpu-architecture/index.html](1-1-1-cpu-architecture/index.html) |

Open `index.html` in a browser (directly from disk or over HTTP) to browse the directory.

## Structure

```
index.html                      Directory page linking to every simulation
.nojekyll                       Tells GitHub Pages to serve files as-is
1-1-1-cpu-architecture/
  index.html                    Self-contained simulation (HTML + CSS + vanilla JS)
```

Each simulation is a single self-contained HTML file with no external CDN dependencies, so it works offline and can be embedded in Notion with an `/embed` block. Simulations use a compact single-column layout with no horizontal scrollbars; on short viewports the controls may sit below the fold rather than squashing the diagram. They support light/dark themes (toggle or `?theme=dark` / `?theme=light`) and keep interactive targets at least 44px for tablets and phones.

## Adding a simulation

1. Create a folder named after the spec point, e.g. `1-2-4-storage/index.html`.
2. Keep CSS and JavaScript inline in that file (no build step, no external requests).
3. Add a card linking to it from the root `index.html`.

## GitHub Pages

In the repository settings, set **Pages → Build and deployment → Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`. The site is then served at `https://<user>.github.io/gcsesims/`.
