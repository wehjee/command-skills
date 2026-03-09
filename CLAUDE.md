# CLAUDE.md

## Project Overview

This is a **static single-page documentation site** that compares and explains three Claude extensibility features: **Skills**, **Plugins/Connectors**, and **Commands**. The entire site is a single self-contained HTML file with no build tools, dependencies, or external assets.

## Repository Structure

```
command-skills/
└── index.html    # The entire application — HTML, CSS, and content in one file
```

There are no JavaScript files, package managers, build steps, or external stylesheets.

## Architecture & Key Conventions

### Single-File Design

`index.html` is fully self-contained:

- **CSS** is embedded in a `<style>` block in `<head>` (lines 7–291)
- **HTML** content follows immediately (lines 293–466)
- **No JavaScript** is used — the page is purely static HTML/CSS
- **No external dependencies** — no CDN links, fonts, or images (the logo is an inline SVG)

### CSS Design System

The site uses CSS custom properties defined in `:root` (lines 10–24):

| Variable | Purpose |
|----------|---------|
| `--bg`, `--surface`, `--border` | Layout colors (warm beige palette) |
| `--dark`, `--mid`, `--light` | Text hierarchy |
| `--skills` (`#C96442`) | Orange-red accent for Skills |
| `--plugins` (`#5B7FA6`) | Blue accent for Plugins |
| `--commands` (`#5A7A5E`) | Green accent for Commands |
| `--*-bg` variants | Translucent background tints for badges/pills |

### Page Sections

1. **Nav** — Logo (inline SVG) + "Feature Reference" tag
2. **Hero** — Title, subtitle, eyebrow label
3. **Cards grid** — Three-column overview cards (Skills, Plugins, Commands)
4. **Comparison table** — 15-attribute detailed table with section separators (`tr.sep`)
5. **Footer** — Copyright + link to claude.ai

### CSS Patterns

- `.pill.yes` / `.pill.no` / `.pill.partial` — Status indicators with colored dots (via `::before`)
- `.card.skills` / `.card.plugins` / `.card.commands` — Category-colored card variants
- `@keyframes fadeUp` — Staggered entrance animation on page load
- Mobile breakpoint at `700px` — collapses cards to single column

## Development Workflow

### Making Changes

1. Edit `index.html` directly — there is no build step
2. Open the file in a browser to preview (`open index.html` or use a local server)
3. Commit and push

### No Build/Test/Lint Commands

There are no `package.json`, `Makefile`, or CI configuration files. No commands to run for building, testing, or linting.

## Style Guidelines

- Follow the existing warm, muted color palette (beige/cream tones)
- Use the CSS custom properties — do not hardcode color values
- Maintain the three-category color system (Skills=orange, Plugins=blue, Commands=green)
- Keep everything in the single `index.html` file unless there is a strong reason to split
- Use semantic HTML elements (`nav`, `main`, `section`, `footer`)
- Preserve the responsive design (mobile breakpoint at 700px)
