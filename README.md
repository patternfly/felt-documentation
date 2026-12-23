# Felt Documentation

Documentation site for the [Felt Design System](https://www.figma.com/design/EoZb5lWnuukE9UO31LYoah/Felt-landing-page?node-id=2-5) — Red Hat's unified marketing + product design foundation.

Live site (GitHub Pages): **https://patternfly.github.io/felt-documentation/** — deploys on every push to `main` via [deploy.yml](.github/workflows/deploy.yml).

## Tech stack

- **Static site**: [Eleventy (11ty) 3.x](https://www.11ty.dev/) — same stack as `ux.redhat.com`
- **Design system**: [RHDS](https://ux.redhat.com) `@rhds/elements@5` + `@rhds/tokens@3.2` (Web Components + design tokens, loaded via jsDelivr import map + CDN CSS)
- **Deploy**: GitHub Pages (artifact via `actions/deploy-pages@v4`, `pathPrefix: /felt-documentation/`)

## Development

```sh
npm ci          # install deps (Node 20+, see .nvmrc)
npm run dev     # local dev server at http://localhost:8080
npm run build   # production build to _site/
PATHPREFIX=/felt-documentation/ npm run build  # GitHub Pages build (mirrors CI)
```

## Project structure

```
src/
  index.njk                 # landing page (hero, start-building, FAQ, articles, contact)
  css/site.css              # responsive styles (6 Figma breakpoints) + RHDS token overrides
  assets/images/favicon.svg
  _includes/layouts/base.njk  # HTML shell, RHDS import map, token CSS
eleventy.config.js          # 11ty config (passthrough + pathPrefix)
.github/workflows/deploy.yml
```

## Figma source

- File: [Felt landing page — Round 1](https://www.figma.com/design/EoZb5lWnuukE9UO31LYoah/Felt-landing-page?node-id=2-5&m=dev) — canvas `Round 1` (`2:5`), 6 breakpoint frames (Phone 360 → 4K 3840), sections in order: nav → hero → start-building → FAQ → articles → contact → footer (universal-only).
- Design tokens map 1:1 to RHDS (e.g. `--rh-font-size-heading-sm`, `--rh-space-2xl`) — see plan at `~/.opencode/plan/felt-landing-3d4f.md` for full mapping.
- To pull fresh `get_design_context` data, open the Figma file, select the node (e.g. `95:97` card), then use the Figma MCP `get_design_context` tool with the active `sessionId`.

## Notes

- **Nav**: minimal logo-only bar (as designed — no menu items).
- **Hero**: stacked on mobile, side-by-side (text 672 + illustration 555) on desktop/4K; hero fedora/PatternFly ornaments are a CSS approximation — replace with exported SVG from Figma for pixel fidelity.
- **FAQ**: placeholder lorem-ipsum content, single-open accordion (`rh-accordion`).
- **Articles**: link to self (`#`) per spec; images are placeholders — replace with Figma `download_assets` exports when final thumbnails are chosen.
- **Footer**: `rh-footer-universal` only (the `Domain` block is `hidden` in Figma and omitted on the built page — 9 primary + 5 secondary links + © + 5 socials).
- **GitHub Pages caveat**: RHDS Red Hat CDN (`redhatstatic.com`) is `*.redhat.com`-only — this repo uses the public jsDelivr CDN instead (see `base.njk` import map).

## License

MIT — see [LICENSE](LICENSE).
