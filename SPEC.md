# SPEC.md — Research Workflow Specification

> Provisional specification synthesized from two AI-search references (2026-12-23):
> - **DDG** = `refs/How-to-create-a-scientific-research-workflow-based-on-Matt-Pocock-AI-Coding-skills_Duckduckgo-20261223.md`
> - **GOOG** = `refs/How-to-create-a-scientific-research-workflow-based-on-Matt-Pocock-AI-Coding-skills_Google-AI-overview-20261223.md`
>
> Sources are cited inline as `[DDG]` and `[GOOG]`. Where the two overlap, they are merged.

## 1. Core Idea

Adapt Matt Pocock's AI coding workflow (alignment → decomposition → execution → review) to scientific research. Replace code-centric artifacts with **specs, atomic research tickets, fresh-context loops, and two-axis verification**. Use the AI agent to read and organize evidence, but keep judgment and decision-making with the researcher. [DDG] [GOOG]

The goal is to turn a **broad topic → narrow question → cited findings → decision**, and to keep every session inside the model's "smart zone" (roughly the first 100k–150k tokens) instead of letting one long chat degrade. [DDG] [GOOG]

## 2. Workflow Stages

### Stage 1 — Grill → Scope & Vocabulary Lock
Before pulling sources, have the agent interrogate the research question, hypotheses, exclusions, and definitions (mirroring `/grill-me` / `/grill-with-docs`). Build a shared glossary so terms don't drift across notes. [GOOG]

Define what you need to know [DDG]:
- Turn a broad topic into a narrow, answerable question (e.g. how one API behaves in a particular version).
- State the scope, what evidence counts, and what would make the question answered.
- If the topic is too large for one session, split it into smaller questions rather than requesting an open-ended survey.

### Stage 2 — Spec / PRD → Research Brief (`SPEC.md`)
Lock the deliverables, inclusion/exclusion criteria, evidence standards, and open questions in one Markdown file **before** cutting tasks. [GOOG]

### Stage 3 — Delegate Source Work
Ask a background agent to investigate using **primary sources** — official documentation, source code, specifications, first-party APIs. [DDG]
- Trace each finding to the source that supports it. [DDG]
- Save results as a cited Markdown file in the repo. [DDG]
- Keep working while the agent reads, then review its citations and claims yourself. A citation lets you check a claim but does **not** guarantee the source is trustworthy or the interpretation correct. [DDG]

### Stage 4 — Tickets / DAG → Atomic Investigation Units
Split the brief into independent, dependency-ordered tickets — e.g.:
- Ticket 01: baseline literature & definitions (`tickets/01-scope-and-terms.md`)
- Ticket 02: evidence matrix (`tickets/02-evidence-matrix.md`)
- Ticket 03: counterarguments & failure modes
- Ticket 04: numerical / benchmark comparison

Run **one ticket per fresh session**. [GOOG]

### Stage 5 — Prototype / Tracer Bullet → Spike Pass
Run a quick, throwaway pass to verify whether sources, datasets, or equations are actually tractable before committing to a full synthesis. [GOOG]

### Stage 6 — Implement Loops → Fresh-Context Execution
Execute one ticket at a time with explicit handoff notes (`HANDOFF.md`). **Clear context between runs rather than compacting endlessly.** [GOOG]
- Pass only `SPEC.md`, the current ticket, and the relevant slice of `SOURCES.md`. [GOOG]
- Research files are not automatically loaded into later sessions — explicitly bring a past research file back into context when needed. [DDG]

### Stage 7 — Two-Axis Review → Audit Passes
Run two separate review prompts/passes: [GOOG]
- **Axis 1 — Standards:** citation hygiene, math/logic checks, neutrality.
- **Axis 2 — Spec:** whether the output actually answered the brief.

## 3. Open Questions → Decision Tickets

For longer projects, track unresolved questions as decision tickets and resolve each through the method that fits [DDG]:

| Need | Approach |
|------|----------|
| External fact | Research |
| Your own preference or decision | Discussion or interview |
| Whether an approach works in your codebase / data | Prototype |

Set a **stopping point** for each ticket. Research supports a decision; it does not make the decision for you. [DDG]

For lasting decisions, record the decision separately (e.g. an ADR); keep research notes for facts that may change. [DDG]

## 4. Repository Layout

```text
research-project/
├── SPEC.md                 # Locked research question, scope, glossary, evidence standards
├── SOURCES.md              # Verified primary links, DOIs, datasets
├── tickets/
│   ├── 01-scope-and-terms.md
│   └── 02-evidence-matrix.md
├── notes/                  # One output file per ticket
├── HANDOFF.md              # State transferred between sessions
└── skills/
    ├── grill-research.md
    ├── ticket-runner.md
    └── two-axis-audit.md
```

[GOOG] (this matches the current repo scaffold)

## 5. Anti-"Slop" Guardrails

In coding, tests, deep modules, and model split prevent silent drift. For research [GOOG]:

- **Falsifiable outputs per ticket:** tables, claim-to-source mappings, extracted parameters, or reproducible scripts — not generic summaries.
- **Clear over compact:** start a new session per ticket; pass only `SPEC.md`, the current ticket, and the relevant slice of `SOURCES.md`.
- **Separate "pull" from "push" context:** keep style/formatting rubrics in a review pass so drafting sessions stay focused on extraction.
- **Human QA gate:** spot-check primary claims, equations, and edge cases yourself before merging into a final draft.

## 6. Source Summary

| Topic | DDG | GOOG |
|-------|-----|------|
| Question narrowing, scope, evidence criteria | ✔ detailed | ✔ (Scope & Vocabulary Lock) |
| Primary-source delegation, cited Markdown output | ✔ detailed | ✔ (via brief + sources) |
| Decision tickets & resolution methods | ✔ detailed | — |
| Fresh sessions / context management | ✔ (reuse findings explicitly) | ✔ (smart zone, HANDOFF.md, clear over compact) |
| Pipeline mapping to Pocock's stages | — | ✔ |
| Folder & skill layout | — | ✔ (matches repo) |
| Two-axis audit, anti-slop guardrails | — | ✔ |
