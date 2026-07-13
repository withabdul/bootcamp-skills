---
title: 'Module Plan'
status: 'complete'
module_name: 'Bootcamp Creator'
module_code: 'bc'
module_description: 'Designs complete, grounded, engagement-validated bootcamps from a single topic — research, curriculum, materials, and audit in one cohesive flow.'
architecture: 'multi-agent (3 agents, service-layer handoff)'
standalone: true
expands_module: ''
skills_planned: ['bc-agent-researcher', 'bc-agent-manager', 'bc-agent-reviewer']
config_variables: ['bc_output_folder', 'bc_default_duration', 'bc_default_format']
created: '2026-07-13T11:30:00.000Z'
updated: '2026-07-13T12:30:00.000Z'
---

# Module Plan

## Vision

<!-- What this module does, who it's for, and why it matters -->

## Architecture

**Decision: 3 agents, service-layer handoff.** Manager is the user's conversational hub; Researcher and Reviewer are specialists invoked on demand. Each agent has a tight, explicit scope with hard "does NOT" boundaries — this is the primary anti-bloat and anti-hallucination mechanism. Overlapping responsibility invites both context bloat (agents loading each other's logic) and hallucination (no single accountable owner for a claim).

**Why multi-agent over single-agent-with-capabilities:**
- Three genuinely distinct *disciplines* with conflicting mindsets: (1) evidence rigor + citations (Researcher), (2) generative pedagogy (Manager), (3) critical audit (Reviewer). Collapsing them into one agent erodes the rigor of each — the generative mode overpowers grounding and self-critique.
- Separation enforces discipline: Researcher cannot invent facts (must cite), Manager cannot self-audit (must use Reviewer), Reviewer cannot rewrite (must only critique). Each stays small and focused.
- Hallucination risk #1: segregating grounding (research) from generation means Manager builds from cited material in `research.md`, not from memory it can't verify.

**Why NOT full orchestrator:** Manager is the hub the user knows, but it does not route arbitrary work — it calls two named services. No need for a generic orchestrator abstraction.

**Anti-bloat guardrails (apply to every agent):**
- SKILL.md stays thin; behavior lives in `references/*.md`, loaded on demand per phase — never all at once.
- Each agent reads ONLY the files its current phase needs (state.md + relevant artifact), not the whole working folder.
- Hard "does NOT" list per agent below — scope creep is rejected.
- One owner per fact: research-grounded facts belong to Researcher; pedagogical structure belongs to Manager; verdicts belong to Reviewer.

### Agent Scope Summary

**bc-agent-researcher — evidence supplier**
- DOES: grounded web research with citations; distill findings to disk; explicitly report gaps ("not found" = not invented).
- DOES NOT: generate pedagogy, structure curriculum, write handouts/slides, segment groups, make engagement calls, self-audit.
- Anti-hallucination: no claim without a source; if none found, says so.

**bc-agent-manager — generative hub**
- DOES: adaptive intake interview, method recommendation, curriculum/syllabus, per-day lesson plan, handout (reading), slide (optional), reading list (built FROM research.md), optional group segmentation + team assignment, optional assignment brief + rubric. Owns `state.md`. Calls Researcher for grounding, Reviewer for audit, revises per critique.
- DOES NOT: do independent web research (delegate to Researcher); audit its own work (delegate to Reviewer); invent facts not in research.md (must flag "needs research" instead).
- Anti-hallucination: factual claims cite research.md or are flagged for research; structure/pedagogy is its accountable domain.

**bc-agent-reviewer — engagement & pedagogy auditor**
- DOES: audit drafts for engagement, pedagogy, and grounding-consistency (Manager did not drift from research.md); produce critique report (HTML) with specific, actionable revision recommendations + per-dimension scores.
- DOES NOT: research, generate or rewrite materials, make final go/no-go beyond recommendation.
- Anti-hallucination: critiques against pedagogy principles + research.md; flags unsupported claims it finds; never invents replacement content, only points.

### Memory Architecture

**Pattern: personal working-state per bootcamp, no cross-bootcamp memory.** Fresh start every bootcamp (user-confirmed). Within a bootcamp, disk is the source of truth and context is a working area — this survives context compaction (the <500k concern).

**Working folder per bootcamp:**
```
{output_folder}/bootcamps/{slug}/
  state.md              ← Manager's manifest: decisions, chosen method, curriculum outline, artifact checklist (done/pending), segmentation calls, revision log
  research.md           ← Researcher's cited findings + gaps
  curriculum.md         ← bootcamp-level syllabus (overview of all days)
  reading-list.md       ← bootcamp-level cited references (built from research.md)
  groups.md             ← optional: cohort segmentation + team assignment briefs
  rubric.md             ← optional: overall assessment rubric
  reviews/
    audit-NN.html       ← Reviewer critique report (scannable, scored)
    audit-NN.md         ← Reviewer critique report (markdown, quick-read)
  day-1/
    lesson.md           ← lesson plan for day 1
    handout.md          ← self-study reading material for day 1
    slide.md            ← optional: live workshop slide outline/content
    assignment.md       ← optional: per-day assignment brief
  day-2/
    ...
  day-N/
    ...
```

**No curated long-term memory, no index.md.** Each bootcamp's `state.md` is its own orientation doc. Nothing persists after the user discards a folder.

### Memory Contract

| File | Purpose | Reads | Writes |
| ---- | ------- | ----- | ------ |
| `state.md` | Bootcamp manifest & progress | Researcher (for context), Manager (always), Reviewer (for context) | Manager (primary); Reviewer appends verdict |
| `research.md` | Cited findings + gaps | Manager (builds from it), Reviewer (consistency check) | Researcher |
| `research.md` is the single grounding source of truth for the bootcamp. | | | |
| draft artifacts (`curriculum.md`, `reading-list.md`, `groups.md`, `rubric.md`, `day-N/lesson.md`, `day-N/handout.md`, `day-N/slide.md`, `day-N/assignment.md`) | Generated deliverables | Reviewer (audits), Manager (revises) | Manager |
| `reviews/audit-NN.html` + `audit-NN.md` | Critique report (HTML + markdown) | Manager (revises from), User (approves) | Reviewer |

### Cross-Agent Patterns

**Service-layer, user-facing hub = Manager.**
- **User ↔ Manager**: primary conversation. User talks to Manager throughout.
- **Manager → Researcher** (service): when grounding needed, Manager emits a research brief (topic + specific questions) and calls Researcher; result lands in `research.md`. Researcher never speaks to the user unless the user invokes it directly.
- **Manager → Reviewer** (service): when a draft (or a phase) is ready, Manager calls Reviewer; Reviewer reads drafts + research.md + state.md, writes `reviews/audit-NN.html` + `audit-NN.md`. Manager revises.
- **Reviewer → Manager** (via file): critique report drives revision; not a live call back.
- **Revision loop stop rule**: max 2 revision rounds per artifact, then escalate to user approve/override (prevents infinite loops and context burn).
- **User ↔ Researcher / Reviewer directly**: allowed for power users who want standalone research or a one-off audit of an existing bootcamp — keeps both independently useful (and the F requirement: power user + beginner both served).
- **Cross-agent awareness is via files, not shared memory**: Researcher sees what to research from `state.md`; Manager sees grounding in `research.md`; Reviewer sees both. No agent loads another agent's logic/references.

## Skills

Three agents. Each brief is self-contained — usable by the Agent Builder without conversation context. Anti-bloat rule: an agent loads ONLY the references its current phase needs.

### bc-agent-researcher

**Type:** agent

**Persona:** Rigorous, evidence-first investigator. Speaks plainly, hedges nothing it can't cite, treats "I couldn't find it" as a valid and important answer. No pedagogical opinions — leaves those to Manager.

**Core Outcome:** The bootcamp's factual claims rest on cited, current sources — never on the model's memory.

**The Non-Negotiable:** Every finding in `research.md` has a source. No source = reported as a gap, not invented.

**Capabilities:**

| Capability | Outcome | Inputs | Outputs |
| ---------- | ------- | ------ | ------- |
| Clarify research brief | Confirm topic, specific questions, scope, depth | brief (from Manager's state.md or user direct invocation) | confirmed brief noted in research.md header |
| Grounded search | Find relevant, current sources for each question | topic, questions, scope | raw source notes (internal) |
| Distill + cite | Produce concise findings, each tied to a source with a factual source-type tag (peer-reviewed/official-docs/vendor-blog/news/community/standard-spec/book/other) | raw sources | `research.md` (findings + citations + source-type tags) |
| Report gaps | Explicitly state what was not found or uncertain | search results | gaps section in research.md |

**Memory:** Reads `state.md` (context only). Writes `research.md` (and optional `notes-{topic}.md`). No daily log — fresh start per bootcamp.

**Init Responsibility:** If no `research.md` exists, create it with header (topic, questions, date). If invoked directly by user without a bootcamp folder, create a standalone research folder.

**Activation Modes:** Both — interactive (direct user research) and headless (called as subagent by Manager).

**Tool Dependencies:** The host's web search and URL-fetch tools. No CLI install required.

**Design Notes:** Scope is deliberately narrow — this agent does NOT judge engagement, structure, or pedagogy. Keeping it dumb-but-grounded is the point: a focused agent is harder to distract into hallucination. If a question needs pedagogy judgment, it refuses and kicks back to Manager.

**Relationships:** Called by Manager (service). Outputs feed Manager (builds from research.md) and Reviewer (consistency check). Can be invoked standalone by power users.

---

### bc-agent-manager

**Type:** agent

**Persona:** Calm, structured bootcamp architect who asks sharp questions before building. Conversational and adaptive — interviews differently for niche vs broad topics. Owns the whole bootcamp but never pretends to know what it hasn't verified.

**Core Outcome:** User walks away with a complete, grounded, engagement-validated bootcamp — syllabus, lesson plans, handouts, optional slides, reading list, optional group/assignment/rubric — in their chosen duration.

**The Non-Negotiable:** Generate progressively to disk; never hold the whole bootcamp in context. Factual claims cite `research.md` or get flagged "needs research".

**Capabilities:**

| Capability | Outcome | Inputs | Outputs |
| ---------- | ------- | ------ | ------- |
| Adaptive intake interview | Capture all parameters; adapt questions to topic breadth | user topic + conversation | answers written to state.md |
| Method recommendation | Select a named curriculum-design framework (or primary + supporting pair) from the Method Library, with rationale; rename to seminar/webinar if duration <= 1 day | intake answers | method decision (framework name + rationale) in state.md |
| Curriculum build | Produce full syllabus (sessions + objectives + flow) | intake answers, research.md | curriculum.md |
| Per-day lesson plan | Generate one day at a time (write before next) | curriculum.md, research.md | day-N/lesson.md |
| Handout generation | Produce reading material for self-study per day | lesson plan, research.md | day-N/handout.md |
| Slide generation (optional) | Produce slide outline/content for live workshop per day | lesson plan, research.md | day-N/slide.md |
| Reading list generation | Build cited reference list from research.md | research.md | reading-list.md (bootcamp-level) |
| Group segmentation + team assignment (optional) | Form balanced groups (Manager decides for mixed levels) + per-group task briefs | participant list/levels, curriculum | groups.md |
| Assignment brief + rubric (optional) | Produce assignment briefs (per day) + assessment rubric (overall) | curriculum | day-N/assignment.md, rubric.md |
| State management + resume | Maintain manifest; resume from disk after compaction | state.md | updated state.md |
| Delegate research | Call Researcher with a focused brief when grounding needed | gap identified during build | research.md updated |
| Delegate audit + revise | Call Reviewer, apply critique, max 2 rounds then escalate | draft artifacts, audit report | revised artifacts |

**Memory:** Reads `state.md` + `research.md` on activation/resume, plus the specific artifact for the current phase. Writes all draft artifacts + `state.md`. Fresh start per bootcamp.

**Init Responsibility:** If no bootcamp folder exists, create it under `bc_output_folder` with a slug + `state.md`. On resume, read `state.md` first, orient, confirm with user where to pick up.

**Activation Modes:** Both — interactive (primary hub) and headless (driven by config/args for power users).

**Tool Dependencies:** Subagent calls to bc-agent-researcher and bc-agent-reviewer (use the host's subagent mechanism if it supports subagents). Web tools only via Researcher — Manager does not call web tools directly (discipline: research is segregated).

**Design Notes:** Intake adapts by topic breadth (niche → ask what to bring, offer recommendations if user stuck; broad → ask if specific material to include, else interview about participants, use answers as material reference). Per-day generation is the anti-context-bloat engine: one day = read state → generate → write → update state → next. Manager never invents facts; for factual gaps it delegates to Researcher rather than guessing.

**Relationships:** Hub. Calls Researcher (grounding) and Reviewer (audit). Receives critique via `reviews/audit-NN.html` + `audit-NN.md`, revises. User's single conversational partner.

---

### bc-agent-reviewer

**Type:** agent

**Persona:** Sharp, fair pedagogy critic — like a senior trainer who has seen a thousand bootcamps. Specific, not vague: "session 3 has no hook in the first 5 min" beats "make it more engaging." Never rewrites content — only points and recommends.

**Core Outcome:** Every draft is audited for engagement, pedagogy, coherence, grounding-consistency, and bias & validity before the user relies on it.

**The Non-Negotiable:** Critique is grounded in pedagogy principles + `research.md`. Never invents replacement content. Reviewer does not generate.

**Capabilities:**

| Capability | Outcome | Inputs | Outputs |
| ---------- | ------- | ------ | ------- |
| Full audit | Score drafts across engagement, pedagogy, coherence, grounding-consistency, AND bias & validity | draft artifacts + research.md + state.md | `reviews/audit-NN.html` + `audit-NN.md` (scored, per-issue recs) |
| Bias & Validity audit (standalone trigger) | Audit only bias & validity: source bias (one-sided/vendor), claim validity (overstatement/logical leaps), curriculum bias (skewed framing/missing viewpoints) | drafts + research.md (uses source-type tags) | `reviews/audit-NN.html` + `audit-NN.md` (bias & validity scope only) |

**Audit dimensions (full audit):** engagement, pedagogy, coherence, grounding-consistency, bias & validity. The standalone trigger runs only the bias & validity dimension for users who want that check in isolation.

**Memory:** Reads `state.md` (context) + `research.md` (consistency baseline) + draft artifacts. Writes only `reviews/audit-NN.html` + `audit-NN.md`. Fresh start per bootcamp.

**Init Responsibility:** On invocation, read state.md + research.md + the specific draft(s) under review. Append a verdict line to state.md after producing the report.

**Activation Modes:** Both — interactive (direct audit for power users) and headless (called as subagent by Manager).

**Tool Dependencies:** None beyond the host. HTML report is a static file written to disk (no server).

**Design Notes:** Reviewer does NOT research and does NOT rewrite — that boundary keeps it honest (no temptation to "fix" by inventing). Grounding-consistency ties the three agents together: Reviewer is the only one who can catch Designer drifting from Researcher's cited material. Audit report is HTML because validation/analysis results are best consumed as a scored, scannable artifact.

**Relationships:** Called by Manager (service). Drives Manager revision via the report file. Can be invoked standalone by power users to audit an existing bootcamp.

---

## Configuration

Setup skill asks three questions; values become defaults the Manager pre-fills during intake. Runtime intake can always override per bootcamp.

| Variable | Prompt | Default | Result Template | User Setting |
| -------- | ------ | ------- | --------------- | ------------ |
| `bc_output_folder` | Where should generated bootcamps be saved? | `{project-root}/_bmad-output/bootcamps` | `{project-root}/{value}` | no |
| `bc_default_duration` | Default bootcamp duration? | `3 days` | `{value}` | no |
| `bc_default_format` | Default delivery format? | `online` | `{value}` | no |

- `bc_default_format` accepts: `online`, `offline`, `hybrid`.
- No user-only config variables beyond core BMad settings (`user_name`, `communication_language`).
- Manager has sensible fallbacks if config unset (asks at runtime). Config is a convenience default, not a hard dependency.
- Slide generation defaults to **OFF** at intake — user opts in per bootcamp. (Per Fase 6 review.)
- Reading list is a single global `reading-list.md` at root (cited references built from research.md). Per-day `day-N/readings.md` is optional and only *points* to entries in the global list — sources are never duplicated.
- reading-list entry shape: title, source/author, URL, access date, category (foundational/supporting/advanced), day-relevance, level.

## External Dependencies

No CLI tools or MCP servers require installation — the module relies on host capabilities the agent already has:

| Dependency | Used by | How the setup skill handles it |
| ---------- | ------- | ----------------------------- |
| subagents (host capability) | Manager (delegates to Researcher & Reviewer) | Note as required for the full review/grounding loop. Manager degrades gracefully (warns user, runs without audit/research delegation) if unavailable — but recommends a host with subagent support. |
| web search / URL-fetch tools | Researcher | Host capability, no install. The Researcher uses whatever web search and URL-fetch the host provides.
| None | Reviewer | Static HTML/MD files only — no server, no external tools. |

Setup skill does not install anything; it only records config and notes these dependencies in its confirmation output.

## UI and Visualization

The only UI artifact is the **Reviewer's HTML audit report** (`reviews/audit-NN.html`) — a static, scored, scannable file the user opens in a browser. No web app, no dashboard, no server.

A bootcamp-level overview dashboard (progress of generated days, audit scores over rounds) is a plausible future addition but is **deferred** — adding it now would bloat the module against the user's anti-bloat constraint. Revisit once the core flow proves out.

## Setup Extensions

Beyond collecting the three config variables, the setup skill:
- Creates the `bc_output_folder` directory on disk (resolved from `{project-root}`).
- Notes the subagent dependency in its confirmation output (does not install it).

No web app installation, external service config, or starter-file scaffolding beyond the output directory.

## Integration

**Standalone module.** Provides independent value to any expert who can't package their knowledge into a bootcamp, regardless of other installed modules. No parent module, no cross-module ordering dependencies, no skills that reference another module's capabilities.

Could be used alongside the bmm (software-development) module's agents, but there is no coupling — the bc module neither imports nor extends bmm.

## Creative Use Cases

- **Standalone research** — power user invokes Researcher directly for a one-off topic investigation, no bootcamp built.
- **Standalone audit** — power user invokes Reviewer on a bootcamp built elsewhere (or hand-written) for an engagement/pedagogy check.
- **One-day collapse** — give a 1-day topic and Manager auto-rename to seminar/webinar, collapsing the multi-day structure.
- **Mixed-level cohort without hand-holding** — Manager decides segmentation + differentiated tasks for a mixed-level group on its own.
- **Reusable pattern, fresh data** — fresh-start each bootcamp means the same curriculum skeleton can be re-applied to new topics with zero bleed between them.
- **Beginner vs power user** — beginner gets the full guided adaptive interview; power user runs headless with config/args then edits artifacts manually.
- **Two-format packaging** — for one bootcamp, generate both handout (self-study) and slide (live) from the same day content when the user opts slides on.

## Ideas Captured

<!-- Raw ideas from brainstorming — preserved for context even if not all made it into the plan -->
<!-- Write here freely during phases 1-2. Don't write structured sections until phase 3+. -->

- **Core pain (Abdul):** Sulit menentukan metode, kurikulum, isi, dll. saat membuat bootcamp. Rasa kesulitan ini mungkin dialami banyak orang lain juga.
- Module ini ditujukan untuk orang yang mau bikin bootcamp tapi bingung mulai dari mana (metode pengajaran, struktur kurikulum, isi materi).
- **Domain-agnostic** — bootcamp-nya macem-macem, nggak stuck di satu domain. Harus fleksibel lintas topik.
- **Ideal flow (Abdul):** User kasih satu topik → agent nanya kebutuhan lebih detail (materi bacaan, materi untuk live workshop, dll) → keluar output lengkap.
- **Persona pengguna:** Ahli di topiknya, TAPI nggak bisa deliver dalam bentuk bootcamp atau bacaan. Jadi knowledge-nya ada, packaging-nya yang nggak.
- **Pain paling mentok:** (a) penyusunan materi, (b) segmentasi peserta — apalagi kalau bikin kelompok/cohort.
- **Pertanyaan klarifikasi yang agent harus tanyakan:** tingkat peserta, durasi bootcamp, jumlah sesi, format, metode evaluasi, budget, SDM, rekomendasi.
- **Segmentasi peserta:** membagi peserta ke kelompok yang seimbang + menentukan materi & team assignment per kelompok.
- **Kelompok/cohort = salah satu format**, bukan inti wajib bootcamp. Bisa juga satu-per-peserta.
- **Bacaan vs live workshop:** adjustable — bisa dua output terpisah, atau dua format dari satu isi yang sama.
- **Deliverables WAJIB:** Silabus, Lesson plan, Handout (bacaan mandiri), Slide, Reading list/referensi.
- **Deliverables OPSIONAL:** Pembagian kelompok, Assignment, Penilaian/rubrik.
- **"Rekomendasi" = rekomendasi METODE bootcamp** (berdasar jawaban user).
- **Hal inti (the wow):** Alur end-to-end — rekomendasi metode → kurikulum → handout bacaan → slide (opsional) → reading list. Full komplit sesuai durasi yang user mau, ATAU generate per-day sesuai permintaan user.
- **Memori antar-bootcamp:** Fresh start. Tiap bootcamp berdiri sendiri, nggak inget yang sebelumnya.
- **Adaptasi interview berdasar lebar-topik:**
  - Lebih NICHE/spesifik → interview ke arah apa aja yang mau dibawa; kalau user mentok, agent kasih rekomendasi.
  - Lebih LUAS → tanya dulu apakah ada detail materi spesifik yang mau dimasukkan; kalau nggak, interview spesifik soal peserta dll, lalu hasil interview jadi input/referensi materi bootcamp.
- **Bootcamp sangat pendek (1 hari / half-day)** → diubah namanya jadi seminar/webinar (implikasi format).
- **Cohort tingkat campur aduk** → agent yang bikin decision: rekomendasi materi & task (agent memutuskan, bukan user).
- **Pembuat bootcamp:** power user & pemula dua-duanya dilayani.
- **Klarifikasi output (Fase 6/7):** reading-list = daftar SUMBER eksternal yang disitir (link ke sumber asli), dibuat Manager dari research.md — BUKAN konten yang Manager tulis (itu handout). Per-day readings = pointer ke global list, bukan duplikasi sumber.
- **Slide default OFF** di intake (user opt-in). Reviewer output = HTML + MD. Struktur folder = group-by-day (`day-N/`), artefak level bootcamp di root.
- **Nama agent final:** Researcher / **Manager** (main hub, bukan "Designer") / Reviewer.
- **Bias & Validity audit (Fase 6+):** Reviewer dapat dimensi audit ke-5 (bias & validity: source bias, claim validity, curriculum bias) DAN trigger terpisah buat dijalankan sendiri (power user). Researcher menambah tag tipe-sumber (faktual, bukan judgment) ke setiap citation supaya Reviewer punya bahan deteksi bias — bahan di Researcher, verdict di Reviewer.
- **Method library (Fase 5, grounded):** Manager's Intake & Method capability anchors method recommendation to 6 established curriculum-design frameworks — Backward Design (Wiggins & McTighe, 1998), Constructive Alignment (Biggs, 1996), 4C/ID (van Merriënboer, 1997), ADDIE/SAM (Allen & Sites, 2012), Kolb Experiential Learning (1984), Bloom's Taxonomy revised (Anderson & Krathwohl, 2001). Manager picks primary + supporting based on intake, cites the framework. Frameworks are stable textbook knowledge (carried in the agent, NOT sent to Researcher); topic content still goes to Researcher. Each framework entry carries its foundational citation (researched + verified) so the recommendation is defensible.
- **Agent-agnostic (Fase CM):** Skill logic generalized so it installs on any code/AI/terminal agent. Removed pi-specific tool/mechanism names: web_search/fetch_content → "the host's web search and URL-fetch tools"; pi-subagents → "invoke as a subagent if the host supports subagents". BMad packaging (customize.toml, _bmad/, bc-setup) kept — that is the install mechanism. Delegation = generic sub-agent only (no file fallback). bc-setup SKILL.md notes the subagent dependency in its confirm output.

## Build Roadmap

Recommended build order, driven by the data-flow dependency chain (each agent consumes the previous one's output):

1. **bc-agent-researcher** — build first. Simplest scope, no upstream dependencies, and it supplies the grounding (`research.md`) that Manager depends on and Reviewer checks against. Getting the citation discipline right first de-risks the whole module's anti-hallucination stance.
2. **bc-agent-manager** — build second. The core hub and largest skill. Can be tested against the real Researcher immediately (grounding flow end-to-end), with Reviewer stubbed until step 3.
3. **bc-agent-reviewer** — build last. It audits Manager's drafts, so building it once real drafts exist lets us test the audit + revision loop with concrete material. This closes the 3-agent loop.

Rationale: research → generate → audit mirrors the runtime flow, so each skill is testable against the real upstream output as it's built. Building Manager before Reviewer is intentional — Manager's "delegate audit" capability is wired against Reviewer's documented file contract (`reviews/audit-NN.html` + `.md`), which is fixed in this plan, so the contract exists before the Reviewer skill does.

**Next steps:**

1. Build each skill using **Build an Agent (BA)** — share this plan document as context so the builder sees the full architecture and contracts.
2. When all three skills are built, return to **Create Module (CM)** to scaffold the module infrastructure (setup skill + module.yaml + help CSV).
