# How to create an AI workflow for my research tasks based on Matt Pocock's AI coding workflow?

To adapt Matt Pocock’s AI coding workflow for research tasks, replace code-centric artifacts with specs, atomic research tickets, fresh-context loops, and two-axis verification—keeping every session inside the model's "smart zone" (roughly the first ~100k–150k tokens) instead of letting one long chat rot.

1. Map Pocock’s Pipeline to Research

Pocock’s workflow separates alignment, decomposition, execution, and review so agents don't invent requirements or degrade over long threads. Translate each stage like this:
• Grill → Scope & Vocabulary Lock: Have the agent interrogate your research question, hypotheses, exclusions, and definitions before pulling sources (mirroring /grill-me or /grill-with-docs). Build a shared glossary so terms don't drift across notes.
• Spec / PRD → Research Brief (SPEC.md): Lock the deliverables, inclusion/exclusion criteria, evidence standards, and open questions in one markdown file before cutting tasks.
• Tickets / DAG → Atomic Investigation Units: Split the brief into independent, dependency-ordered tickets (e.g., Ticket 01: baseline literature & definitions, Ticket 02: counterarguments & failure modes, Ticket 03: numerical/benchmark comparison)—one ticket per fresh session.
• Prototype / Tracer Bullet → Spike Pass: Run a quick, throwaway pass to verify whether sources, datasets, or equations are actually tractable before committing to a full synthesis.
• Implement Loops → Fresh-Context Execution: Execute one ticket at a time with explicit handoff notes (HANDOFF.md) and clear context between runs rather than compacting endlessly.
• Two-Axis Review → Audit Passes: Run two separate review prompts/passes: Axis 1 (Standards) for citation hygiene, math/logic checks, and neutrality; Axis 2 (Spec) for whether the output actually answered the brief.


2. Set Up a Minimal Folder & Skill Layout

You can borrow Pocock’s markdown-skill conventions (via his skills repo if you already use Claude Code or compatible agents), or keep a lightweight research repo:

research-project/
├── SPEC.md                 # Locked research question, scope, glossary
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


3. Enforce Anti-"Slop" Guardrails for Research

In coding, Pocock uses tests, deep modules, and model split (faster models for execution, heavier reasoning for review) to prevent silent drift. For research:
• Require falsifiable outputs per ticket: Tables, claim-to-source mappings, extracted parameters, or reproducible scripts—not generic summaries.
• Clear over compact: Start a new session per ticket; pass only SPEC.md, the current ticket, and the relevant slice of SOURCES.md.
• Separate "pull" from "push" context: Keep style/formatting rubrics in a review pass so drafting sessions stay focused on extraction.
• Keep a human QA gate: Spot-check primary claims, equations, and edge cases yourself before merging into a final draft.

For deeper background on the mechanics behind the loop, see Matt Pocock's AI Coding Workflow: A Full Walkthrough, My 7 Phases Of AI Development, and How We Run AI Coding Pipelines: Matt Pocock's Method.
Share a few details so I can draft the exact ma

