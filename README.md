# discussion-to-html

A Claude Code skill that transforms conversation discussions, design proposals, and thinking frameworks into beautiful single-page HTML documents.

## What it does

This skill takes the output of a conversation — a framework, product logic, creative concept, or design decision — and turns it into a polished, visually structured HTML page.

It is **not** a text formatter. It's a **thinking visualizer**: it extracts the logical structure from your discussion, selects the right visual pattern for that structure, and produces a page where readers can grasp the hierarchy and flow at a glance.

## Trigger phrases

Use this skill when the user says things like:

- "把我们讨论的内容做成页面"
- "帮我整理成 HTML"
- "做一个漂亮的说明页"
- "把这个可视化一下"
- "整理成好看的格式"

## How it works

**Step 1 — Extract structure**
Identify the core theme, hierarchy, and information type (parallel / sequential / nested / comparative / definitional).

**Step 2 — Choose visual style**
Match the content's nature to a visual language: structured for frameworks, playful for creative concepts, code-like for technical content.

**Step 3 — Build HTML**
Semantic structure, CSS variable color system, Google Fonts (no Arial/Inter/Roboto), staggered entry animations, responsive layout.

**Step 4 — Quality check**
Verify information hierarchy, visual pattern match, typographic personality, animation, and a closing summary module.

## Design standards

- Fonts: always import from Google Fonts — no generic system fonts
- Colors: CSS variables, dominant-color palette, non-white background
- Animation: staggered `fadeUp` on section entry, hover feedback
- Layout: asymmetry and white space are encouraged; cookie-cutter card grids are not

## Installation

Place `SKILL.md` in your Claude Code skills directory, or reference it via your `settings.json`.

## License

MIT
