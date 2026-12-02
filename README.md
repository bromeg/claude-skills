# claude-skills

Custom Claude skills for product and design work.

## Skills

| Skill | Use it to |
|---|---|
| [`exploring-design-directions`](skills/exploring-design-directions/SKILL.md) | Generate 5+ divergent visual directions before building anything |
| [`design-critic-loop`](skills/design-critic-loop/SKILL.md) | Score a design with a context-free, screenshot-only critic; iterate until it clears the bar |
| [`design-subtraction-pass`](skills/design-subtraction-pass/SKILL.md) | Remove every element that can't justify its value to a user in a specific moment |
| [`grill-me`](skills/grill-me/SKILL.md) | Stress-test a plan or design one decision branch at a time |
| [`feature-spec-builder`](skills/feature-spec-builder/SKILL.md) | Write a product wiki page + engineering spec, run an adversarial gap review, file issues for gaps |

Design skills chain in this order: **explore → critique loop → subtraction pass**.

`feature-spec-builder` is currently written for one project (Cachette). Vault paths and repo names need adapting before use elsewhere.

## Install

**Claude Code:** copy a skill folder into `~/.claude/skills/` (personal) or `.claude/skills/` (per project).

```bash
cp -r skills/grill-me ~/.claude/skills/
```

**Claude.ai:** zip a skill folder (the folder itself, containing `SKILL.md`) and upload it under Settings → Capabilities → Skills.

## Structure

```
skills/
  <skill-name>/
    SKILL.md      # frontmatter (name, description) + instructions
```
