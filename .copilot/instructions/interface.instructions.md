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
- Enter from the trigger: set `transform-origin` from whatever opened the
  element, so a menu grows out of its button rather than its own centre.
- A menu that gets opened often skips its opening animation and animates only
  the close. The open is a wait; the close is the part that needs reassurance.
- Icon swap: the outgoing glyph drops to ~0.25 scale with a 4px blur as it fades
  out, the incoming one arrives from the same place. A bare opacity crossfade
  reads as a snap.
- `will-change: transform`, but only where it fixes the named bug — an element
  that jitters 1–2px mid-animation (Safari/iOS). Never a blanket hint.
- `:hover` lives inside `@media (hover: hover)`. On touch, `:hover` stays applied
  after a tap, so a tapped row keeps looking selected.
- Concentric radii: outer radius = inner radius + padding. If the nesting doesn't
  satisfy that relation it looks wrong at any set of values.
- Optical over geometric alignment. Icon + label controls need slightly less
  padding on the icon side; when the icon is the culprit, correct it inside the
  SVG so no caller has to pad around it.
- Icon stroke matches the weight of the text beside it — roughly `1.5px` at weight
  400 up to `2.5px` at 700 — so a hairline glyph never sits next to a 500-weight
  label as if it were a different object. Corrected in the SVG, same as the
  optical rule above.
- Size the target, not the glyph: 24×24px is the floor for a control's hit area,
  44×44px the aim on touch and 40×40px on desktop. `icon-button` /
  `icon-button-sm` over `--icon-button-size` is the owner; where the visible
  element must stay smaller, extend the target with a pseudo-element instead of
  growing it. Two hit areas never overlap — an overlap turns a near miss into the
  wrong action — and a decorative layer spanning a control takes `pointer-events:
  none`.
- Space between groups is at least twice the space between items inside them
  (8px within, 16px+ between). The ratio, not the absolute values, is what makes
  a list read as sections.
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
- When eyeballing isn't enough, the exact values — duration and distance tables,
  press and icon-swap scales, stroke and radius ratios, type spacing — come from
  `better-motion`, `better-ui`, `better-typography`, `better-layout` and
  `better-writing`, one topic at a time. Their accessibility clauses (reduced
  motion, ARIA, contrast) do not transfer: this file and the stance below win.
- A palette, type pairing or layout that could have been produced for a different
  product is a default, not a choice. Name the one thing the screen will be
  remembered by — "deliberately quiet" is an answer, saying nothing is not — and
  keep numbering and eyebrow labels to the ones that say something true about the
  content.

## Forms (any site)

- Never submit, search or clear on Enter while an IME is composing. Cancel the
  default action before deciding, then bail on `event.isComposing` **or**
  `keyCode === 229` — Safari can deliver the confirming keydown after
  `compositionend`, so `isComposing` alone misses it. Keep an explicit Send
  button for keyboards that emit no usable Enter, and keep Shift+Enter a newline.
- Never block paste, and keep the submit button enabled until the request
  starts. A disabled button hides what is wrong, and blocked paste breaks
  passwords and one-time codes. Check on first submit, then per the rule below.
- Once a field shows an error, re-check it on input and drop the message the
  moment the value is valid. An error still sitting on corrected input reads as
  "wrong" and teaches people to ignore errors.
- Essential text — headings, actions, error messages, names — is never clipped at
  narrow widths, browser zoom or larger text: fluid sizes, content-driven heights,
  unitless line-height, no fixed-height boxes. Truncate only values that are
  genuinely unpredictable, and give the full value a visible way to be read.

## UI copy (any site)

UI strings live in components, not in `.md`, so the writing rules never reach
them. These are the ones that change behaviour.

- Button labels open with a verb — "Save draft", not "OK" or "Yes".
- A confirming button names its action: "Delete project" beside "Cancel".
- One label for moving forward, reused at every step of a flow — never
  Continue → Next → Proceed inside one wizard.
- A toggle is labelled by its on-state ("Send read receipts"), never by the action
  that turns it off.
- Link text says where it goes; "click here" is never the link.
- An empty state says what belongs here and offers one action, never just
  "No results".
- A message for a failed action names what failed and the way out — "Your message
  didn't send. Try again, or email me" — never "Something went wrong", a bare
  "Invalid", an apology, or a "we".
- Address the reader as "you", not "the user".
- Store the real casing and use `text-transform` only to display a variant, so the
  text copied, searched or later edited still carries the true label.

## Motion and accessibility stance (any site)

- Motion is a ~150ms interpolation over colour, border, opacity, transform and
  filter; scale and pulse nudges are fine. An infinite spinner reporting progress
  is status, not choreography — allowed.
- **Never** add `@media (prefers-reduced-motion: reduce)` guards or `matchMedia`
  checks — motion plays the same for everyone.
- No screen-reader scaffolding: no `sr-only` text, skip links, visually-hidden
  labels or heading structure added purely for assistive tech. Judge output by what
  is visible, and don't audit for it.
- ARIA holds only state. **Never add `aria-label`** — no exception for an
  icon-only control, no name on a bare field: if the name isn't visible, the
  control has no name. Keep `aria-pressed` / `aria-expanded` / `aria-live`, and
  nothing else. Never use an `aria-*` attribute as a CSS hook — style off
  `data-*`.

## House style — huam.ing only

Not a template for the other sites. adaptx.tw runs a light/dark token pair;
shortcutomation.com sits on Starlight. There, that site's own tokens and CSS are the
owner — pasting these rules in is the bug. Read the site's existing styles first;
for a brand-new site, ask which direction it should take.

- Flat, Notion-like chrome: radius 6px (`rounded-md`), hairline dividers
  (`--divider`, foreground @12%), hover is `color: var(--title)`. No
  decorative shadows, `backdrop-blur`, hover translate, squircles, or an
  accent-coloured hover on chrome. The one full-radius shape is `@utility
  calm-pill` — wide CTAs and the footnote reference number — and nothing else.
  Floating surfaces are the one exception to 6px: they take `--panel-radius`.
- The only hover translate allowed is a directional glyph nudging 2px in place
  (`←`/`→` in `GoToIndexPage`, pager and next/prev links, `RightArrow`): it is a
  direction cue on the glyph, never the surface itself moving.
- No hand-picked hover radius. `@utility hover-tint` writes a block's wash and its
  corner once — `--tint-strong` at `--radius-md` — so a row, card or menu row never
  restates either. A hover surface nested in a 6px track or a `panel` takes the
  concentric radius instead (`--radius-sm`, or `--panel-radius` −
  `--panel-inset`), which is what the segmented controls and menu items already
  do. A radius picked at a call site is the copy that will miss the next change.
- Table rows are the deliberate exception: their wash is **square**. It comes from
  one default in `@layer base` — `table:has(th + th) tbody tr:hover > *`, where
  `th + th` is the "two or more columns means data" test, so a one-column layout
  table is left alone — and it paints the cells because `border-radius` does not
  paint on a `<tr>`. Rounding it would cost four selectors to draw a 6px nick on
  the two ends of a full-bleed 700px band; there is no corner there to round, so
  don't add one back.
- Bars are rounded at `--radius-xs` (2px): `rounded-xs` in HTML, `rx` capped at 2
  and at a quarter of the bar's width in SVG, so a narrow column never rounds into
  a lozenge. That is the one value for chart columns and heatmap cells alike —
  `DwmChart`, `StravaBars`, `Hotmap`, `DayBlocks`, `LifeInWeeks`. A progress meter
  or hairline rule is a capsule and keeps `rounded-full`, as do `calm-pill` and the
  appearance reset dot — but a rectangle never takes one.
- A data bar is one flat colour, never a gradient: `DwmChart` paints `.dwm-bar` with
  `fill: var(--dwm-metric)`, a heat cell the same token as `background`. A gradient
  changes colour where the value does not, so it reads as a second number. An empty
  heat cell is the exception in the other direction — it takes `--tint-strong`, not a
  faint tint of the metric.
- A control's hover is colour only: `color: var(--title)`, supplied by the global
  `a:hover` / `button:hover` rule in `global.css`, so an icon button never carries
  its own hover class, tint, scale or rotation. Fills belong to surfaces and state,
  not to hover: `bg-tint` (foreground 5%) is a control's rest fill,
  `bg-tint-strong` (10%) its focus/active/open state, and `@utility hover-tint` is
  only for a transparent row, card or menu row. Never a hand-rolled
  `bg-foreground/5`. Text fields add `@utility field` (fill, placeholder tone and
  size, 2px focus ring at `--ring` 50%, no border), so a call site passes size
  only.
- A border has three jobs and no others: a divider (`--divider`), the edge of
  something floating (`@utility panel`), and the hairline around media
  (`@utility media-frame`). `panel` is the only floating-surface skin and the only
  place its hairline, fill, radius and shadow are written: the command palette,
  popover menus, tooltips, dropdowns and modals all take it, and a row inside one
  derives its radius from `--panel-radius` − `--panel-inset`. A control, card, page
  section or blockquote never gets an outline; when a surface must separate, it uses
  the fill ladder or a divider.
- Sentence-case labels — never `uppercase`, any letter-spacing (`tracking-wide`,
  `tracking-wider`, `tracking-widest`), or small-caps. The only exceptions are
  prose-scoped: `.appendix-label` and `.prose .footnotes h2`. UI text 13–14px at
  weight 500, muted.
- Sans for all chrome; serif only for `.prose` body, the brand mark, a
  decorative glyph, caption or pull-quote that sits inside prose, and the footer
  sign-off (mantra line + support note).
- Every transition goes through `@utility ui-transition` (150ms, 12 properties)
  when the whole control changes shape. A stylesheet may instead name the one or
  two properties it actually changes — a fill fading in a table row does not
  inherit a twelve-property transition. What it must never do is restate the
  duration or the easing: those come from `--duration-fast` and `--easing`, and a
  hand-written `150ms` is the copy that will drift.
- Two palettes from one ladder: `:root` is the dark flexoki theme and
  `html[data-theme="light"]` reads the same ladder from the paper end. Dividers,
  panel edges, tints and data ramps stay derived from `--foreground`, so a theme
  is a token swap, never a per-component branch. `applyTheme` owns the switch and
  resolves `system` to one of the two; there is no third palette.
- A microblog note is short, untitled and shown whole. Every surface that carries
  it — index, `/latest`, `CollectionRow`, activity row, palette, OG card, RSS
  item — renders the entire note once, as plain text on one line. Never
  excerpt-truncate it, never title it with the date, and a stream feed item is
  title + link + description only (no OG image, avatar, signature or reading
  time). No feed previews the OG image; other collections keep their normal item
  shape.
