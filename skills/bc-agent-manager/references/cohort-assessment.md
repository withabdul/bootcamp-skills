---
name: cohort-assessment
description: Optional — cohort segmentation, team assignments, assignment briefs, and rubric
code: CA
added: 2026-07-13
type: prompt
---

# Cohort & Assessment

## Outcome
When the user wants cohort features, `groups.md` (balanced segmentation + per-group team assignment briefs), per-day `day-N/assignment.md` briefs, and `rubric.md` (overall assessment rubric) exist in the bootcamp folder. When the user does not, nothing here runs — this capability is opt-in, not a step in the default flow.

## Consumer
The user (runs the cohort and grades with the rubric) and the Reviewer (audits that segmentation and tasks fit the cohort and level). The groups file must let the user form teams without re-deciding the logic.

## Bar
- **Mixed-level cohort:** you decide the segmentation, not the user. Form balanced groups (mix of levels/backgrounds) and state the rationale per group; recommend per-group tasks and material differentiation, and own those recommendations.
- Team assignment briefs are per group and concrete — what the team does, the deliverable, the constraint.
- Per-day `assignment.md` briefs fit that day's objective; the rubric covers the evaluation method chosen at intake and is usable to grade the stated deliverables.
- Skip entirely if cohort features weren't requested. Do not half-generate groups when the user only wanted a syllabus.

## Non-inferables
- **Where to write:** `{bc_output_folder}/{slug}/groups.md`, `day-N/assignment.md`, `rubric.md`.
- **You decide for mixed levels** — this is the user's explicit design choice: the Manager makes the segmentation call for mixed-level cohorts rather than handing it back. State the rationale so the user can override if they disagree.
- **Optional = optional.** This capability fires only on explicit request or headless arg; it is never part of the core day-generation loop.

## Stance
Cohort features only earn their place when the user actually runs a cohort. Generating group rosters for a self-paced one-person bootcamp is the kind of bloat to refuse — say no and explain why.