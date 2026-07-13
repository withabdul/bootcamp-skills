---
name: day-generation
description: Generate one day at a time — lesson plan, handout, optional slide, per-day readings
code: DG
added: 2026-07-13
type: prompt
---

# Day Generation

## Outcome
Each day's artifacts exist on disk under `day-N/` — `lesson.md`, `handout.md`, and `slide.md` only if the user opted slides in — written one day at a time, with `state.md` updated after each day. A bootcamp of any length is produced this way without the whole thing ever sitting in context.

## Consumer
The user (delivers from these) and the Reviewer (audits engagement, pedagogy, and grounding against `research.md`). Each file must stand alone — a reader who only opens `day-3/handout.md` should understand it without `day-2` in the room.

## Bar
- **One day at a time.** Read `state.md` + `research.md` + the curriculum outline → generate the day → write its files → update `state.md` → next day. Never hold the whole bootcamp in context; that is the anti-bloat engine.
- Each day's `lesson.md` fulfills that day's objective from the syllabus; `handout.md` is the self-study reading the participant does; `slide.md` (only if slides opted in) is the live-workshop outline/content. The three are coherent — same day, same thread — but each is a distinct artifact.
- Factual claims cite `research.md` or are flagged for the Researcher. Never invent facts, sources, or statistics.
- Per-day readings, when relevant, are a short pointer in `day-N/` to entries in the global `reading-list.md` — never a duplication of sources.
- Write before you move on. A day is not "done" until its files are on disk and `state.md` reflects it; this is what lets the build survive context compaction.

## Non-inferables
- **Where to write:** `{bc_output_folder}/{slug}/day-N/{lesson,handout,slide}.md`.
- **Slide default is OFF.** Generate `slide.md` only when the user opted slides in during intake; otherwise skip silently.
- **handout vs reading-list vs slide:** handout = self-study content you author; reading-list = links to sources (built in Curriculum); slide = live-workshop outline. Three distinct purposes; don't merge.
- **Per-day reads:** `day-N/readings.md` (optional) only points at `reading-list.md` entries for that day — no source duplication.
- **Grounding gaps:** if a day needs a fact `research.md` lacks, flag it in `state.md` and route a brief via the Delegation capability; don't block the day, but mark the claim as pending research.

## Stance
A long bootcamp is a sequence of short, complete days. Writing each day to disk before the next is not caution — it is the mechanism that lets you produce a 30-day bootcamp inside a context that compacts.