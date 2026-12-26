---
name: grill-research
description: A relentless interview to sharpen a research question, which also writes the research brief, GLOSSARY.md, and ADRs as we go. Use when scoping or refining a research question.
disable-model-invocation: true
---

# grill-research

Interview the researcher relentlessly about a research question until you share one understanding of it, and write the settled vocabulary and lasting decisions to disk as you go.

Call the Skill tool twice, for `grilling` and `domain-modeling` (installed as `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling`). Both are required: `grilling` runs the interview, `domain-modeling` writes `GLOSSARY.md` and ADRs. If either fails to load, say so and stop.

Then run the interview as `grilling` prescribes. This file adds what research needs on top of it.

## The research frontier

Start from the researcher's broad topic or draft question. The design tree's frontier has research-specific branches that every question must settle:

- **Question**: the narrow, answerable question; not an open-ended survey. A topic too large for one session splits into smaller questions.
- **Hypotheses**: what the researcher expects, and what result would surprise them.
- **Exclusions**: what is out of scope.
- **Definitions**: the terms that must not drift; settle them into `GLOSSARY.md` as they resolve.
- **Evidence standards**: what counts as evidence (primary sources, inclusion and exclusion criteria, the source quality required).
- **Stopping point**: what would make the question answered. Research supports a decision; it never makes it for the researcher.
- **Deliverables**: the falsifiable artifacts the question must produce (claim-to-source mapping, table, extracted parameters), not a generic summary.

There is no question cap: if the interview runs long, the scope is too big, so split the question.

## Research moves

- Where `domain-modeling` says to cross-reference with code, cross-reference with `SOURCES.md`, `notes/`, and the brief instead. Past research files are not auto-loaded; read them explicitly.
- Facts about sources are the agent's job. Decisions about the research are the researcher's.
- A resolved term appears in `GLOSSARY.md` while the session runs. If none does, `domain-modeling` did not load: say so and stop.
- Only a decision that passes `domain-modeling`'s three ADR gates goes to `docs/adr/`. Facts that may change stay in notes and `SOURCES.md`.
- `GLOSSARY.md` holds the project's own research vocabulary; generic textbook terms stay out.

## The research brief

When the frontier is empty and the researcher confirms shared understanding, write the scoped research brief to `SPEC.md` at the project root. This is a separate synthesis pass: record what was discussed, don't interview again. Anything in the brief the researcher never said is a defect.

The brief locks:

- the question, scope, and exclusions
- hypotheses
- the required deliverables
- evidence standards
- stopping criteria
- open questions

Write it in the glossary's vocabulary and respect the ADRs. `GLOSSARY.md` and `docs/adr/` outlive the session; the brief is a snapshot of this question. Call `writing-for-agents` (installed as `mattpocock-skills:writing-for-agents`) for the wording.

The session is done when the frontier is empty, the researcher confirms shared understanding, and `SPEC.md` holds the brief.
