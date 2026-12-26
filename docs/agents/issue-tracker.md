# Issue tracker: Local Markdown

Issues and specs for this repo live as markdown files in `tickets/` inside this repository. There is no external tracker.

## Conventions

- One ticket per file: `tickets/NN-kebab-slug.md`, numbered sequentially from `01` with a zero-padded prefix, never a single combined tickets file.
- The canonical spec is `SPEC.md` at the repo root; any other spec is a markdown file at a path the user names.
- Triage state is recorded as a `Status:` line near the top of each ticket file (see `triage-labels.md` for the role strings).
- Comments and conversation history append to the bottom of the file under a `## Comments` heading.
- Markdown only — no scripts or tooling.

## When a skill says "publish to the issue tracker"

Create a new numbered file in `tickets/` using the next free `NN`, following the naming convention above.

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path in `tickets/`. The user will normally pass the path or the ticket number directly.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a ticket file with one **child** ticket file per ticket.

- **Map**: a file `tickets/NN-<effort>-map.md` holding the Destination / Notes / Decisions-so-far / Not yet specified / Out of scope body. Its number `NN` is what its children reference.
- **Child ticket**: a numbered file in `tickets/` carrying a `Map: NN` line (the map's number) with the question in the body. A `Type:` line records the ticket type (`research`/`prototype`/`grilling`/`task`); a `Status:` line records `claimed`/`resolved`; no `Status:` line means open and unclaimed.
- **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
- **Frontier**: scan `tickets/` for files with `Map: NN` that are open, unblocked, and unclaimed; first by number wins.
- **Claim**: set `Status: claimed` and save before any work.
- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then append a context pointer (gist + link) to the map's Decisions-so-far.
