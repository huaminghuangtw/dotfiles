---
applyTo: "**/*.astro, **/*.css, **/*.ts, **/*.tsx, **/*.jsx"
---

## Interface craft (any site, any stack)

- Interruptible by default. Use CSS transitions for anything the user drives —
  hover, press, open/close, tab switching — because they interpolate toward the
  latest state. Keyframes are only for one-shot staged sequences. Users change
  their mind mid-gesture, and a fixed timeline then reads as broken.
- Enter may be expressive, exit must be quiet. Entrances can stagger opacity +
  translate + blur (~80ms apart, section by section); exits go the same direction,
  finish faster, and lean on opacity — leaving should never ask for attention.
  Never ease-in on an exit: a transition that starts slow reads as hesitation.
  Enter and exit ease out; movement eases in-out.
- Concentric radii: outer radius = inner radius + padding. If the nesting doesn't
  satisfy that relation it looks wrong at any set of values.
- Optical over geometric alignment. Icon + label controls need slightly less
  padding on the icon side; when the icon is the culprit, correct it inside the
  SVG so no caller has to pad around it.
- Let the browser break lines: `text-wrap: balance` on titles, `text-wrap: pretty`
  on prose — declared once by the typography owner. Text smoothing (`antialiased`)
  likewise belongs on the root layout, not on components.
- Any number that updates in place gets `tabular-nums`; equality of width beats
  the font's default figure style.
- Media gets a hairline: 1px outline at ~10% opacity with `outline-offset: -1px`,
  so images and video never bleed into the surface.
- Separate surfaces with transparency, not fixed colour — a translucent hairline
  or shadow adapts to whatever background it lands on; a solid border only works
  on the background it was designed for.
- Bespoke charts, network diagrams and hand-built SVG start by reading
  `~/.copilot/skills/claude-d3js-skill/SKILL.md` — before the code, not after.

## Forms (any site)

- Never submit, search or clear on Enter while an IME is composing. Cancel the
  default action before deciding, then bail on `event.isComposing` **or**
  `keyCode === 229` — Safari can deliver the confirming keydown after
  `compositionend`, so `isComposing` alone misses it. Keep an explicit Send
  button for keyboards that emit no usable Enter, and keep Shift+Enter a newline.
- Once a field shows an error, re-check it on input and drop the message the
  moment the value is valid. An error still sitting on corrected input reads as
  "wrong" and teaches people to ignore errors.
- Essential text — headings, actions, error messages, names — is never clipped at
  narrow widths, browser zoom or larger text: fluid sizes, content-driven heights,
  unitless line-height, no fixed-height boxes. Truncate only values that are
  genuinely unpredictable, and give the full value a visible way to be read.

## Motion and accessibility stance (any site)

- Motion is a ~150ms interpolation over colour, border, opacity, transform and
  filter; scale and pulse nudges are fine. An infinite spinner reporting progress
  is status, not choreography — allowed.
- **Never** add `@media (prefers-reduced-motion: reduce)` guards or `matchMedia`
  checks — motion plays the same for everyone.
- No screen-reader scaffolding: no `sr-only` text, skip links, visually-hidden
  labels or heading structure added purely for assistive tech. Judge output by what
  is visible, and don't audit for it.
- ARIA holds only state. Delete no-ops and redundancy (`aria-label` where visible
  text already names the control); keep `aria-pressed` / `aria-expanded` /
  `aria-live`, and the single accessible name of an icon-only control. Never use an
  `aria-*` attribute as a CSS hook — style off `data-*`.

## House style — huam.ing only

Not a template for the other sites. adaptx.tw runs a light/dark token pair;
shortcutomation.com sits on Starlight. There, that site's own tokens and CSS are the
owner — pasting these rules in is the bug. Read the site's existing styles first;
for a brand-new site, ask which direction it should take.

- Flat, Notion-like chrome: hairline dividers (`--divider`, foreground @12%); hover
  is `color: var(--title)` or a tint — 5% via `@utility hover-tint` on rows, 8% for
  items inside popovers; radius 6px (`rounded-md`). No card borders, decorative
  shadows, `backdrop-blur`, hover translate, pills or squircles. Every raised surface
  takes its chrome from `@utility panel` (`--secondary` + 1px `--border` +
  `--shadow-popover` + 6px radius), so a child sitting 4px inside is 2px. Never an
  accent-coloured hover on chrome.
- Sentence-case labels — never `uppercase`, any letter-spacing (`tracking-wide`,
  `tracking-wider`, `tracking-widest`), or small-caps. The only exceptions are
  prose-scoped: `.appendix-label` and `.prose .footnotes h2`. UI text 13–14px at
  weight 500, muted.
- Sans for all chrome; serif only for `.prose` body, the brand mark, a
  decorative glyph, caption or pull-quote that sits inside prose, and the footer
  sign-off (mantra line + support note).
- Every transition goes through `@utility ui-transition` (150ms, 12 properties).
- Dark flexoki palette only; no light/paper theme unless explicitly requested.
