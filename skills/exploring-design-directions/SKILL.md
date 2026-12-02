---
name: exploring-design-directions
description: "Generate genuinely divergent visual directions before building a design. Use at the start of any UI, landing page, mockup, poster, deck, or brand exploration, and when an existing design feels generic, templated, or \"AI default.\" Not for critiquing or polishing a design that already exists."
---

# Exploring design directions

Models are next-token predictors. Asked for "a landing page," they converge on the same safe output: indigo gradient, centered hero, Inter, three feature cards, glassmorphic panels. Asking for "something unique" does not fix this — that request has a predictable completion too. Variety has to be forced structurally.

## Rule: never build the first idea

Do not write a line of layout code or place a single artboard until at least 5 distinct directions exist and the user has reacted to them.

## Step 1 — Force divergence with a seed

Two methods. Use B by default; use A when the user wants pure surprise.

**A. Random seed string.** Run a shell command to produce entropy the model did not pick:

    openssl rand -hex 24

Then: "Interpret this string as a creative brief. Derive color scheme, layout system, typography, texture, and motion feel from it. Do not explain the mapping — commit to the direction."

The string carries no meaning. It works only as a randomizer that knocks the model off its modal answer. If the result is incoherent, do not defend it — reroll.

**B. Random draw across explicit axes.** More controllable and reproducible. Pick one value per axis at random — use `shuf` or a python one-liner so the choice is not the model's:

- **Era/medium:** Swiss print · 90s CD-ROM · risograph · terminal/TUI · editorial magazine · pixel art · blueprint · claymation · brutalist web · art deco
- **Layout:** strict grid · radical asymmetry · single column with huge type · isometric scene · split screen · collage · card wall · full-bleed image with overlay
- **Color:** monochrome + one accent · high-contrast duotone · muted earth · neon on near-black · newsprint (paper + ink) · pastel with hard shadows
- **Type:** one grotesque at three sizes · serif display + mono body · all-caps condensed · single variable family across weights
- **Texture:** flat · paper grain · halftone · glass · hand-drawn · photographic

Reject any draw that reproduces the default (indigo gradient + centered hero + rounded cards). Reroll instead of rationalizing.

## Step 2 — Write ambitious briefs, not neutral ones

Neutral briefs produce neutral output. Every direction names a specific inspiration, not an adjective.

- Weak: "a clean, modern landing page for a productivity app"
- Strong: "a landing page for a productivity app as a pixel-art video game menu screen — sprite icons, chunky START button"
- Strong: "an isometric 3D city where each neighborhood is a product feature"
- Strong: "a radically asymmetric editorial layout that breaks the grid on purpose — body text runs off the left edge"

"Bold," "clean," "modern," "sleek," "premium" are not directions. Cut them from every brief.

## Step 3 — Three passes with the user

1. **List, don't build.** Produce 8–12 one-line concepts. No detail, no code, no images — one sentence each, scannable in 30 seconds.
2. **Visualize the shortlist.** The user picks 2–3. Build those at low fidelity — enough to react to, not to ship. Ask what pulled them in and what repelled them, in their words.
3. **Refine into a build brief.** Convert the reaction into an explicit brief: the direction, the axes now locked, the axes still open. Then build.

Do not collapse these into one step. The value is in the user's reaction between passes.

## Output contract

Before building, state in three lines: the chosen direction, what makes it non-default, and what would make it fail. Then build, and hand off to `design-critic-loop`.

## Tool notes

- **Claude Code:** run seed commands with Bash. Build each direction as a separate HTML file or component variant so they can be diffed and compared side by side.
- **Claude Design:** each direction is its own artboard on the canvas, so the user can pan across them and compare directly.