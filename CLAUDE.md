# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository defines a **scientific research workflow** inspired by Matt Pocock's AI coding workflow (per `README.md`, the only file with content). It is a **documentation-only scaffold**: there is no code, no package manifest, and no build, lint, or test tooling. Do not invent commands — none exist yet.

## Current state (as of 2026-12-24)

- The repo has **no commits yet**; everything is untracked on `main`.
- `README.md` and `SPEC.md` (synthesized from `refs/` web-search references) have content. `SOURCES.md`, `HANDOFF.md`, all files in `skills/` and `tickets/`, and `notes/` are **empty placeholders**.
- Before relying on any of these documents, check whether it is still empty — treat placeholders as "not written yet", not as missing failures.

## Layout

```text
.
├── README.md          # One-line project thesis
├── SPEC.md            # Workflow specification synthesized from refs/
├── SOURCES.md         # (placeholder) references / citations
├── HANDOFF.md         # (placeholder) session handoff notes
├── notes/             # Free-form working notes (empty)
├── refs/              # Raw source material (web-search result captures)
├── skills/            # Reusable process definitions, one kebab-case .md per skill
│   ├── grill-research.md
│   ├── ticket-runner.md
│   └── two-axis-audit.md
└── tickets/           # Work items, numbered NN-kebab-slug.md
    ├── 01-scope-and-terms.md
    └── 02-evidence-matrix.md
```

## Conventions to follow

- **Markdown only** — no scripts or tooling unless explicitly requested.
- **Skills** live in `skills/<kebab-name>.md`; the file name is the skill name (e.g. `grill-research`, `ticket-runner`, `two-axis-audit`). These mirror the global Claude Code skill names in `~/.claude`, but be aware the project files are currently empty — do not assume they contain the global skill's instructions.
- **Tickets** are numbered sequentially with a zero-padded prefix, `NN-kebab-slug.md`.
- Keep `SPEC.md` (what the workflow is), `SOURCES.md` (external references), and `HANDOFF.md` (session-to-session state) as the canonical top-level documents when filling them in.

## Editing guidance

- Do not create files in `notes/` or elsewhere speculatively; the directory structure is intentional and minimal.
- When asked to fill in a placeholder (e.g. a ticket or skill), write only that document and preserve the existing file names and numbering.
