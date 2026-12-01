# Polishing page interfaces — better-ui (Arabic + English)

An Arabic and English translation of the skill **better-ui**, which polishes page surfaces and icons with exact values: border radius, optical alignment, shadows and icon states.

> **Attribution:** The original skill is by **Jakub Krehel**, from the repository <https://github.com/jakubkrehel/skills>, under the MIT License (13,140 stars for the collection as of 1 December 2026). This is an unofficial community translation, not affiliated with the author and not endorsed by them.
>
> **Note:** This is a third-party skill. Review its files before installing, and install it only if you are comfortable with its source.

Sibling skill: **better-motion** (interface motion) — translated in the repository [better-motion-ar-en](../better-motion-ar-en/) — completes this one: this skill covers surfaces and icons, that one covers motion and transitions.

## What the skill does

Once the underlying interaction on a page is sound, this skill polishes the visual details with exact, not approximate, values:

- **Concentric radius:** the outer radius equals the inner radius plus the padding plus the border width (for example 12 + 8 = 20px).
- **Optical alignment:** `2px` less padding on a button's icon side, and the play triangle shifted toward its point.
- **Shadows for elevation, borders for structure:** layered transparent shadows instead of borders that only create depth, with a transparent border preserving the edge in forced-colors mode.
- **Image outlines:** a `1px` outline in pure black in light mode and pure white in dark mode, with no tinted fringe on the edge.
- **Sound hover:** hover effects only behind `@media (hover: hover)`, so they never stick on touch.
- **Contained scroll:** `overscroll-behavior: contain` inside dialogs and menus, so the page behind never scrolls.
- **Icons:** stroke weight tracking the text weight (from `1.5px` at 400 to `2.5px` at 700), and one SVG recolored with `currentColor` per state.

## Why it helps an Arabic-speaking user

- **RTL rules ready made:** the skill states which icons mirror under `dir="rtl"` (navigation arrows and directional glyphs) and which stay as they are (logos, checkmarks, playback) — directly useful for fully Arabic pages, and it prevents common mirroring mistakes.
- **Precision without guessing:** every value is an exact number (for example the outline at `oklch(0 0 0 / 0.1)`, not `0.15`), so pages come out consistent instead of "roughly fine".
- **Polish that breaks nothing:** the skill states plainly that a polish finding never outranks a broken interaction, and that a deliberate project convention is a preference, not a fault.

## Installation steps (verified)

Manual install of the Arabic version (or the English one — pick one):

```bash
mkdir -p ~/workspace/custom-skills/better-ui
cp SKILL.ar.md ~/workspace/custom-skills/better-ui/SKILL.md
cp -r ar ~/workspace/custom-skills/better-ui/
```

For the English version:

```bash
mkdir -p ~/workspace/custom-skills/better-ui
cp SKILL.en.md ~/workspace/custom-skills/better-ui/SKILL.md
cp -r en ~/workspace/custom-skills/better-ui/
```

Note that the links to supporting files inside each version point at its own folder (`ar/` or `en/`), so copy the folder together with the skill file. The original skill is also available as part of the collection via `npx skills add jakubkrehel/skills`, as the author's repository documents.

## Test result (1 December 2026)

**Pass — the values applied to a test page match the skill's exact values.**

What was verified:

- A test HTML page written by the translator (`~/workspace/muse-skills-test/install-test/better-ui-test.html`) was built, and the translated version's rules were applied to it.
- A purpose-written check script verified 12 values on the page, all matching: outer radius 20px = inner 12px + padding 8px, shadow ring `oklch(0 0 0 / 0.06)` and hover `oklch(0 0 0 / 0.08)`, image outline `oklch(0 0 0 / 0.1)` with a `1px` outline and `-1px` offset, optical nudge 16px versus 14px (a `2px` difference), the hover gate `@media (hover: hover)`, `overscroll-behavior: contain`, the transparent border `border: 1px solid transparent`, icon strokes `1.5px`, `2px` and `2.5px` with `currentColor`, and the absence of any hex or palette outline color.
- The eight translated files (the skill plus `surfaces.md`, `icons.md` and `reporting.md` in Arabic and English) were checked for the same exact values, the author attribution and frontmatter at the top of each skill file — result: pass.

What was not tested: pixel rendering in a live browser (the check parses the values applied on the page; no rendered screenshot was taken).

## Files

| File | Contents |
| --- | --- |
| `SKILL.ar.md` | The full Arabic translation of the skill (links point to `ar/`) |
| `SKILL.en.md` | An English wording written by the translator, with the same instructions and values (links point to `en/`) |
| `ar/surfaces.md` | Surface recipes in Arabic (radius, alignment, shadows, image outlines) |
| `ar/icons.md` | Icon recipes in Arabic (stroke, states, RTL) |
| `ar/reporting.md` | The severity ladder and review format in Arabic |
| `en/surfaces.md` | Surface recipes in English |
| `en/icons.md` | Icon recipes in English |
| `en/reporting.md` | The severity ladder and review format in English |
| `README.md` | The Arabic version of this file |
| `README_EN.md` | This file (English) |
| `LICENSE` | The MIT License with the original author's copyright line (Jakub Krehel) |
| `VIDEO_BRIEF.md` | A ready brief for a short introductory video |

The original source for comparison and review: <https://github.com/jakubkrehel/skills> — the skill lives in `skills/better-ui/`.

## Video: how to download the skill

A tutorial video showing how to download and install the skill step by step is coming — its link will be added here when published.

## License

MIT — see the `LICENSE` file. Original copyright: Copyright (c) 2026 Jakub Krehel.
