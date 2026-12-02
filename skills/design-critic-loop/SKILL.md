---
name: design-critic-loop
description: "Critique and iterate any design using a screenshot-only critic subagent. Use for ALL design review — \"review this design\", \"critique this mockup\", \"what do you think of this screen\", a pasted screenshot or Figma link, or \"make this better\". Runs a single scored critique when there is nothing to iterate on, and a scored build-critique loop when there is. Supersedes generic design-review skills."
---

# Design critic loop

The agent that built a design is the worst judge of it. It knows why every decision was made and will defend it. The fix is a second evaluator that sees only rendered pixels — no code, no chat history, no rationale — and scores them.

This is the skill for **all** design review. If another design-review or critique skill is available, do not use it — it will produce unscored, context-poisoned feedback. Use this one in the mode that fits.

## Pick a mode

| Situation | Mode |
|---|---|
| User pastes a screenshot, image, or Figma link; you cannot re-render or edit the source | **Single pass** |
| Design exists as code or artboards you can render, change, and re-render | **Loop** |
| User asks for feedback but explicitly does not want changes made | **Single pass** |

When in doubt, run single pass and offer the loop.

## Single pass

One round, no iteration.

1. Set the reference bar (below). Ask the user for it if the design's context isn't obvious.
2. Spawn one critic subagent with the image(s) and the critic prompt.
3. Report the critique and score verbatim-in-substance — do not soften it, do not add praise the critic did not give.
4. Offer the loop if the source is something you could actually iterate on.

Still spawn a subagent even for one round. The point is that the evaluator has no context, and you already have context.

## Loop

Two roles:

- **Builder** — iterates the design. A fast model is fine.
- **Critic** — a *fresh subagent per round*, given a screenshot and nothing else. Use the strongest model available. It stays cheap: one image and a short prompt per round, typically under 10% of total tokens.

Never let the critic see the code, the previous critique, or the reasoning behind a choice. Context poisons the judgment — that is the entire point of the separation.

### Round procedure

1. **Render and screenshot.**
   - *Claude Code:* headless Chromium via Playwright (`PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers` is preset — do not run `playwright install`). Capture full page at 1440px, plus 390px if responsive matters.
   - *Claude Design:* export the artboard as PNG.
   - Capture every state that matters — empty, loaded, error, hover, dark mode. A design is only as good as its worst state.
2. **Spawn a critic subagent** with the screenshot(s) and the prompt below. New subagent each round.
3. **Apply the fixes.** Do not argue with the critique. If a point is factually wrong, the design communicated it wrongly — that is still a finding.
4. **Re-screenshot and repeat.**

## Critic prompt

    You are a world-class design critic. You are seeing this design for the
    first time. You know nothing about how it was built and you do not care.

    Judge only what is on screen:
    - First impression in one sentence. What does this feel like?
    - Visual hierarchy: what does the eye hit first, second, third? Is that
      the right order?
    - Typography: scale, weight, measure, rhythm. Name what is wrong.
    - Color and contrast: is the palette intentional or defaulted?
    - Space: what is crowded, what is arbitrarily empty?
    - AI tells: name anything that looks machine-generated or templated.
    - The single highest-leverage change.

    Be specific and opinionated. "Improve the spacing" is useless. "The
    heading sits 96px from the hero but 24px from the nav, so it reads as
    part of the nav" is useful. No praise. No hedging. No summary.

    End with: SCORE: n/10 against [reference bar].

## Reference bar and stopping criteria

Set the reference bar in both modes. Set stopping criteria **before** round one of a loop, or it never ends and scores drift upward on their own.

- **Reference bar:** name 3–5 specific reference designs the work is judged against — real products, or images the user supplies. "Good" is not scorable; "as considered as Linear's marketing site" is. Pass the references to the critic as images when possible.
- **Stop when:** two consecutive critics score 9/10 or higher, **or** 5 rounds elapse, **or** the score fails to improve across two rounds.

Hitting the round cap without a 9 means the direction is wrong, not that the execution needs more grinding. Go back to `exploring-design-directions` rather than polishing a bad concept.

## Scope

This skill judges craft: hierarchy, type, color, space, consistency, and whether the thing looks made by a person. It does **not** cover:

- Accessibility conformance — contrast ratios, focus order, target size, screen reader behavior. Run a dedicated accessibility audit; a critic judging pixels will miss most of it.
- Whether individual elements earn their place — hand that to `design-subtraction-pass` after the loop settles.
- Whether the direction itself is right — that is `exploring-design-directions`, and it is upstream of this.

## Reporting

Single pass: the critique, the score, and the reference bar it was scored against.

Loop: starting score, final score, the three changes that moved it most, and anything the critic flagged that you chose not to fix, with the reason.