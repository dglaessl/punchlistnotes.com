# punchlistnotes.com

Static site for Punch List, served by GitHub Pages. Every page is a drawing sheet.

| Path | Sheet | Source |
|---|---|---|
| `/` | 00 Cover, with the register of planned and published issues (`/#register`) | `index.html` |
| `/issues/` | sends readers to `/#register` (the register was a sheet of its own until 13 Dec 2026) | `issues/index.html` |
| `/about/` | 01 About | `about/index.html` |
| `/sources/` | 02 Sources (every source the pieces cite, added when a piece is published) | `sources/index.html` |
| `/floor-game/` | X-03 The Floor Game | built in `field_notes/experiments/floor-game/v10/site` (`node build-site.js`, the **pre** build until paper 3's preprint, then the full build) |
| any missing path | 404 | `404.html` |

Shared styles: `assets/sheet.css`. The Floor Game page carries its own styles and code (MIT for code, CC BY 4.0 for text, see `floor-game/LICENSE`).

The newsletter itself is planned on Substack at **read.punchlistnotes.com** (Substack custom domain: a CNAME for `read` at INWX pointing to `target.substack-custom-domains.com`). The apex domain stays on GitHub Pages, so `CNAME` here does not change.
