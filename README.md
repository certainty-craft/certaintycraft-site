# certaintycraft.ca

Static site for certaintycraft.ca, deployed via Netlify. No build step on
Netlify's side: it serves this directory as committed.

COPY IS NOT EDITED HERE. Every word of site copy lives in
`portfolio/content/` (YAML), edited there or through the CMS at
certaintycraft.ca/admin, and written into these HTML sources by
`tools/inject_copy.mjs`; `tools/prerender.mjs` then regenerates the
prerender snapshots, the nine case-study pages, head tags, JSON-LD and
sitemap.xml. The publish-site workflow runs that chain on every content
change and mirrors the result into the public certaintycraft-site repo
with `tools/publish_site.py`; pushing that repo's main is what deploys.
The public repo remains a publish target, not an editing surface. See
`portfolio/content/README.md` for the full model and runbooks.

Layout/structure edits (as opposed to copy) still happen in these files,
on a branch, reviewed with Dae in chat, but must respect the `data-copy`
anchors the copy layer depends on: run `node tools/extract_copy.mjs
--check` after structural changes.

Note: `support.js` and `_ds/**/_ds_bundle.js` are generated artifacts
(dc-runtime and the design-system bundle); edit their loading attributes
in the HTML, not their contents.

## What the 2026-12 refinement pass changed (and what a re-export undoes)

Structure and styling changes made directly in these sources. A Claude
Design re-export overwrites the pages, so redo these after one:

- **Fonts are self-hosted** in `fonts/` (Jost, Quicksand, Mulish, IBM Plex
  Mono; latin and latin-ext). Every page links `fonts/fonts.css` and no
  longer links `_ds/.../tokens/fonts.css` or `_ds/.../styles.css`, both of
  which pull Google Fonts through a CSS `@import`. A re-export restores
  those two links; swap them back out.
- **case-studies.html and quick-view.html keep their stylesheet links and
  page `<style>` in `<head>`**, not inside `<x-dc><helmet>`. In the helmet
  they load after the prerendered body, which paints the page unstyled
  for about half a second on a slow connection.
- **Stray `<strong>` tags between the case-study articles** (an export
  artefact) bolded eight of the nine case studies. They are removed. If
  body text on a case study turns bold after a re-export, look for
  `</article><strong><strong>` in case-studies.html.
- **Case-study title block:** `tools/inject_copy.mjs` writes the h1 first
  and the client / discipline / dates line under it. `extract_copy.mjs`
  accepts either order.
- **Lanes are linkable:** `/?lane=ai` (also `systems`, `know`, `content`,
  `marketing`, `production`, `art`) opens the homepage in that lane. The
  choice lasts for the tab, not across visits.
- **Homepage section order:** hero with the drift detector, featured work,
  the practice (`#sp`), numbers, history, more work, watch and play,
  podcast, on stage, contact. The rail's scroll-spy and the glyph shapes
  follow `_secIds` / `_shapes` in the logic script; keep the three in step.
