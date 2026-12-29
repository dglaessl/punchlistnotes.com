# punchlistnotes.com

Static site for Punch List, served by GitHub Pages. Every page is a drawing sheet.

| Path | Sheet | Source |
|---|---|---|
| `/` | 00 Cover, with the register of planned and published issues (`/#register`) | `index.html` |
| `/issues/` | sends readers to `/#register` (the register was a sheet of its own until 13 Dec 2026) | `issues/index.html` |
| `/about/` | 01 About | `about/index.html` |
| `/sources/` | 02 Sources (every source the pieces cite, added when a piece is published) | `sources/index.html` |
| `/floor-game/` | X-03 The Floor Game | built in `field_notes/experiments/floor-game/v10/site` (`node build-site.js`, the **pre** build until paper 3's preprint, then the full build) |
| `/dare-to/` | The preamble, "Dare to" (register row 00), published 15 Dec 2026 | `dare-to/index.html`, built from the final text by `field_notes/drafts/issues/launch/build_preamble_web_sheet_2026-12-15.py` |
| `/building-with-gravity/` | Issue 1, "Building With Gravity" (register row 01), published 22 Dec 2026 | `building-with-gravity/index.html`, built from the final text by `field_notes/drafts/issues/launch/build_issue01_web_sheet_2026-12-21.py` |
| `/from-pattern-language-to-large-language/` | Field note 1, "From Pattern Language to Large Language" (register row 02), to be published 29 Dec 2026 | `from-pattern-language-to-large-language/index.html`, built from the final text by `field_notes/drafts/issues/launch/build_field_note01_web_sheet_2026-12-23.py` |
| `/widening-the-near/` | Field note 2, "Widening the Near" (register row 04), dated 12 Jan 2027, on the website since 29 Dec 2026 | `widening-the-near/index.html`, built from the final text by `field_notes/drafts/issues/launch/build_field_note02_web_sheet_2026-12-29.py` |
| any missing path | 404 | `404.html` |

Shared styles: `assets/sheet.css`. The Floor Game page carries its own styles and code (MIT for code, CC BY 4.0 for text, see `floor-game/LICENSE`).

The newsletter itself is planned on Substack at **read.punchlistnotes.com** (Substack custom domain: a CNAME for `read` at INWX pointing to `target.substack-custom-domains.com`). The apex domain stays on GitHub Pages, so `CNAME` here does not change.
