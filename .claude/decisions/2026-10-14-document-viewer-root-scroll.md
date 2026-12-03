---
date: 2026-10-14
project: jagnani73
tags: [documents, viewer, mobile, scrolling, pinch-zoom]
---

# Document viewer scrolls on the page root

## Decision
The `/resume`, `/cv` and `/cover-letter` viewer pages scroll on the document root. The shell takes a `min-h-svh` floor (`min-h-screen` fallback), and the bar is `sticky top-0`. The PDF pages flow in the body; there is no inner scroll container.

## Context
The shell used to be locked to `100dvh`, with the PDF scrolling inside an `overflow-y-auto overscroll-contain` box. Pinch-zoom broke on phones. iOS locked each drag to one axis (vertical went to the box, horizontal to the zoomed page), so diagonal panning was impossible. On Android the zoomed page wouldn't pan at all. Pinch-zoom pans the root scroller, so the nested box split each gesture between two scrollers, and neither engine hands a gesture across mid-drag. `overscroll-contain` also blocked chaining on both axes, because `overflow-y: auto` makes `overflow-x` compute to `auto` as well.

## Alternatives Considered
- Dropping only `overscroll-contain`: might have helped Android, but iOS still latches each drag to one scroller, so diagonal panning would stay broken.
- A custom pinch-zoom in the viewer (`touch-action` plus re-rendering PDF.js at the zoomed scale): the only way to keep text sharp at high zoom, but much more code, and blocking native zoom is an accessibility risk.

## Consequences
Native pinch-zoom works on both platforms (confirmed on real phones over an ngrok tunnel). The mobile address bar now collapses on scroll. Browser zoom still scales the rasterised canvas, so text softens around 3x; if that matters, re-rendering at zoom is a separate change. Don't reintroduce a fixed-height shell with a nested scroller (CLAUDE.md flags this).
