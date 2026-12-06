# Design

## Sitemap and wireframes
Single-page editorial layout anchored by `#intro`, `#education`, `#subjects`, `#activities`, `#projects`, `#plans`, `#contact`, and `#privacy`. Desktop uses a two-column magazine spread; `375px` mobile stacks spreads vertically with a collapsible menu (`data-testid="menu"`) and zero horizontal overflow.

## UML diagrams
Sequence and component diagrams are stored in `docs/diagrams/sequence.mmd` and `docs/diagrams/component.mmd`.

## Architecture and page structure
Standalone `src/index.html` containing semantic sections (`data-section`), responsive CSS (`@media` breakpoints), and client-side JS for localization and scroll/interaction behavior.

## Navigation
Top navigation bar with section anchor links and mobile drawer toggle (`data-testid="menu"`).

## Language switching
Client-side dictionary switching `kk`, `ru`, `en`, and `ja` via `data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"`, and `data-testid="lang-ja"`, updating `document.documentElement.lang`.

## Storage
No server database or `localStorage` secrets; state is held in memory during the session.

## Design decisions and trade-offs
Custom inline SVGs replace external photo/thumbnail URLs to avoid broken links, third-party faces, and copyright issues. Single-file `src/index.html` simplifies static HTTPS hosting at the cost of larger inline HTML size.

## Reused components
Shared translation keys (`data-i18n`), interactive mood/subject/vinyl handlers, and scroll-tracking cat animation inside `src/index.html`.
