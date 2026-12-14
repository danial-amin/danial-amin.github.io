# Design System — Monochrome Gallery & Halftone Corpus

## 1. Visual World

Inspired by European architectural portfolios and monochrome motion studios (`viki-studio.com/en/`, `propagande.studio`, `carmelobisignano.com`, `leandropuca.it`, `loumi.tech`, `beamy.xyz`, `rasa.com/mantle`).

- **Pure monochrome architectural authority** — zero dark-slate SaaS gradients, zero pastel blue buttons, zero green status pills, zero rounded boxed cards, zero 3-column hero stat bars.
- **Two first-class surfaces:**
  - **Light default (Gallery Stone):** `#EAEAE8` ground, `#E0E0DC` surface, `#D1D0CA` tactile stone CTA block, `#1B1B19` charcoal ink, `#43433F` secondary ink, `#5E5E59` metadata ink, `rgba(27, 27, 25, 0.14)` 1px hairlines.
  - **Dark alternate (Studio Obsidian):** `#0B0B0A` neutral obsidian ground, `#141412` surface, `#1F1F1C` tactile stone CTA block, `#ECECE7` chalk ink, `#AEADA6` secondary ink, `#8A8982` metadata ink, `rgba(236, 236, 231, 0.13)` 1px hairlines.
- **Zero decorative color noise:** pure monochrome ink contrast across buttons, links, focus outlines, and halftone canvases.

## 2. Typography

- **Primary Sans & Display:** `Schibsted Grotesk` (variable 400–700). Display words use **regular weight (`400`)** at monumental scale (`clamp(3rem, 6.2vw, 5.55rem)`, tight `-0.048em` tracking — strictly `< 6rem`).
- **Technical Metadata & Numerals:** `JetBrains Mono` strictly `>= 12px` (`0.78rem`) with `font-variant-numeric: tabular-nums` for dates, venues, DOIs, counts, and the live Helsinki/Espoo clock.
- **Prose discipline:** Maximum line width capped (`max-width: 56ch–62ch` on blurbs and prose), `text-wrap: pretty` on paragraphs, `text-wrap: balance` on display headings.

## 3. Spatial Architecture

- **100svh Poster Opening (`src/pages/index.astro`):** Quiet sticky top rail (`Danial Amin`, primary nav, `Index ⌘K`, `Dark/Light`), monumental flanking `Danial` / `Amin` (collapsing to `Danial Amin` above the canvas on mobile `< 1020px`) around an unboxed floating halftone sculpture, and a pinned bottom rail with a tactile stone `GET IN TOUCH ⁘` CTA block, 1-line thesis, and `Espoo, Finland · Scroll ↓`.
- **Hairline Editorial Ledgers:** Every index (Products, Recent updates, Selected work, Writing, Research) uses full-width horizontal bands separated by `1px solid var(--rule)` with zero `border-radius` cards.
- **Borderless Endorsement Reader (`QuoteStrip.astro`):** Single calm pull-quote (`max-width: 60ch`, weight `400`) with hairline attribution and quiet `Previous / Next · 1 / 10 · Read all 10` controls.

## 4. Signature Motif — Bayer-Dithered Pixel-Lattice Halftone (`HalftoneChamber.astro` & `SystemsList.astro`)

- **Opening Sculpture (`HalftoneChamber.astro`):** Completely unboxed 60fps HTML5 canvas rendering ordered 4×4 Bayer-dithered monochrome pixel glyphs (`·`, `+`, `×`, notched blocks, solid blocks) on a strict 6px lattice. Toggles cleanly between a lit 3D sculptural `Manifold` and a live `Corpus` density projection of Danial's 210 concepts from `concept-map.json`; pointer movement focuses/ripples the lattice and surfaces the nearest corpus term inline below.
- **Product Blobs (`SystemsList.astro`):** Each of the 6 live products (`isotanta`, `inkwell`, `council`, `promptlab`, `ppr`, `pep`) carries its own unboxed `84×60` monochrome halftone form directly beside its title, gently animating on hover/focus and updating immediately on theme toggle.

## 5. Impeccable & ECC Verification Contract

- Zero eyebrows/kickers above headings; zero decorative numbering; zero rounded status pills; zero 3-metric hero bars.
- Zero `npx impeccable detect` anti-patterns across `/`, `/work`, `/writing`, and `/research`: all UI text `>= 11px`, WCAG AA contrast `>= 4.5:1` across both themes, line lengths `< 80ch`, exponential ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`), full `prefers-reduced-motion` support.
- Verified via live Chromium renders at desktop (`1440×900`, Light & Dark) and mobile (`390×844`) plus interactive verification of HalftoneChamber modes, product blobs, endorsement switching, writing filters, and `⌘K` palette.
