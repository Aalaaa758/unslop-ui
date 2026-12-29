# unslop-ui

An agent skill for unslopping AI-generated ("vibecoded") dashboards and private web UIs.

`unslop-ui` gives Cursor, Claude Code, and other coding agents a repeatable polish pass: a warm-neutral surface hierarchy, a strict 4px/8px grid rhythm, sentence-case typography, tree-line nested navigation, single-KPI hero cards, three-zone grouped tray cards, and purposeful motion and micro-interactions. Use it when an interface already works but looks generic, cramped, uneven, or noisy.

## What it covers

- Warm off-white sidebar, crisp white canvas, and 1px hairline borders
- Consistent 4px/8px spacing and aligned left edges
- Sentence-case headings with tight tracking and tabular numerals
- Tree-line nested nav, soft active pills, and plain right-aligned counts
- One hero metric per KPI card, with top-right delta pills
- Grouped tray cards with a predictable three-zone anatomy
- Purposeful motion and micro-interactions: staggered entrances, self-drawing charts, hover spotlights, morphing table actions, and live chart scrubbing

The full rules, design tokens, and audit checklist live in [`SKILL.md`](./SKILL.md).

## Install

Copy the skill into a project:

```bash
mkdir -p .cursor/skills/unslop-ui
cp SKILL.md .cursor/skills/unslop-ui/SKILL.md
```

For Claude Code, copy the same file to `.claude/skills/unslop-ui/SKILL.md`.

Or install with the skills CLI:

```bash
npx skills add Aalaaa758/unslop-ui
```

Install globally so the skill is available in every project:

```bash
npx skills add Aalaaa758/unslop-ui -g
```

## Usage

Ask the agent to audit or unslop a dashboard or private web UI. The skill applies when the request is about polishing, refactoring, or redesigning an existing interface.

This repository is a standalone skill repo: `SKILL.md` sits at the root so tools and CLIs can discover it directly.
