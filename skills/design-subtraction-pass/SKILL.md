---
name: design-subtraction-pass
description: "Final polish pass that removes anything not earning its place in the user's experience. Use when a design is functionally done and needs to stop looking machine-generated, or when someone calls a design \"generic\", \"AI-generated\", \"noisy\", or \"cluttered\". Judges every element by the value it delivers to a user in a specific moment; removes what fails. Never adds elements."
---

# Subtraction pass

AI adds; it almost never takes away. Every generation round accretes another gradient, another badge, another wrapper. The final quality step is deletion.

But do not run this as a trope hunt. Deleting things because they look AI-generated is pattern-matching — it misses novel clutter and it deletes elements that are quietly doing real work. **The governing question for every single element on screen is: what value does this deliver to a user, in a specific moment?**

This pass **removes only**. If you find yourself adding, you are in the wrong skill.

## Why the question needs teeth

Asked loosely, "does this add value?" is worse than useless — anything can be justified after the fact ("the glow adds depth," "the badge builds trust"). The rules below exist to make the question falsifiable. Do not skip them and freestyle the judgment.

## Step 1 — Classify every element

Walk the screen element by element. Each one must land in exactly one class:

| Class | It earns its place by… |
|---|---|
| **Information** | Telling the user something not already stated elsewhere on screen |
| **Action** | Being an affordance, or making one findable or operable |
| **Orientation** | Establishing hierarchy, grouping, state, or where-am-I — includes deliberate whitespace and contrast |
| **Identity** | Carrying brand, personality, or tone |

Anything that fits none of these is **decoration**. Decoration goes.

**Identity is capped.** Personality is legitimate value — but if every element claims it, none of it reads as identity, it reads as noise. At most ~3 elements per screen may cite identity as their sole justification, and you must be able to name them as one coherent set ("the sprite icons, the halftone hero, the mono caps labels"). Everything beyond the cap is decoration.

## Step 2 — Force a falsifiable justification

For anything you propose to keep, complete this sentence with specifics:

> *A [who] in the middle of [what moment] would fail to [understand / do / find] ____ if this were gone.*

If you cannot name a concrete user, a concrete moment, and a concrete failure — the element goes.

**Banned justifications.** These are not value claims. If your reason reduces to one of these, the element fails:

- adds polish, warmth, depth, richness, visual interest
- makes it feel premium / modern / trustworthy / alive
- balances the composition (unless you can name the imbalance and what it costs the user)
- fills the space
- it's expected / every product has one

## Step 3 — Apply the derived rules

These follow from the question; they catch most real cases.

- **Duplicate value → cut one.** Two elements delivering the same value in one viewport: the weaker goes. An icon beside a label that already says "Settings." An eyebrow above a heading that repeats the heading. A subhead restating the headline in more words.
- **Value borrowed from a decoration → fix the hierarchy, don't keep the decoration.** If an error is only findable because of a red glow, the value belongs to *findability*, not to the glow. Note it and hand the hierarchy fix to `design-critic-loop`.
- **Reinvented native controls → the burden is on the custom version.** A custom select, checkbox, date picker, tooltip, or scrollbar must deliver value the platform's own control does not. It almost never does, and it costs accessibility and familiarity. Revert to native.
- **Stacked treatments → keep the one carrying the value.** Border + background + shadow on the same container are three signals doing one job.
- **Off-scale values → not a value question, just wrong.** Spacing, type sizes, and radii that aren't on the scale get corrected, not debated.

## Step 4 — Run the suspect list

These are the high-frequency offenders. They are **not** delete-on-sight — run each through Steps 1–2. Most will fail; some won't.

- Glow, bloom, and blur behind hero elements
- Meaningless background gradients — especially purple→indigo, blue→cyan, dark-slate mesh
- Animated gradient blobs, aurora backgrounds, particle fields
- Drop shadows at more than one elevation level
- Gradient or accent-colored spans inside headlines
- Emoji standing in for icons
- Badges and pills stating the obvious ("New", "AI-powered")
- Nested cards — a card inside a card inside a section
- Three-adjective marketing strings ("fast, simple, and powerful")
- Wrapper elements existing only to hold padding
- Everything centered — centering is a decision, not a default

## Procedure

1. **Screenshot before**, in every state that matters — empty, loaded, error, first-run, dark mode.
2. **Judge each element in the state where it would matter most.** Helper text and empty states look useless on the happy path and are sometimes the whole experience on first run. Evaluating them only on a populated screen is how you delete something a user needed.
3. **Verify by deleting.** Once an element has failed Steps 1–2, actually remove it and look. If the design gets worse, you misjudged the class — restore it and name the class correctly. The burden of proof stays on keeping.
4. **Consolidate the survivors:** type scale to 3–4 sizes, palette to 2–3 colors plus neutrals, spacing to one scale, elevation to 2 levels.
5. **Screenshot after.** Show the user before and after side by side.

## What this pass cannot do

Subtraction cannot see missing value. If a state has no way to recover from an error, or a first-run screen tells the user nothing, that is a real defect this pass will walk straight past. Note it and hand it to `design-critic-loop` — do not fix it here.

## Reporting

Report: what was removed and how many elements; which removals were judgment calls and why; anything kept that looked like a trope but passed the value test, with the justification. If nothing was removed, say so plainly — that is a real result, not a failure.