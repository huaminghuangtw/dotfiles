---
name: better
description: Runs one more improvement pass on finished work that isn't interface craft: implements the small tweaks directly and raises the bigger levers — what I didn't ask for and didn't know I needed — as a questionnaire of options with trade-offs and a recommendation. Anything about surfaces, motion, type, layout or UI copy belongs to `better-ui`, `better-motion`, `better-typography`, `better-layout` or `better-writing`, which win.
---

# Improvement Pass

## Scope

Interface craft — surfaces, motion, type, layout, UI copy — belongs to the topic
skills (`better-ui`, `better-motion`, `better-typography`, `better-layout`,
`better-writing`). They win whenever one covers the area; this pass handles
everything else, plus the lever that is *which* of them applies.

The value of this pass is the thing nobody asked for: the lever, not the polish. A
lever changes what the work is for — the model, the scope, where a rule lives, the
order of two pieces of work, a default that will shape the next ten decisions. A
tweak has one obvious right answer and changes nothing beyond the thing in front of
it.

Look one step outside what was just built. Start with addition by subtraction — ask
**what can we remove?**: dead exports and helpers, a second copy of a rule or value,
fields nothing reads, options that never vary, props or labels that no longer carry
weight. Then what it duplicates, what the next obvious need will make awkward, what
it will cost to keep in this shape.

Check the work against the standard that governs it, not against the codebase's
habits: run the format's validator (W3C Feed Validator for a feed, the W3C Nu
validator for markup), read the spec, best-practices profile or framework docs — run
them, don't recall them. Each gap is a candidate like any other, and the two buckets
sort it: a recommendation with one answer is a tweak, one that changes what a reader
or user sees is a lever. Cite the source (validator line, spec section) beside every
gap, so a finding reads as a fact and never as a preference.

## Sort everything into two buckets

Ask of each candidate: **does this need a decision, or does it have one answer?**

A lever is a decision I have not made — build it at all, which direction, which
trade-off. If none of those three applies, it is a tweak.

- Lever: the page's data is assembled in three places and a fourth is coming; the fix
  is one module, not the fourth call site.
- Tweak: a spacing literal that restates a token that already exists.

Then:

- **Tweak** → make it now. No permission, no list up front.
- **Lever** → a questionnaire, never a list in chat for me to sift.

Skip a tweak that sits on ground a lever would rebuild — that is patch debt. Fold it
into the lever's question instead.

## Implement the tweaks

House standards apply as usual. Report each as final state, past tense: what changed
and what it now does. No narration of the search.

## Ask the levers

One question per lever, in the ask-questions UI, with options to select instead of a
spec to write:

- 2–4 concrete options each, described by what happens, not by a label.
- One line of trade-off per option.
- Mark your recommendation, one line saying why.
- At most three questions. More than three means keep the three with the largest
  blast radius and drop the rest.
- A lever whose only real question is "should I build this at all" is still worth
  asking, but as one question — not a proposal essay.

Then stop: one pass, and no second round of suggestions after the answers come back.
