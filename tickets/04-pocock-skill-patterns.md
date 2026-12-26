# Extract transferable patterns from Matt Pocock's skills

Map: 03
Type: research
Status: resolved

## Question

Which design patterns in Matt Pocock's relevant skills are worth mirroring in the three research skills — `skills/grill-research.md`, `skills/run-ticket.md`, `skills/two-axis-audit.md` — and which behaviours are code-specific and should be dropped?

Sources: the clone at `D:\AI\Matt-Pocock-skills` (v1.3.2), especially the `SKILL.md` files for `grill-with-docs`, `domain-modeling`, `research`, `to-spec`, `to-tickets`, `implement`, `code-review`, `prototype` (under `skills/engineering/`) and `grilling`, `handoff`, `writing-for-agents` (under `skills/productivity/`), plus their companion files.

Deliver a cited Markdown note at `notes/04-pocock-skill-patterns.md`: for each research skill, the patterns to mirror, the Matt primitives it should call by name, and the wrapper logic that is genuinely new for research. Every claim points to a source file path (and line/section where useful).

## Answer

- Note: `notes/04-pocock-skill-patterns.md` (captured on branch `research/pocock-skill-patterns`)
- Branch: `research/pocock-skill-patterns`
- Commit: `541bdab3fe10fab241d73bb3ad065656b60b8d0d`
- Push: succeeded to `origin/research/pocock-skill-patterns` (no PR)

Gist:
- Mirror Matt's thin-wrapper, design-tree/frontier, glossary/ADR-gate, primary-source cited-file, fresh-context and two-axis review mechanics; call model-invoked primitives by name (`grilling`, `domain-modeling`, `research`, `writing-for-agents`), while `handoff` is user-invoked in v1.3.2 and must be mirrored as a pattern rather than Skill-invoked.
- Drop code-specific machinery: git fixed-point diff and Fowler smells from `code-review`, TDD/typecheck/tests and vertical slicing from `implement`/`to-tickets`, HTML/UI prototype mechanics, `to-spec`'s code template, and code cross-referencing in `domain-modeling`.
- New research wrapper logic: research frontier (question, hypotheses, exclusions, definitions, evidence standards, stopping point), scoped research brief, fresh-session input contract, falsifiable per-ticket artifact, explicit stopping rule, write-back to `notes/`/`SOURCES.md`/`HANDOFF.md`, human spot-check, and a research standards checklist (citation hygiene, math/logic, neutrality) for the two-axis audit.
- Guards worth carrying: research/review sub-agent nesting, missing-brief handling ("no brief/spec available"), independent parallel sub-agents, and no merged cross-axis winner.
