---
applyTo: "**"
---

## Before acting

- Ask first: *what would this look like if it were dead simple or stupid easy?*
  Zoom out before building — most of the work is the smallest version that still
  answers the request, and a good share of the problem being solved doesn't exist
  yet.

## Design principles

- One owner per rule. A second copy of a rule, a value, or a behaviour is a bug:
  name the single owner (`@layer base` rule, `@utility`, token, shared module)
  and put it there. Consumers inherit it; they never restate it, and a fix goes
  into the owner rather than at a call site.
- If a shared default gets overridden anyway, fix the module that re-declares
  it. Never raise specificity or loosen the owner so a stray copy wins.
- Change the code that produces the artifact, not the artifact — generators
  included. If you bypass one, name it.
- Anything that writes outside the process will one day run twice — a retry, a
  resumed build, a second run of the generator. Read each line as "if the previous
  run died here, does this still converge?": a create that tolerates the existing
  row, a write to temp then rename, a done-marker written last.
- Structural fix over patch, even when the patch ships sooner. A forced patch is
  named `Debt: <real fix> — <why not now>`.
- Same bug twice in the same area means the design is wrong: stop, say what is
  structurally broken, and get a decision before the second patch.
- Done is judged on rendered and built output, not source. Audits compare
  computed values (greps miss `cn()` and data-driven classes), a collapse needs
  an identical diff, the pattern you removed must sweep empty, and every state
  gets rendered — not just the default one.
- More than one file, a new data path, or a bug fixed before → plan first; no
  edits during planning.
- Load the matching skill when one applies (if two plausibly fit, load one), and
  say `Skill: <name>` in one line.

## Code shape

- One job per unit, done extremely well. Extra layers, tiers and abstraction are
  welcome — optimising for fewest files is not a goal. Per-entity conditionals
  (`collection === …`, kind switches) belong in data computed in one module, not
  inside presentational units.
- Derive, don't store. A field that is computable from another is a bug, not
  convenience.
- No narrating comments on small helpers; the name is the documentation.
- Leave nothing behind and nothing extra: no dead code, debug output or
  commented-out blocks, and no unrelated refactor riding along in the change.

