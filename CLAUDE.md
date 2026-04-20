# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static single-page landing site for **Orbezo's Restobar** (Oxapampa, Perú). The entire site lives in one file: `index.html`. No build tools, no frameworks, no dependencies to install.

**To preview:** open `index.html` directly in a browser, or run any static server:
```bash
python3 -m http.server 8080
```

## Architecture

Everything — CSS, HTML, and JavaScript — is in `index.html`. Structure:

1. **CSS** (lines 12–734): design tokens via CSS custom properties (`--amber`, `--parchment`, `--dark`, etc.) at `:root`, then component blocks in this order: nav → hero → sections → footer → floating UI → scroll reveal → responsive breakpoints.
2. **HTML** (lines 736–988): sections in order: `#hero` → `#historia` → `#ambiente` → `#beer` → `#menu` → `#visita` → footer.
3. **JavaScript** (lines 990–1050): scroll reveal via `IntersectionObserver`, mobile menu toggle, active nav link tracking, scroll-to-top button.

## Design Tokens

Color palette defined at `:root`. Modern browsers get `oklch()` values via `@supports`; fallback hex values are declared first. Primary accent is `--amber` (`#c9862a`). Background alternates between `--parchment`, `--cream`, `--dark`, and `--green` per section.

Fonts loaded from Google Fonts:
- `UnifrakturMaguntia` → `--font-display` (Gothic script, brand/titles)
- `Playfair Display` → `--font-head` (section headings, quotes)
- `Lato` → `--font-body` (body text, nav, labels)

## Placeholder Content

The `#ambiente` and `#menu` sections use placeholder `.ph` / `.icon-ph` divs where real photos should go. The `ambiente-card` elements expect `<img>` tags replacing the `.ph` divs. The `menu-item` elements expect real images replacing `.icon-ph` divs.

WhatsApp link (`https://wa.me/51000000000`) and social links (Facebook/Instagram) use placeholder URLs that need to be updated with real account URLs.

## Responsive Breakpoints

- `≤900px`: menu grid collapses to 2 columns
- `≤768px`: desktop nav hidden, hamburger shown; grids go single-column; historia image hidden
- `≤500px`: all grids single-column; hero CTAs stack vertically
