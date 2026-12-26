# Scientific research workflow v0

## Destination

A generic, minimal working research-workflow v0: `skills/grill-research.md`, `skills/run-ticket.md`, and `skills/two-axis-audit.md` written, and the loop exercised once end-to-end on a small generic test question — composed on Matt Pocock's installed primitives, meeting the evidence bar (falsifiable per-ticket artifact + human spot-check of primary claims).

## Notes

- Domain: adapting Matt Pocock's AI coding skills (`D:\AI\Matt-Pocock-skills`, v1.3.2; installed plugin `mattpocock-skills` v1.3.1) into a generic scientific-research workflow.
- Read before working: `SPEC.md` (rough howtos), `CLAUDE.md` (repo conventions + Gall's law), `docs/agents/*.md` (tracker / triage labels / domain docs).
- Gall's law: build the smallest thing that works, then grow from real problems; no big-stride design.
- Compose on Matt's primitives by name (`grilling`, `domain-modeling`, `research`, `handoff`, `writing-for-agents`); don't rewrite them.
- v0 skills are plain Markdown in `skills/<name>.md`, followed in-session ("follow `skills/<name>.md`"); no packaging, no scripts.
- Evidence bar: every research ticket yields a falsifiable artifact (claim-to-source mapping / table / calculation); the researcher spot-checks primary claims and equations.
- Execution is in scope for this map: after the design tickets resolve, task tickets write the v0 skills and run the test.

## Decisions so far

- [Extract transferable patterns from Matt Pocock's skills](04-pocock-skill-patterns.md): mirror Matt's thin-wrapper, design-tree, glossary/ADR-gate, cited primary-source, fresh-context and two-axis review patterns; drop code-specific machinery; call model-invoked primitives by name (`grilling`, `domain-modeling`, `research`, `writing-for-agents`); `handoff` is user-invoked, so mirror its rules instead. Detail: `notes/04-pocock-skill-patterns.md` on branch `research/pocock-skill-patterns` (541bdab).

## Not yet specified

- What breaks when a research question needs non-literature evidence (datasets, equations/code, experiments) — sharpens after the test question is exercised.
- v0.1 improvements the test exercise surfaces.
- Whether/where `GLOSSARY.md` and `docs/adr/` fit inside an instantiated research project.

## Out of scope

- Scripts, tooling, plugins, or other non-Markdown packaging (including restructuring into native Claude Code skills for now).
- Adapting Matt's code-specific skills (`tdd`, `implement`, `implement-spec`, `pr`, `triage`, `diagnosing-bugs`, `wizard`, `improve-codebase-architecture`, `codebase-design`, `ask-matt`, `retro`).
- Parallel / multi-question automation.
- Anything past one exercise of v0.
