---
applyTo: "**/*.prompt.md, **/*.instructions.md, **/SKILL.md"
---

## Authoring prompts, instructions and skills

- The user runs the **Local** harness: it reads both `*.prompt.md` and personal
  skills under `~/.copilot/skills`. Never migrate their customizations to the
  Copilot harness unless they ask.
- Single focused task with inputs → prompt file. Multi-step workflow with bundled
  assets, or portability → skill. Do not mass-convert one into the other.
- `name:` is only a display label and defaults to the filename — omit it. The slash
  command follows the filename, so never encode a prefix there. A skill is listed
  under its folder name whatever `name:` says, so a mismatch never explains a missing
  skill. For a symlink keep the link name equal to the target's `name:` — untested.
- Prompt files cannot include other prompt files: reference a path and say to read
  it, or merge into one file with a mode argument.
- Cache-first layout: keep a byte-identical stable prefix (the rules) and put
  variable material last; read data through tools instead of pasting it; never echo
  long content back.
- `applyTo` is a cost decision, not a formality. `**` loads on every interaction, so
  scope to the file types the rule actually governs.
- Every skill/instruction description sits in the prefix on every turn. Keep the
  total small, rewrite a description instead of adding a near-duplicate, and link a
  skill on demand rather than copying its contents. Add a line only where behaviour
  actually fails — nothing the model already does.
- An instruction names the owner, never the value: "bars use `--radius-xs`", not
  "bars are 2px"; "external links go through `Link.astro`", not a copy of the
  attribute string. A value written into a rule is a second copy of it and goes
  stale in silence — a stale `interface.instructions.md` left in the profile
  folder once carried a different revision of the real one and was loaded
  alongside it.
