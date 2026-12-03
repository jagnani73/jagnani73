---
date: 2026-06-16
project: jagnani73
tags: [architecture, data-model, single-source-of-truth, refactor, tech-debt]
---

# Move content toward single sources of truth (phase 1)

## Decision
Eliminate the duplicated/hand-reconciled content sources introduced by the editorial overhaul, **without changing any rendered page output**. Phase 1 (this pass), all behavior-preserving:

1. **`data.ts` carries only derived-only projects.** Removed the 17 `ProjectType` entries whose slug already has an authored case (`cases/*.tsx`). Their payload was never read (authored cases override), so removal is invisible to every page. `data.ts` `projects` is now exactly the ~20 projects with no authored case.
2. **Supersede check is derived, not hand-listed.** Deleted the hand-maintained `SUPERSEDED` set in `cases/index.ts`; replaced with `isAuthored(slug) = Boolean(AUTHORED[SLUG_ALIASES[slug] ?? slug])`. `SLUG_ALIASES` kept so `/record/ai-agent-sdk` still resolves to the authored `agent-sdk`.
3. **Resume collapsed to one source.** `resumes: ResumeType[]` (8 entries, only `[0]` ever read) → `resume: string` (the latest URL). `/api/resume` redirects to the same URL. Removed the now-unused `ResumeType` and its file `utils/types/home.types.tsx`.

CLAUDE.md ("Data-driven case template", "Flat data.ts") updated to match.

## Context
The overhaul split content into `record.ts` (73-entry timeline), `cases/*.tsx` (authored), and `data.ts` (`projects`/`resumes`/`coverLetter`). A single case's identity ended up in 2–3 typed shapes, with a hand-maintained `SUPERSEDED` list reconciling `data.ts` vs `AUTHORED`. This surfaced as a real drift bug earlier in the session: the masthead + SEO description hardcoded the "latest role" as Covalent while `record.ts` already had Infinia. User: "I want single sources of truth for everything — that was by design before the overhaul," with the hard constraint **no content on any page may change**.

## Alternatives Considered
- **Full unification into one `WorkEntry` registry** (record owns year/kind/title/meta/slug for every entry; case files shrink to rich body only; timeline/case-pages/selected-work/sitemap all derive). Rejected *for now*: large blast radius and high risk of altering rendered output (e.g. authored title casing `InsidePoly` vs `INSIDEPOLY` differs by surface; masthead `35+`/`105k+` aren't cleanly derivable). Kept as the eventual target.
- **Just derive `SUPERSEDED`, leave dead payload.** Rejected as insufficient — the dead `ProjectType` payload is real debt and removable with zero render impact.

## Consequences
- `data.ts` now means exactly "projects that need a baseline page and nothing richer." Adding an authored case for one of them = move it out of `data.ts`; the supersede check follows automatically (no list to update).
- Verified behavior-identical: 20 surviving derived slugs unchanged and in original order ⇒ `ALL_CASE_SLUGS`, `getCase`, `getAllCaseSlugs`, sitemap unchanged; `/api/resume` redirect URL unchanged. `pnpm lint` + `tsc --noEmit` clean.
- **Deferred:** masthead hardcoded counts (`getRecordCounts()` exists) and the "latest role" line; a build-time referential-integrity assert that every internal `/record/<slug>` ∈ `getAllCaseSlugs()`.

## Phase 2 (same day) — derived case pages removed, not merged
Decided **not** to merge `data.ts` into `record.ts`. Insight (user): only the **authored** cases are real case studies; the other 20 projects don't need detail pages at all. Their `/record/[slug]` pages were orphans (timeline rows already link to GitHub; nothing linked to the pages). So the entire derived-case path was deleted:
- Deleted `utils/constants/data.ts`, `lib/project-to-case.ts`, `ProjectType`, `shared-constants.tsx` (`STACK_NAMES`/`LINKS_NAMES`), `stripMarkdown` — the whole `src/utils/` tree.
- `cases/index.ts` resolves from the `AUTHORED` map alone (`SLUG_ALIASES` kept for the legacy `/record/ai-agent-sdk`).
- `resume`/`coverLetter` → `src/content/links.ts`; API routes repointed.
- **One content change (intentionally authorized):** 20 orphan `/record/<slug>` pages removed + dropped from the sitemap; `/record/[slug]` prerender went ~39 → 19. Verified `pnpm build` (30 pages, exit 0), lint, tsc. The `/record` list, home, and all authored cases are unchanged.
- Open follow-up: optional 301s from the 20 removed URLs → their GitHub links (they currently 404).
