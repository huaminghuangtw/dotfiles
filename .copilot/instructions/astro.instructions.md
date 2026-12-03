---
applyTo: "**/*.astro, **/astro.config.*, **/src/integrations/**, **/src/utils/satteri-*"
---

## Astro work

- Read the version before the API: the `astro` entry in that site's own
  `package.json`. Never assume the sites share one — huam.ing has run 7.x while
  adaptx.tw and shortcutomation.com stayed on 5.x, and config, markdown and adapter
  options differ across those majors.
- Version-sensitive API — config options, markdown processors, content loaders,
  adapters, integration hooks — is searched live in the official docs, through the
  Astro docs search tool where it is wired in and docs.astro.build otherwise, never
  recalled. The upgrade guide for that major is the fastest check on whether an
  option still exists: its "Removed" and "Deprecated" sections name it outright.
- Where the docs and the code disagree, the installed package decides:
  `node_modules/astro` types, and the site's own `check` script (`astro check`),
  which is the only proof an API survives in the version that will build the site.
- The bundled `astro-framework` skill is written for Astro 5. Trust it for what has
  not changed (islands, hydration choice, zero-JS default, project layout); where it
  contradicts the installed version, it loses.
- Concretely stale in that skill: "Output Mode Selection" still offers `hybrid`,
  removed in Astro 5.0 — `output` is `'static' | 'server'`, and a per-route
  `export const prerender = false` is how a static build gets server routes. Its
  `markdown.remarkPlugins` / `rehypePlugins` / `gfm` / `smartypants` guidance is
  deprecated in favour of `markdown.processor` (6.4+), whose default on 7.x is
  Sätteri, not remark/rehype.
