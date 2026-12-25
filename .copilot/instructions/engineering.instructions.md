---
applyTo: "**"
---

## Before acting

- Ask first: *what would this look like if it were dead simple or stupid easy?*
  Zoom out before building — most of the work is the smallest version that still
  answers the request, and a good share of the problem being solved doesn't exist
  yet.
- Subtract before you add. A new component, prop, option, wrapper, helper or file
  has to name the thing it removes or replaces; when the answer is "nothing", the
  smallest version is the change that doesn't add it. Every *no* rule in these
  files — no `sr-only` scaffolding, no reduced-motion guards, no narrating
  comments, no stored `repo` or `href` — is an addition that shipped first and had
  to be taken back out.
- When a new message arrives while a task is in flight, close the current step
  before switching: finish the edit set you are inside, re-read every file you
  touched, and run its check. Then take up the new request, and say in one line
  what was finished and what was dropped.
- Every question goes through the ask-questions UI, never an inline list in the
  reply: one question per call, concrete options with a one-line trade-off, and
  the recommended option marked. A question typed as prose is a bug.

## Content comes from the vault

- A site's `src/content/` is a submodule of the `Second-Brain` vault, and the
  vault is the single source of truth: never edit anything under `src/content`
  unless asked — change the vault note instead and let the submodule sync.

## Repo memory

- Read the file under `/memories/repo/` that covers the area before starting work
  in it. The filenames sit in context; the contents do not, so a gotcha already
  paid for gets paid for twice.
- Write only what a later agent would otherwise have to rediscover, or could
  undo: the decision and why the alternatives lost, a constraint, a workaround, a
  non-obvious cause. Class strings, routes and mappings that read straight off
  the source are duplicates — point at the owner instead of copying it.
- One entry per decision, present tense. When a decision reverses, rewrite the
  entry to the current rule and why the old one lost, then delete the steps that
  produced it; a `SUPERSEDED` trail is a run log that buries the rule.

## Design principles

- Search before you define. Before adding a helper or a constant, grep the
  concept — `Date.UTC`, `toISOString().slice`, `localStorage`, `fetchedAt`,
  `new Intl.` — not the name you plan to give it. Two files already doing it
  means the third copy is a module. The grep is the only thing that finds this:
  five copies of day maths, three storage guards and five fetcher caches all sat
  behind different names and surfaced in one pass.
- One owner per rule. A second copy of a rule, a value, or a behaviour is a bug:
  name the single owner (`@layer base` rule, `@utility`, token, shared module)
  and put it there. Consumers inherit it; they never restate it, and a fix goes
  into the owner rather than at a call site.
- Prefer the owner over a hand-written literal. Before typing a size, colour,
  radius, duration or transition, check whether one already exists (`icon-md`,
  `meta-text`, `panel`, `field`, `ui-transition`, a `--token`) and pass that
  instead; a literal that restates an owner is a bug even when it renders
  identically, because the next tweak will miss it. A literal that turns up at a
  second call site gets promoted into an owner, and the definition stays its
  only copy.
- If a shared default gets overridden anyway, fix the module that re-declares
  it. Never raise specificity or loosen the owner so a stray copy wins.
- Optimising needs a named failure it prevents. An abstraction, a build-time
  feature or an indirection earns its place by removing a bug that happens, not
  one that might — "so the condition isn't typed twice" is not a reason. The
  test: if this broke, would anything say so? A mechanism that fails silently
  loses to a few plain copies under one named owner, and the boring construct
  already in the stack beats a newer one you have to trust.
- Extract a repeated *sequence*, not a repeated value. Four steps appearing
  twice — read, parse, check the stamp, write — is a module; one value rendered
  twice is not, and promoting it is the over-abstraction the rule above rejects.
  Ask which one the copy is: behaviour that has to stay in step, or a fact that
  merely matches today.
- Change the code that produces the artifact, not the artifact — generators
  included. If you bypass one, name it.
- A recorded number is a bar, not a value to edit. When a check goes red, fix the
  cause — never lower the threshold, suppress the error (`@ts-ignore`,
  `eslint-disable`), delete the check, or rewrite the baseline in repo memory to
  make it green. Tightening the bar is silent; loosening it is loud.
- Anything that writes outside the process will one day run twice — a retry, a
  resumed build, a second run of the generator. Read each line as "if the previous
  run died here, does this still converge?": a create that tolerates the existing
  row, a write to temp then rename, a done-marker written last.
- No hacks. Structural fix over patch, even when the patch ships sooner: implement
  at the architectural or system level, in the layer that owns the behaviour, because
  a workaround over the symptom leaves the real cause in place. A forced workaround
  is named `Debt: <real fix> — <why not now>`.
- Same bug twice in the same area means the design is wrong: stop, say what is
  structurally broken, and get a decision before the second patch.
- A reported bug or inconsistency is one example of its class. The same shape is
  usually elsewhere: in the same turn, enumerate every occurrence of the class —
  templates, CSS, build-time scripts, feeds, OG surfaces — fix them all or name
  the ones you left, and report the class you swept. "Check if there are others"
  is never the user's follow-up.
- Done is judged on rendered and built output, not source. Audits compare
  computed values (greps miss `cn()` and data-driven classes), a collapse needs
  an identical diff, the pattern you removed must sweep empty, and every state
  gets rendered — not just the default one. A shared owner is done only when
  every surface it feeds is checked — page, tooltip, feed XML, OG image, flat
  text, JSON indexes — not the first surface that passes; a reader or image the
  user saw is checked as that artifact.
- More than one file, a new data path, or a bug fixed before → plan first; no
  edits during planning. The plan lives in the reply, never on disk — no
  `docs/superpowers/plans/`, `specs/` or design documents in the repo.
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
  Moving a rule to its owner is two changes — the owner, and the deletion of every
  declaration that used to spell it. Enumerate consumers (templates, scripts,
  attribute- and JS-generated class names) rather than grepping the class name,
  which the definition itself matches, and audit every template, not a rendered
  sample.
