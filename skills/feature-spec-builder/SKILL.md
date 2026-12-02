---
name: feature-spec-builder
description: >
  Builds two canonical documents for a Cachette feature: a product/UX wiki page and
  a detailed engineering feature spec, then runs an adversarial grill review to surface
  and resolve every underspecified behavior, contradiction, and edge case — one gap at
  a time — and files GitHub issues for confirmed implementation gaps. Use this whenever
  Megan asks to "document a feature", "spec out X", "create docs for X", "build out
  the wiki and spec for X feature", "make a thorough spec for X", or says a feature
  has frequent bugs and needs better documentation. Also proactively suggest it when
  working on any feature that lacks a wiki page or engineering spec in the vault.
---

# Feature Spec Builder

Produces two definitive documents for a Cachette feature, then firms them up through
adversarial grill review. The goal is to give Claude Code a single authoritative
reference before touching feature code — so implementation stays true to product intent.

## What you'll produce

**Document 1 — Wiki page** (`CachetteVault/Cachette/wiki/product/[Feature].md`)
- Product/UX definition: purpose, all behavior variants, layout, interactions, design decisions
- Audience: product + engineering
- Concise enough to read in one sitting; links to the engineering spec for detail

**Document 2 — Engineering spec** (`CachetteVault/Cachette/sources/specs/features/[feature].md`)
- Bridge between the wiki and implementation
- Covers data sources, derivation logic, state machine, all component variants,
  edge cases, realtime behavior, named invariants
- Defines *what must be true* — does NOT name specific files or functions

---

## Step 0: Read vault context first

Before writing anything:
1. Read `../CachetteVault/Cachette/me.md` — Megan's preferences and how to work with her
2. Read `../CachetteVault/Cachette/wiki/index.md` — what wiki pages already exist
3. Read `../CachetteVault/Cachette/sources/index.md` — existing specs and plans
4. If a wiki page for this feature already exists, read it
5. Read the relevant gotchas file in `ShopWithMe/docs/reference/gotchas/` for this feature's domain

---

## Step 1: Gather source material

Don't start writing until you've read everything relevant:

- **User-provided files**: if Megan shares a zip, design handoff, or prototype files, read them first — they often contain the canonical design intent
- **Existing plans/specs**: search `../CachetteVault/Cachette/sources/` for any plans or specs touching this feature
- **Codebase**: grep for the feature's key stores, components, and routes; read 2-3 key files to understand what's actually implemented vs. intended
- **Product spec**: check `ShopWithMe/docs/product-spec.md` for phase/task context

If it's unclear whether Megan has source files, ask before grepping the codebase cold.

---

## Step 2: Write the wiki page

**Location:** `CachetteVault/Cachette/wiki/product/[Feature].md`

**Frontmatter:**
```yaml
---
type: feature
status: current
updated: YYYY-MM-DD
sources:
  - sources/specs/features/[feature].md
  - [any relevant plans or specs]
---
```

**Required sections:**

- **Purpose** — Why this feature exists. The user intent it surfaces. 1–3 paragraphs.
- **What [Feature] Does** — All behavioral variants (e.g., event types, card types, modes). For each: what triggers it, what it shows, what user intent it surfaces.
- **Layout** — Structural anatomy; shared chrome; how components relate visually.
- **Interactions** — What happens when users tap/click. Where things navigate.
- **Key design decisions** — Rationale for non-obvious choices. Include "why not" when relevant.
- **Evolution history** — Brief timeline of major redesigns, labeled by month/year.
- **Related features** — Wiki cross-links using `[[Feature Name]]` syntax.

**Tone**: concrete, not vague. Every section should be specific enough that a new engineer could build the right thing without guessing.

---

## Step 3: Write the engineering spec

**Location:** `CachetteVault/Cachette/sources/specs/features/[feature].md`

**Frontmatter:**
```yaml
---
type: feature-spec
feature: [Feature Name]
status: current
updated: YYYY-MM-DD
wiki: wiki/product/[Feature].md
gotchas: ShopWithMe/docs/reference/gotchas/[domain].md
---
```

**Opening scope note:** State that this is a behavior spec — it defines what must be true, not which files implement it.

**Required sections:**

1. **What [Feature] Is** — 1-page summary: what appears, what doesn't, the core contract
2. **Data Sources and Derivation** — Tables queried; trigger conditions for each event/state; grouping rules; derived fields with exact logic (not "approximately" or "roughly")
3. **State Machine** — All top-level states (loading, empty, error, loaded/active) with transitions and what each state renders
4. **Realtime Behavior** (if applicable) — Subscription events; own vs. friend activity routing; update handling; single-handler-per-channel constraint
5. **Component Variants** — One subsection per card/screen/type, each covering: verb/header, body anatomy, footer, interactions (every tap target), edge cases (missing data, single item, error)
6. **Navigation contracts** — Where every CTA and tap goes; deep-link format
7. **Engagement / secondary features** — Reactions, comments, saves, etc. (as applicable)
8. **Edge cases and defensive behavior** — Layering/z-index, hit target conflicts, keyboard handling, rendering outside scroll containers
9. **Named invariants** — 5–15 numbered rules that must always hold; cross-reference to gotchas file

**Marking gaps:**
- When codebase verification shows a behavior isn't implemented, mark it:
  `> **⚠ Implementation gap (verified YYYY-MM-DD):** [what's wrong; what file; what should be true]`
- When a design decision is locked and must not be revisited:
  `> **Locked decision:** [what; why]`

---

## Step 4: Update vault metadata

After both documents are written:

1. **`wiki/index.md`** — update the feature's entry to reference the engineering spec path
2. **`sources/index.md`** — add entry under `## specs/features/` with: path, status, one-liner
3. **`wiki/log.md`** — append:
   ```
   ## [YYYY-MM-DD] ingest | [Feature] wiki page + engineering spec created
   - [2–3 bullet summary of what was created and why]
   ```

---

## Step 5: Adversarial grill review

This is the most important step. Read both documents as a skeptical engineer who will implement the feature from them alone, and find every place where you'd have to guess.

### How to run the grill

**Phase 1 — Catalog all gaps silently.** Don't ask yet. Look for:
- Underspecified behavior (what happens when X? which Y gets priority? what's the fallback?)
- Contradictions between the wiki page and the spec
- Missing edge cases: empty states, error states, race conditions, concurrent users, offline
- Behaviors implied by the codebase that contradict what's documented
- Ambiguous derivation logic (sort order, grouping, tie-breaking)
- Missing realtime routing decisions (own vs. friend? INSERT vs. UPDATE?)
- Navigation destinations that are unspecified or vague ("opens a view")
- Rendering constraints that need a prescribed mechanism (portals, modals, z-index)

**Phase 2 — Report the count, then ask one gap at a time.** Say:
> "Adversarial review complete. Found N material gaps. Grilling one branch at a time — resolving in dependency order."

For each gap:
- State the gap and why it matters to implementation
- Where you have a clear recommendation, give it with brief rationale (don't just ask open questions)
- Ask a focused question — binary or forced-choice is better than open-ended
- Wait for the answer. Do not proceed to the next gap until answered.

**Phase 3 — After each answer:**
- Update the relevant section of the spec and/or wiki immediately
- If the answer reveals a behavior that isn't implemented, verify in the codebase and mark as `⚠ Implementation gap`

### What makes a gap worth asking

Good gaps: two reasonable engineers would make different choices; the spec could lead to a wrong implementation; the behavior depends on a product decision. Avoid: obvious from context, pure styling/copy bikeshedding, theoretical edge cases that won't occur in practice.

### Gap ordering heuristic

Ask in this order when possible:
1. Data model and derivation logic (foundation for everything else)
2. Visibility/access rules (who sees what)
3. Lead/hero selection logic
4. Navigation destinations
5. Own vs. friend activity routing
6. Failure modes and error handling
7. Rendering contracts (portals, scroll behavior)

---

## Step 6: File GitHub issues for implementation gaps

For each confirmed implementation gap (behavior specified but not yet implemented):

```bash
gh issue create \
  --title "bug: [concise description of what's wrong]" \
  --label "bug" \
  --body "## Summary
[1-2 sentences on what's wrong]

## Expected behavior
[what the spec says should happen]

## Current behavior
[what the code actually does, with file reference]

## Reference
[vault spec path + section]"
```

After filing:
- Add the issue URL to the `⚠ Implementation gap` note in the spec
- Append a final log entry to `wiki/log.md`:
  ```
  ## [YYYY-MM-DD] decision | [Feature] grill review — N gaps resolved, M bugs filed
  - [key decisions made]
  - Bugs filed: #N (description), #M (description), ...
  ```

---

## Quality checklist before calling docs done

- [ ] Every tap target has a defined destination
- [ ] Every state has defined content (loading skeleton, empty, error)
- [ ] All derived fields have exact derivation logic (no "approximately")
- [ ] All sort orders are explicit
- [ ] Own vs. friend activity routing is defined for all realtime events
- [ ] Lead/hero selection logic handles all tie cases
- [ ] Edge cases for each component variant are covered
- [ ] Implementation gaps are marked with `⚠` and filed as GitHub issues
- [ ] Vault index, sources index, and log are all updated
