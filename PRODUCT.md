# Danial Amin — Portfolio (`danialamin.com`)

## Purpose

Personal portfolio and publication archive for Danial Amin (Espoo, Finland): Director (GenAI & Data) at Otherkind, AI systems builder shipping live tools, and HCI researcher at the University of Vaasa studying how AI-generated personas represent and evaluate real people.

## Audience

Dual primary audience, served equally from the first viewport:

1. **Founders, CTOs, and engineering leads** evaluating Danial as an AI product builder, technical leader, or partner. They look for live shipped systems, clear problem/approach case studies, recent updates, fast contact, and credible colleague endorsements.
2. **AI research labs, faculty/postdoc committees, and HCI collaborators** evaluating his academic record, peer-reviewed publications (CHI, IJHCS, CUI, DSS, IUI, HT, NordiCHI, TFSC), preprints, and essays.

## Modes

- **Experience** (homepage `/`, `/work`, `/systems/[id]`): the opening halftone sculpture, product ledger, and updates lead; chrome recedes.
- **Read** (`/writing`, `/writing/[...slug]`, `/research`, `/work/[id]`): comprehension, scannable tabular metadata, comfortable reading measure (`< 75ch`), and clear wayfinding.
- **Operate** (`/studio`, passphrase gate on `/work`, `⌘K` command palette): predictable controls, explicit loading/error/empty/permission states, keyboard accessibility.

## Core Capabilities

- **Borderless Pixelated Halftone Sculpture** (`src/components/HalftoneChamber.astro` + `scripts/build-concept-map.mjs`): 60fps monochrome Bayer-dithered dot-matrix canvas switching between a 3D lit manifold and a live density projection of 210 concepts computed from essays, newsletters, publications, and news updates.
- **6 Live AI Products** (`src/data/systems.json`, `src/components/SystemsList.astro`): Isotanta, Inkwell, Council of LLMs, Prompt Lab, Persona Paper Reviewer, and PEP — each with a bespoke unboxed halftone blob, detail page at `/systems/[id]`, and live URL.
- **Recent Updates** (`src/data/news.json`): dated LinkedIn, arXiv, and publication milestones linked directly from the homepage and `/research`.
- **Selected Work & Confidential Gate** (`/work`, `/work/[id]`, `/api/unlock`): 4 public case studies plus server-verified passphrase-gated confidential cases (zero client-side secret leakage).
- **Writing Archive & Studio** (`/writing`, `/writing/[...slug]`, `/studio`, `/api/preview`, `/api/publish`, `/api/posts`): filterable archive of 53 essays and 5 newsletter issues, sticky TOC rail, academic cross-links/canonicals, and GitHub-backed markdown publishing desk.
- **Research Record** (`/research`, `src/lib/publications.ts`): 38 works cleanly separated into 19 peer-reviewed published/accepted papers, 3 arXiv preprints, and 16 manuscripts in review, plus links to the sister academic site (`academic.danialamin.com`).
- **Command Palette** (`⌘K`, `?`, `/`): fast keyboard jump across pages, all 6 live products, actions, theme switch, and external profiles.

## Non-Negotiables & Constraints

- Zero invented claims or fabricated metrics: every product, update, publication, essay count, and endorsement comes strictly from `src/data/*` and `src/content/*`.
- No tracking scripts, no cookie banners, no bloat.
- Respects `prefers-reduced-motion` and keyboard navigation across all interactive controls.
- Both light and dark themes clear WCAG AA (`≥ 4.5:1` body text, `≥ 3:1` large display/UI components).
