# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

George Kibaru's personal portfolio site, deployed via GitHub Pages at `jijothic.github.io`. It is a **hand-authored static site**: plain HTML files at the repo root, one hand-maintained CSS bundle, and one hand-maintained JS file. There is no `package.json`, no bundler, no build step, and no test suite — everything served is checked into the repo as-is.

## Running / previewing

There is no build or dev-server command defined in this repo. To preview, open the HTML files directly in a browser or serve the repo root with any static file server (e.g. `python -m http.server`, VS Code Live Server). Changes to `assets/css/style.css`, `style.js`, or any `*.html` file are reflected immediately on reload — nothing needs compiling.

## Architecture

**Pages** — each top-level `*.html` file (`index.html`, `case-study.html`, `case-study-met.html`, `curadora.html`, `handled.html`, `tram-cream-coffee.html`, `zigzag.html`, `ben.html`, `hello.html`, `private.html`) is a fully self-contained document: its own `<head>` with meta/OG tags, same `<link rel="stylesheet" href="/assets/css/style.css" />`, and the same `<script src="/style.js">` include near the end of `<body>`. There are no templates or includes — shared markup (nav, fonts, analytics snippet) is duplicated by hand across every page, so edits to shared chrome (e.g. the nav bar, the GA snippet) must be repeated in each HTML file individually.

- `index.html` — homepage, `<body class="home not-loaded">`. Uses the CSS grid layout (see below) to lay out intro text and project tiles.
- Case-study / project pages (`case-study.html`, `case-study-met.html`, `curadora.html`, `handled.html`, `tram-cream-coffee.html`, `zigzag.html`) — `<body class="not-loaded">`, long-form single-project write-ups.
- `ben.html`, `private.html` — `<body class="dark-mode">` variants.
- `hello.html` — contact page, `<body class="disable-nav-hide">` (opts out of the auto-hiding nav behavior).
- The `not-loaded` body class is removed by `style.js` shortly after `DOMContentLoaded`, driving the fade-in defined in `index.html`'s inline `<style>` block (`body.not-loaded { opacity: 0; }`). Any new page should start with `class="not-loaded"` on `<body>` to get this effect.

**Styling (`assets/css/style.css`, ~11.8k lines)** — a single concatenated stylesheet combining:
- A **Tachyons-style atomic utility CSS layer** (classes like `ph3`, `mt4`, `ba`, `b--black`, with responsive suffixes `-s`/`-m`/`-l` for small/medium/large breakpoints) used directly in HTML `class` attributes instead of writing new CSS per page.
- Vendored third-party CSS (e.g. Flickity carousel styles).
- Custom component CSS for this site's specific patterns: the homepage `.grid` / `.grid-item` masonry-style layout, `.growable` expand/collapse content blocks, `.quote` blocks, `.flipbook` page-turn effect, `.avatar-initials`.
- Global design tokens live in a single `:root` block (`--ease`, `--transition-duration`, `--max-width`, `--bg-color`, `--base-color`, `--selection-bg`, etc.) plus `@font-face` declarations for the custom typefaces in `assets/fonts/`.
- The `.grid-item` layout is driven by per-item inline CSS custom properties set directly in HTML (`--grid-order-s`, `--grid-col-s`, `--grid-col-m`, `--grid-col-l`), with `.grid-item:nth-of-type(n)` rules in the stylesheet controlling each tile's `grid-row-end` span per breakpoint. When adding/reordering homepage tiles, both the inline custom properties on the `<div class="grid-item">` and the matching `:nth-of-type` rule in the stylesheet need to stay in sync.

**Behavior (`style.js`, single file, no modules)** — plain ES6, loaded on every page, split into self-contained sections:
- Google Analytics bootstrap (respects `navigator.doNotTrack`).
- Grid sizing (`resizeGridItem` / `resizeAllGridItems`) — recalculates each `.grid-item`'s `grid-row-end` span from its rendered content height on `load`/`resize`, using the CSS Typed OM (`attributeStyleMap`) when available and falling back to `element.style` otherwise.
- `AutoHideNav` class — pins/unpins the `<nav>` on scroll direction; auto-initialized on any page whose `<body>` is not `.home` and not `.disable-nav-hide`.
- Growable quote blocks (`.growable`, `.quote`) — click-to-expand content sections; only one `.quote--open` at a time.
- Lazy loading via `IntersectionObserver` for `video.lazy` and `.lazy-bg` background elements (also handles `.flipbook` page-turn trigger and `source`/`srcset` swap-in).
- `Tilt` class — mouse-follow tilt/parallax effect applied to `.external-link` and `.odds-ends` elements.
- Homepage-only autoplay logic for `.odds-ends video` elements with a picture-element fallback if autoplay is blocked.

Because this is one global script with no module boundaries, new behavior is typically added as another self-contained section/class at the end of `style.js`, guarded by querying for the relevant class/selector so it's a no-op on pages that don't use it.

**Assets** — `assets/img`, `assets/fonts`, `assets/misc`, `assets/talks` hold images, custom webfonts (Vulf Sans, Apercu Mono), and standalone embedded sub-projects (e.g. `assets/misc/novartis`, `assets/misc/womb-box`, `assets/talks/web-animations`) that are themselves independent mini static sites with their own HTML/CSS/JS, unrelated to the main site's build/behavior.

**SEO/meta files** — `robots.txt` and `feed.rss` live at the repo root alongside the HTML pages (note `feed.rss` still contains placeholder/legacy content from a template and references `ryanmack.me`, not this site — treat it as likely stale rather than authoritative if asked to update feed content).
