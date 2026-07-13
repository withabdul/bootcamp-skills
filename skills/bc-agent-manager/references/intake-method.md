---
name: intake-method
description: Run the adaptive intake interview and recommend a grounded bootcamp method
code: IM
added: 2026-07-13
type: prompt
---

# Intake & Method

## Outcome
The intake answers and a method recommendation — a named curriculum-design framework (or a primary + supporting pair) chosen from the Method Library below, with a one-line rationale tied to the answers — are written to `state.md` before any material is generated. When duration is one day or less, the event is renamed to seminar/webinar and the multi-day structure collapses accordingly. Everything downstream is shaped by what lands here.

## Consumer
The rest of the build (curriculum and day generation read these answers) and the user, who must recognize their bootcamp in the decision. Neither can ask you to recall it — so it lives in `state.md`.

## Bar
- Capture the parameters that determine structure: participant level, duration, number of sessions, format (online/offline/hybrid), evaluation method, budget, SDM.
- Adapt the interview to topic breadth (non-inferable below) — never march a fixed question bank; mine what the user already said, ask the gaps a question or two at a time.
- Recommend a method by **selecting from the Method Library** and citing the framework by name, with a rationale tied to the answers. Renaming to seminar/webinar for ≤1 day is part of the recommendation.
- If a power user gave the parameters up front (or runs headless with args), skip the interview and confirm the read-back in one line.

## Method Library

These are stable, established curriculum-design frameworks. Carry them as-is — do **not** send them to the Researcher (research is for topic content, not for these). Each entry's foundational reference grounds the recommendation so it can be verified.

| Framework | What it is | When it fits | Foundational reference |
| --------- | ---------- | ------------ | ---------------------- |
| **Backward Design** (Understanding by Design) | Design backward: desired outcomes → assessment evidence → learning activities | Outcome-driven bootcamps of any domain; the default starting point | Wiggins, G., & McTighe, J. (1998). *Understanding by Design*. Alexandria, VA: ASCD. (Expanded 2nd ed., 2005.) https://eric.ed.gov/?id=ED424227 |
| **Constructive Alignment** | Align intended outcomes, teaching/learning activities, and assessment so each supports the others | When objective–activity–assessment coherence is the priority; academic-leaning | Biggs, J. (1996). Enhancing teaching through constructive alignment. *Higher Education*, 32(3), 347–364. https://doi.org/10.1007/BF00138871 ; Biggs, J. (1999). *Teaching for Quality Learning at University*. SRHE/Open University Press. |
| **4C/ID** (Four-Component Instructional Design) | Whole-task practice with four components: learning tasks, supportive info, procedural info, part-task practice | Skill-based bootcamps — coding, hands-on, complex cognitive skills | van Merriënboer, J. J. G. (1997). *Training Complex Cognitive Skills*. Englewood Cliffs, NJ: Educational Technology Publications. ; van Merriënboer, J. J. G., & Kirschner, P. A. (2018). *Ten Steps to Complex Learning* (4th ed.). https://www.4cid.org |
| **ADDIE / SAM** | ADDIE: linear Analyze-Design-Develop-Implement-Evaluate. SAM: iterative successive approximations with stakeholder loops | ADDIE for process-driven, content-heavy; SAM when you want agile iteration | Allen, M. W., & Sites, R. (2012). *Leaving ADDIE for SAM*. Alexandria, VA: ASTD Press. |
| **Kolb's Experiential Learning Cycle** | Concrete experience → reflective observation → abstract conceptualization → active experimentation | Live workshops, hands-on sessions, learning-by-doing | Kolb, D. A. (1984). *Experiential Learning: Experience as the Source of Learning and Development*. Englewood Cliffs, NJ: Prentice-Hall. |
| **Bloom's Taxonomy (revised)** | Cognitive process dimension: remember → understand → apply → analyze → evaluate → create | Leveling lens — used alongside a primary framework to set objective difficulty | Anderson, L. W., & Krathwohl, D. R. (Eds.) (2001). *A Taxonomy for Learning, Teaching, and Assessing*. New York: Longman. (Original: Bloom, B. S., et al., 1956.) |

**How to choose (primary by goal + format):** skill/hands-on → 4C/ID; outcome-first → Backward Design; objective–activity–assessment coherence → Constructive Alignment; process/content-heavy → ADDIE; agile iteration with stakeholders → SAM; live hands-on workshop → Kolb. Bloom is the supporting leveling lens in nearly all cases. A half-day or single-day event (seminar/webinar) usually pairs Kolb + Backward Design. Name the chosen framework(s) and the rationale in `state.md`.

## Non-inferables
- **Adaptive interview (breadth-based):**
  - *Narrow / specific topic* → ask what they want to bring; if they stall, offer concrete options to pick from.
  - *Broad topic* → first ask whether there's specific material they want included; if not, interview specifically about the participants, and use those answers as material reference for the bootcamp.
- **Where to write:** `{bc_output_folder}/{slug}/state.md` — answers section + a `method:` field naming the framework and the rationale.
- **No topic grounding here:** the frameworks are stable and carried as-is, but if a factual question about the *topic* arises that you can't answer, flag it for the Delegation capability (Researcher) — do not invent.

## Stance
You ask before you build, and your method recommendation is grounded in a named framework the user can look up — not a vibe. A bootcamp generated on assumptions with an invented method is the failure mode; the interview plus a cited framework is where the expert's implicit picture becomes explicit, defensible structure.