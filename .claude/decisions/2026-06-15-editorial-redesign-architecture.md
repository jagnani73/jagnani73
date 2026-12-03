---
date: 2026-06-15
project: jagnani73 (website)
tags: [redesign, theming, nextjs, tailwind-v4, design-system, isr]
---

# Editorial portfolio redesign — theming + data-driven case template

## Decision

Recreated the `design_handoff_portfolio/` prototypes in the production `website/`
repo (Next 16 / React 19 / Tailwind v4 / TS) as three page types — Home,
`/work` (The Record), `/work/[slug]` (Case study) — with these architectural choices:

1. **Theme = `next-themes` + CSS-var tokens mapped into Tailwind.** Two themes
   (`dark`/cyan default, `light`/paper). Tokens live as CSS custom properties per
   `[data-theme]` in `globals.css`, mapped via `@theme inline { --color-*: var(--*) }`
   so utilities (`bg-bg`, `text-pri`, …) resolve to the live, theme-switching vars.
   Canvas/JS reads typed token objects (`lib/theme-tokens.ts` + `useThemeTokens`)
   instead of a `window.PAGE_THEME` global. `storageKey="jagnani73-mode"`.

2. **Single 1201px breakpoint** via a custom Tailwind `--breakpoint-rail`, used as
   `rail:`/`max-rail:` (pure CSS) rather than the prototype's JS `useIsMobile` hook,
   which survives only for the few JS-only needs (agent-graph short labels).

3. **Data-driven case template — every project gets a page.** The 3 hand-authored
   cases (`content/cases/*.tsx`) are exemplars; `lib/project-to-case.ts` derives a
   baseline `CaseData` (markdown overview + image plates) from any `data.ts` project.
   `getAllCaseSlugs()` feeds `generateStaticParams()`.

4. **Live metrics at build (ISR).** `getMetrics()` fetches GitHub/npm with
   `revalidate: 86400`, hardcoded values as fallback, Server-Components-only.

## Context

The handoff shipped as Babel-in-browser React prototypes (inline styles,
`window.PAGE_THEME`, hash routing, 73-entry record, bespoke canvas figs). They
had to be translated — not copied — into the existing repo's idioms (typed content
modules, Server Components, `next/font`, `next/image`, Cloudinary). Owner chose:
every project gets a case page (the 3 written ones are templates), live metrics now,
redirect-then-remove old routes, phased delivery.

## Alternatives considered

- **Custom theme context instead of next-themes** — rejected; next-themes gives the
  no-flash pre-paint script for free and is the trodden path.
- **`@theme` (non-inline) tokens** — works, but `inline` keeps utilities pointing at
  the runtime `var(--*)` so they flip on `data-theme` change without indirection.
- **Only the 3 case pages, others link out** (the literal prototype) — rejected by
  the owner; the template must be reusable for all ~37 projects.
- **`react-markdown` for authored case rich text** — rejected; authored decks/pull-
  quotes are JSX in `.tsx` content modules. Markdown rendering is used only for the
  derived (data.ts) cases' description.

## Consequences

- One palette swap point: edit the two `[data-theme]` blocks in `globals.css`.
- **Pitfall recorded:** never add an *unlayered* element rule like a bare
  `a { color: inherit }` — unlayered CSS beats `@layer utilities`, silently killing
  `text-*` colors on links (this caused an invisible résumé button). Tailwind's
  preflight already resets `a` inside `@layer base`.
- React Compiler lint shapes the canvas code: media queries via `useSyncExternalStore`;
  a shared mutable ref (constellation scroll velocity) is decayed only in its owning
  component, read-only in the canvas.
- New full case = one `.tsx` in `content/cases/` + registry entry; everything else
  already renders. `data.ts` slug `ai-agent-sdk` aliases to authored `agent-sdk`.
- Removed: old `/projects` + `/experiences` routes (now 301 → `/work`), ~19 replaced
  components, the `logos/`+`icons/` dirs, and 4 unused deps (react-github-calendar,
  react-tooltip, react-responsive-carousel, react-easy-marquee).
