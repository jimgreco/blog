# Design principles: the blog

Draft from `app/globals.css` and `CLAUDE.md`. Correct anything that is wrong.

## Visual system

- Dark, inspired by Daring Fireball. `--bg #1c1c1c`, `--surface #252525`, `--border #333`, `--text #d4d4d4`, `--text-muted #777`, links `--link #8cb8d0` with `--link-hover #aed0e8`, accent `--accent #5d8562`.
- Body text is serif (`--font-serif`: Georgia, "Times New Roman"). Interface labels use `--font-sans`; code uses `--font-mono`.
- Plain CSS. No Tailwind, no component library.

## Patterns

- A single reading column with generous line height.
- Link posts point outward: the title goes to the external URL.
- Dates and post type are quiet metadata, never louder than the title.
- The admin editor has two tabs, write and preview, and the preview uses the public styles.

## Rules

- Do not add images, icons or color for decoration.
- Links must look like links.
- Every page must read well on a phone with no horizontal scrolling, including code blocks and tables.
