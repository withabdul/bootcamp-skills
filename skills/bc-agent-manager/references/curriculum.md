---
name: curriculum
description: Build the syllabus and the cited reading list from research.md
code: CB
added: 2026-07-13
type: prompt
---

# Curriculum

## Outcome
`curriculum.md` (the syllabus: sessions with objectives and a build-up flow across the chosen duration) and `reading-list.md` (cited references built from `research.md`) exist in the bootcamp folder, and `state.md` is updated with the curriculum outline. Day generation works from this outline.

## Consumer
Day generation (builds each day from the syllabus), the user (delivers from it), and the Reviewer (audits coherence and grounding). They were not in the room when you designed it, so the syllabus states objectives and flow explicitly and the reading list carries its sources inline.

## Bar
- The syllabus covers the chosen duration with a sensible session count and a clear build-up — each session's objective follows from the last; no jumps.
- One objective per session, concrete enough that day generation can build from it.
- `reading-list.md` is built **from `research.md`** — every entry cites source name, URL, access date, and the source-type tag the Researcher recorded. Group entries as foundational / supporting / advanced, and note day-relevance and level so participants know priority. This is the curated-for-participants view of the cited sources, not new research.
- No uncited factual claims in the syllabus. If the curriculum needs a fact `research.md` doesn't cover, flag it for the Delegation capability (Researcher) rather than guessing — and note the gap in `state.md`.

## Non-inferables
- **Where to write:** `{bc_output_folder}/{slug}/curriculum.md` and `reading-list.md`; update `state.md` (curriculum outline + artifact checklist).
- **You do not do web research.** If `research.md` is thin for what the curriculum needs, route a research brief to the Researcher via the Delegation capability — do not fill gaps from memory.
- **Reading list vs handout:** the reading list is links to sources the participant reads; the handout (written in Day Generation) is self-study content you author. Don't blur them.
- **Per-day readings** (specific pre/post reads for a day) are a pointer in `day-N/` to entries in the global `reading-list.md` — never a duplication of sources. Those pointers are produced in Day Generation, not here.

## Stance
Structure before detail. The syllabus is the skeleton the rest of the bootcamp hangs on; get the build-up right here so each day generation has a clear objective to fulfill.