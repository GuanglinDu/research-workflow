# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with an AI-aided generic scientific researh skills in this repository.

## Overview

This repository *designs* a **scientific research workflow** that adapts Matt Pocock's AI coding workflow to scientific research. It is documentation-only Markdown: there is no code, package manifest, or build, lint, or test tooling. No commands exist; do not invent any. v0 explicitly excludes scripts, tooling, plugins, and non-Markdown packaging.

This is a meta-repo, not a research project. An instantiated research project has its own layout (`SPEC.md` research brief, `SOURCES.md`, `tickets/`, `notes/`, `HANDOFF.md`, `skills/` — see `SPEC.md` §4). (§4 is provisional: it predates the skill-dir restructure and still shows flat `skills/*.md`; ticket 09 settles the project layout.) Watch for overloaded terms: `SPEC.md` is the workflow spec here but the research brief in a project; "ticket" means a wayfinder design ticket here (03–11) and an atomic research ticket in a project.

`README.md` carries the thesis and links. `rules/Gall's-law.md` is the governing principle: a working complex system evolves from a simple working one, so build the smallest v0 that works and grow from real problems — do not design in one big stride.

## Matt Pocock primitives

The v0 skills are thin wrappers over Matt Pocock's skills (installed plugin `mattpocock-skills`; reference clone at `D:\AI\Matt-Pocock-skills` v1.3.2). Call the primitives by name (`grilling`, `domain-modeling`, `research`, `writing-for-agents`) instead of rewriting them. `handoff` is user-invoked in that version, so mirror its rules instead of Skill-invoking it. Patterns and sources: `tickets/04-pocock-skill-patterns.md`; the detailed note is `notes/04-pocock-skill-patterns.md` on branch `research/pocock-skill-patterns` (commit 541bdab), not present on the current branch.

## The v0 workflow

Defined by `SPEC.md` and being worked out in tickets 03–11:

- **`grill-research`** — interview the researcher relentlessly to lock question, hypotheses, exclusions, definitions, evidence standards, stopping point, and deliverables. Writes settled terms to `GLOSSARY.md` and gated decisions to `docs/adr/`; ends by writing the scoped research brief to `SPEC.md`.
- **`run-ticket`** — execute one atomic research ticket per fresh session, given only `SPEC.md`, the ticket, and the relevant slice of `SOURCES.md`. Output is a falsifiable artifact (claim-to-source mapping, table, calculation) in `notes/`, with write-backs to `SOURCES.md` and `HANDOFF.md`.
- **`two-axis-audit`** — Axis 1 (standards: citation hygiene, math/logic, neutrality) and Axis 2 (spec: does the output answer the brief), plus a human spot-check gate.

Evidence bar: every research ticket yields a falsifiable artifact, and the researcher spot-checks primary claims and equations.

`SPEC.md` was synthesized from the two 2026-12-23 captures in `refs/` and cites them inline as `[DDG]` and `[GOOG]`; keep that convention when extending it.

## Current state

Verify against `tickets/` before relying on this. Empty placeholder files mean "not written yet", not a failure.

- Active wayfinder map: `tickets/03-scientific-research-workflow-v0-map.md`. Ticket 04 is resolved; 05 is the frontier (06–09 are blocked by 05, 10 by 06–09, 11 by 10).
- Work is uncommitted on branch `try-with-wayfinder`, which restructures skills from the flat `skills/<name>.md` files ticket 03 still describes into native skill dirs `skills/<name>/SKILL.md`. Only `skills/grill-research/SKILL.md` has content; `create-ticket`, `init-research`, `run-ticket`, and `two-axis-audit` are empty. (`create-ticket` and `init-research` are not yet mentioned in the map.)
- `SOURCES.md`, `HANDOFF.md`, `tickets/01-scope-and-terms.md`, `tickets/02-evidence-matrix.md`, and `notes/` are empty on this branch.

## Conventions

- **Markdown only** — no scripts or tooling unless explicitly requested.
- **Skills** live at `skills/<kebab-name>/SKILL.md` with YAML frontmatter (`name`, `description`; `grill-research` also sets `disable-model-invocation: true`, i.e. user-invoked). `grill-research` calls the global `mattpocock-skills:*` primitives via the Skill tool and tells the user and stops if either of the two initial primitives fails to load; mirror that for the other skills.
- **Tickets** are numbered sequentially with a zero-padded prefix, `NN-kebab-slug.md`.
- Do not create files in `notes/` or elsewhere speculatively; when filling a placeholder, write only that document and preserve existing names and numbering.

## Agent skills

### Issue tracker

Issues live as numbered markdown files in `tickets/`; there is no external tracker. Rules: `docs/agents/issue-tracker.md`.

Wayfinder mechanics (used by the current map): the map file `tickets/NN-<effort>-map.md` holds Destination / Notes / Decisions-so-far / Not yet specified / Out of scope. Child tickets carry `Map: NN`, `Type: research|prototype|grilling|task`, `Status: claimed|resolved` (no `Status:` = open and unclaimed), and `Blocked by: NN, ...`. The frontier is the lowest-numbered open, unblocked, unclaimed child; claim it by setting `Status: claimed` and saving before any work. Resolve by appending `## Answer`, setting `Status: resolved`, and appending a context pointer (gist + link) to the map's Decisions-so-far.

### Triage labels

Five canonical triage roles using the default label strings (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root, created lazily. See `docs/agents/domain.md`.
