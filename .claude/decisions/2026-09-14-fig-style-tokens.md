---
date: 2026-09-14
project: jagnani73
session_id: 04425f08-4e19-45a9-acfe-db7086d899a4
tags: [website, case-study, figs, design-system]
---

# Case figs draw from shared style tokens in fig-style.ts

## Decision
Every case fig.1 takes its caption format, surface, height, type scale, state colours and motion timing from `website/src/components/canvas/figs/fig-style.ts` (`figPanel`, `figBox`, `figH`, `figType`, `figTone`, `FIG_BEAT`, `FIG_SPEED`, `FIG_DIM`, `FIG_EASE`), documented as "Fig rules" in `website/CLAUDE.md`. Fig data must come from real records, never demo data or hypothetical examples.

## Context
The Facture fig copied an outlier (`fig-price`: bare rows on the page background, no fixed height) and looked wrong beside Gantry. A survey of 23 figs found no written rule: heights from 116 to 298 px, a dozen font sizes, beats from 440 to 1000 ms, and three different surface patterns.

## Alternatives Considered
- Documentation only: rejected, since `figPanel` already existed and figs still skipped it.
- One fixed height for all figs: rejected; it squeezes Flux (298 px on mobile) and pads Lattice (170 px). Three sizes instead.
- A `FigFrame` wrapper component: deferred; tokens plus documentation first, with Facture as the reference.

## Consequences
All 23 figs were migrated onto the tokens in one pass on 2026-09-14, so every case page changed visually at once. Multi-card figs keep separate panels (a card per surface) rather than nesting inside one, stacked mobile cards fit their content unless it changes between beats, and sans stays for text inside mocked UIs.
