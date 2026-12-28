# gcsesims

Interactive, touch-friendly simulations for GCSE subjects, hosted on GitHub Pages.

Each simulation is a single self-contained HTML file (inline CSS and vanilla JS, no CDN, no external requests, no build step) that works from `file://` and over HTTP, and embeds cleanly in Notion with an `/embed` block.

## Subjects

| Subject | Board | Spec | Folder |
| --- | --- | --- | --- |
| GCSE Computer Science | OCR | J277 | [ocr-cs/](ocr-cs/) |
| GCSE Biology | AQA | 8461 | [aqa-biology/](aqa-biology/) |
| GCSE Chemistry | AQA | 8462 | [aqa-chemistry/](aqa-chemistry/) |
| GCSE Physics | Edexcel | 1PH0 | [edexcel-physics/](edexcel-physics/) |
| GCSE Maths | Edexcel | 1MA1 | [edexcel-maths/](edexcel-maths/) |
| GCSE Design and Technology | AQA | 8552 | [aqa-dt/](aqa-dt/) |
| GCSE Geography | AQA | 8035 | [aqa-geography/](aqa-geography/) |

Open `index.html` in a browser (directly from disk or over HTTP) to browse the multi-subject directory.

## Structure

```
index.html                          Multi-subject directory (one card per subject)
.nojekyll                          Tells GitHub Pages to serve files as-is
README.md
<subject-slug>/
  index.html                        Subject directory listing every sim, grouped by topic
  sims.json                         Manifest: spec, title, path for each sim
  <spec-point-slug>/
    index.html                      Self-contained simulation (HTML + CSS + vanilla JS)
1-1-1-cpu-architecture/
  index.html                        Redirect to ocr-cs/1-1-1-cpu-architecture/ (keeps old links working)
```

Subject slugs: `ocr-cs`, `aqa-biology`, `aqa-chemistry`, `edexcel-physics`, `edexcel-maths`, `aqa-dt`, `aqa-geography`.

Simulations match a shared look: light/dark CSS variables with a toggle and `?theme=dark` / `?theme=light` URL parameter (persisted in `localStorage` under `gcsesims-theme`), clean cards, rounded corners, an accent colour, a compact single-column layout with no horizontal scrollbars, and interactive targets at least 44px for tablets and phones. On short viewports the controls may sit below the fold rather than squashing the model.

## Adding a simulation

1. Create `<subject-slug>/<spec-point-slug>/index.html`, e.g. `ocr-cs/1-2-4-storage/index.html`.
2. Keep CSS and JavaScript inline in that file (no build step, no external requests).
3. Add a card linking to it from the subject's `index.html`, grouped under its topic.
4. Add an entry to the subject's `sims.json` (`spec`, `title`, `path`).

## Adding a subject

1. Create `<subject-slug>/index.html` (subject directory, grouped by topic), `<subject-slug>/sims.json`, and the first `<subject-slug>/<spec-point-slug>/index.html`.
2. Add a card to the root `index.html` linking to `<subject-slug>/` with the subject name, board, spec code and a short description.
3. Add the subject to the table above and to the subject slugs list.

## Redirects

`1-1-1-cpu-architecture/index.html` redirects (meta refresh + `location.replace`, preserving `?theme=` and the hash) to `ocr-cs/1-1-1-cpu-architecture/` so existing links and Notion embeds keep working. When moving a sim in future, leave a redirect like this at the old path.

## GitHub Pages

In the repository settings, set **Pages → Build and deployment → Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`. The site is then served at `https://<user>.github.io/gcsesims/`.
