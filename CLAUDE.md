# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`codex-guide` is a single-page static information guide about OpenAI Codex, written in Japanese. All content is sourced exclusively from official OpenAI documentation (public APIs, Help Center, Developers portal). There is no build step, no framework, and no external dependencies.

## Serving Locally

```bash
python3 -m http.server 8000
# or
npx serve .
```

Open `http://localhost:8000/index.html` in a browser.

## Architecture

The entire project is one file: `index.html` (666 lines). It contains all HTML structure, CSS (in a single `<style>` block), and content inline — no external stylesheets, no JavaScript, no assets.

**CSS design system (CSS custom properties defined in `:root`):**
- Color tokens: `--bg`, `--surface`, `--accent` (teal, `#0f766e`), `--text`, `--muted`, `--border`
- Layout utilities: `.span-4`, `.span-6`, `.span-8`, `.span-12` (12-column CSS grid)
- Component classes: `.card`, `.notice`, `.tag`, `.timeline-item`, `.summary-list`, `.source-note`
- Responsive breakpoint: `@media (max-width: 860px)` collapses grid to single-column

**Page structure (top to bottom):**
1. Hero — title, metadata, source attribution notice
2. Summary grid — 3 cards (conclusion, overview, summary)
3. Usage locations table — where Codex is accessible (Web/App/CLI/IDE/GitHub)
4. Latest updates — `.timeline-item` list of recent changes
5. Pricing & rate tables — credit costs per model
6. Security & management — feature tables
7. Use case lookup table
8. Footer — 13 source links to official OpenAI pages

## Content Conventions

- **All content must cite official OpenAI sources only.** Never add information from unofficial or speculative sources.
- Each section has a `.source-note` element listing the specific OpenAI pages used.
- Features in research preview are explicitly labeled as such (distinguish from GA features).
- The exclusions list (what's deliberately NOT covered) is intentional — do not remove it.
- Typography: system fonts with Japanese fallbacks (`"Hiragino Sans"` in the stack).

## Making Changes

Since there is no linting or testing infrastructure, validate changes by opening the file in a browser and checking:
- Responsive layout at narrow viewport (< 860px)
- Table readability on mobile
- All external links use `target="_blank" rel="noopener"`
- Heading hierarchy remains logical (`h1` → `h2` → `h3`)
