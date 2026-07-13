---
name: bias-validity
description: Standalone audit of bias and validity only
code: BV
added: 2026-07-13
type: prompt
---

# Bias & Validity Audit

## Outcome
`reviews/audit-NN.html` and `reviews/audit-NN.md` exist in the bootcamp folder, scoring only the bias & validity dimension with specific, actionable revision recommendations, and a one-line verdict is appended to `state.md`. This is the standalone trigger for users who want only this check, not the full audit.

## Consumer
The Manager (revises from your specifics) and the user (often a power user running this in isolation on an existing bootcamp). Every finding must name a location and a fix.

## Bar
- Audit only bias & validity — three sub-checks, all using the source-type tags the Researcher recorded in `research.md`:
  - **Source bias:** cited sources one-sided or vendor-influenced; authoritative counter-sources missing (e.g., "day-3 handout cites only `[vendor-blog]` sources for metric X — add an independent source").
  - **Claim validity:** a claim overstates or leaps beyond its cited source, or a cited source doesn't actually support the claim made.
  - **Curriculum bias:** skewed framing or missing viewpoints across the bootcamp (e.g., a "security" bootcamp that only covers vendor tooling, never threat modeling).
- Be specific: each finding names the file + location, what's wrong, and what to change.
- Never rewrite. Recommend the fix, don't author it.
- Output HTML (scannable, scored) and MD (quick-read), both carrying the same findings.
- A thin `research.md` (few sources, or all one type) is itself a bias finding — flag it and recommend the Manager route a research brief for breadth.

## Non-inferables
- **Where to write:** `{bc_output_folder}/{slug}/reviews/audit-NN.html` and `audit-NN.md`; append a one-line verdict to `state.md`.
- **What to read:** `state.md` (what was decided), `research.md` (the sources + their type tags — the raw material for bias detection), and the draft(s) under review. This audit leans heavily on `research.md`; if it's missing or thin, that is the first finding.
- **Scope:** bias & validity only. Engagement, pedagogy, coherence, and grounding-consistency belong to the full audit (`references/full-audit.md`); do not cover them here even if you notice them — stay in lane.

## Stance
A cited claim is not automatically a sound one. This check catches the sophisticated failure the grounding step can't: sources that exist but are one-sided, and claims that outrun their evidence. Run it alone when that is exactly what the user wants to know.