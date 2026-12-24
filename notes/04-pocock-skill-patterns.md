# 04 - Transferable patterns from Matt Pocock's skills

Cited reference note for ticket 04. Clone inspected: `D:\AI\Mat-Pocock-skills`, package version 1.3.2, HEAD `6634aff` (`v1.3.2-70-g6634aff`); line numbers below come from this clone. Installed plugin is v1.3.1 (`RW:tickets/03-scientific-research-workflow-v0-map.md:9`).

Citation key:
- `MP:` = `D:\AI\Mat-Pocock-skills\`
- `RW:` = `D:\AI\research-workflow\`

Repo constraint: v0 composes on Matt's primitives by name - `grilling`, `domain-modeling`, `research`, `handoff`, `writing-for-agents` - without rewriting them; the three skills are plain Markdown followed in-session, with no packaging or scripts (`RW:tickets/03-scientific-research-workflow-v0-map.md:12-13,29`).

## Quick map

| Research skill | Mirror these patterns | Matt primitives to call by name | Drop as code-specific | Genuinely new research wrapper logic |
|---|---|---|---|---|
| `grill-research` | `grilling` rounds/frontier; `domain-modeling` glossary + ADR gates; `to-spec` synthesize-after-interview | `grilling`, `domain-modeling`, `writing-for-agents` | code cross-ref; `to-spec` code template; code-framed ADR examples | research frontier (question, hypotheses, exclusions, definitions, evidence standards, stopping point); research brief; stopping criteria |
| `run-ticket` | `research` primary-source cited file; `implement` ticket-led run; `to-tickets` ticket shape/fresh context; `handoff` content rules; `wayfinder` research-ticket resolution | `research`, `domain-modeling`, `writing-for-agents`; `handoff` rules as pattern (user-invoked) | TDD/seams/tests, vertical slicing, prototype HTML/UI, git commit/review, handoff temp dir | fresh-session input contract; falsifiable artifact; stopping rule; write-back to notes/SOURCES/HANDOFF; human spot-check; nesting guard |
| `two-axis-audit` | `code-review` two independent axes, parallel sub-agents, no reranking, cited findings | `writing-for-agents`; optional `research` / `domain-modeling`; never `code-review` | git fixed point/diff, coding standards, Fowler smells, "tooling-enforced" skip | Axis 1 research standards (citation hygiene, math/logic, neutrality); Axis 2 against the brief; human QA gate; recursion guard |

## 0. Cross-cutting findings

### 0.1 Which "primitives" can actually be called by name

Matt splits skills by who can invoke them: user-invoked skills set `disable-model-invocation: true` and "no other skill can" invoke them; model-invoked skills are callable by other skills (`MP:skills/productivity/writing-for-agents/SKILL-MECHANICS.md:5-14`; `MP:README.md:219`).

| Primitive | Invocation | Callable from a research skill? | Evidence |
|---|---|---|---|
| `grilling` | model-invoked | yes | `MP:skills/productivity/grilling/SKILL.md:1-4`; `MP:README.md:265` |
| `domain-modeling` | model-invoked | yes | `MP:skills/engineering/domain-modeling/SKILL.md:1-4`; `MP:README.md:245` |
| `research` | model-invoked | yes | `MP:skills/engineering/research/SKILL.md:1-4`; `MP:README.md:243` |
| `writing-for-agents` | model-invoked | yes (writing reference) | `MP:skills/productivity/writing-for-agents/SKILL.md:1-4`; `MP:README.md:266` |
| `handoff` | user-invoked | **no - mirror its rules** | `MP:skills/productivity/handoff/SKILL.md:5`; `MP:skills/productivity/writing-for-agents/SKILL-MECHANICS.md:10`; `MP:README.md:258` |
| `code-review` | model-invoked | callable, but code-specific - mirror only | `MP:skills/engineering/code-review/SKILL.md:1-4`; `MP:README.md:247` |
| `prototype` | model-invoked | callable, but code-shaped - mirror only | `MP:skills/engineering/prototype/SKILL.md:1-4`; `MP:README.md:241` |
| `grill-with-docs`, `to-spec`, `to-tickets`, `implement`, `wayfinder` | user-invoked | no - patterns to mirror | `MP:skills/engineering/grill-with-docs/SKILL.md:4`; `MP:skills/engineering/to-spec/SKILL.md:4`; `MP:skills/engineering/to-tickets/SKILL.md:4`; `MP:skills/engineering/implement/SKILL.md:4`; `MP:skills/engineering/wayfinder/SKILL.md:4` |

**Consequence for ticket 07:** ticket 07 lists `handoff` among the primitives `run-ticket` calls by name (`RW:tickets/07-run-ticket-skill.md:9`), but `handoff` is user-invoked in v1.3.2. `run-ticket` cannot Skill-invoke it: mirror `handoff`'s content rules into `HANDOFF.md` (and/or tell the human to run `/handoff`).

### 0.2 Writing rules for all three skills (`writing-for-agents`)

- **Thin wrapper over the primitive.** `grill-with-docs` is one line: "Call the Skill tool twice, for 'grilling' and 'domain-modeling'" (`MP:skills/engineering/grill-with-docs/SKILL.md:7`); `grill-me` is one line calling `grilling` (`MP:skills/productivity/grill-me/SKILL.md:7`). The primitive is the single source of truth for the technique; wrappers call it instead of rewriting it (`MP:docs/productivity/grilling.md:19,86`).
- **Name the primitives explicitly and check they loaded.** Models sometimes load `grilling` and skip `domain-modeling`, or improvise the interview (`MP:docs/productivity/grilling.md:72-73`; `MP:docs/engineering/domain-modeling.md:9`). Matt's wrappers still say "Call the Skill tool twice, for..." (`MP:skills/engineering/grill-with-docs/SKILL.md:7`; `MP:skills/engineering/wayfinder/SKILL.md:79,111,124`).
- **Completion criteria on every step.** Strongest criteria are checkable and exhaustive; vague bounds invite premature completion (`MP:skills/productivity/writing-for-agents/SKILL.md:45-52`). This fills Matt's own research gap: the `research` skill "has no stopping criterion" (`MP:docs/engineering/research.md:57`).
- **Leading words and positive phrasing.** Short pretrained concepts carry behaviour in few tokens, while negations drag the forbidden behaviour into context (`MP:skills/productivity/writing-for-agents/SKILL.md:61-74`). Existing research vocabulary to use: *falsifiable artifact* (`RW:SPEC.md:93`), *stopping point* (`RW:SPEC.md:66`), *claim-to-source mapping* (`RW:tickets/07-run-ticket-skill.md:9`).
- **Context pointers and one source of truth.** Reference other artifacts by path; never duplicate them (`MP:skills/productivity/writing-for-agents/SKILL.md:10-18,78-80`; `MP:skills/productivity/handoff/SKILL.md:14`). Pass only brief + ticket + SOURCES slice (`RW:SPEC.md:48,94`).
- **Drop Claude Code packaging.** Frontmatter syntax, `disable-model-invocation`, router skills (`MP:skills/productivity/writing-for-agents/SKILL-MECHANICS.md:5-22`) are plugin mechanics; v0 is plain Markdown in `skills/` with no packaging (`RW:tickets/03-scientific-research-workflow-v0-map.md:13,29`). Keep only the invocation distinction in 0.1 for deciding what can be called.

### 0.3 Known failures to guard in the wrappers

- **Named primitives silently not loading.** `grill-with-docs` can run with no `GLOSSARY.md` because the model never loaded `domain-modeling` (`MP:docs/productivity/grilling.md:72-73`; `MP:docs/engineering/domain-modeling.md:9`). Have the wrapper state the two calls and verify the artifacts appear.
- **Research sub-agent nesting.** `research` tells its caller to spawn a background agent and does not restrict the agent type, so the child can follow the same instructions again; one reported run cost ~450k tokens across three overlaps (`MP:docs/engineering/research.md:35-37`). Guard: an agent already inside a research subagent performs the work directly (`MP:docs/engineering/research.md:35`). The opposite failure also exists: a "never re-delegate" instruction can make the background agent decline silently (`MP:docs/engineering/research.md:37`).
- **Review sub-agent recursion.** `code-review` sub-agents can re-invoke the skill and fan out (50+ agents reported); append "Do not invoke `/code-review` or spawn additional agents: perform this review directly" to each sub-agent brief (`MP:docs/engineering/code-review.md:59-61`). The research analog is a "perform this audit directly" line.

## 1. `grill-research`

Job in the workflow: Stage 1-2 - interview the question, hypotheses, exclusions and definitions, then lock a scoped research brief and stopping criteria (`RW:SPEC.md:17-26`; `RW:tickets/06-grill-research-skill.md:9`).

### Patterns to mirror

| Pattern | What to copy | Source |
|---|---|---|
| Design tree, frontier, rounds | Map the subject as a design tree; each round asks the whole frontier (questions whose prerequisites are settled), then waits; answers move the frontier outward | `MP:skills/productivity/grilling/SKILL.md:6-8,26` |
| Round format | Numbered questions with a recommended answer; word each so "yes" accepts the recommendation | `MP:skills/productivity/grilling/SKILL.md:10-24` |
| Facts vs decisions | Facts are the agent's job (dispatch a fresh-context sub-agent for environment facts); decisions are the user's; never answer your own questions | `MP:skills/productivity/grilling/SKILL.md:28`; `MP:docs/productivity/grilling.md:29` |
| Stop gate | Done when the frontier is empty; do not act until the user confirms shared understanding | `MP:skills/productivity/grilling/SKILL.md:30` |
| Glossary discipline | Challenge terms that conflict with `GLOSSARY.md`; sharpen fuzzy or overloaded words; invent concrete scenarios; update `GLOSSARY.md` inline | `MP:skills/engineering/domain-modeling/SKILL.md:44-54,60-62` |
| Glossary is glossary-only | Tight definitions, bold cross-references, `_Avoid_` synonyms; no implementation detail, no spec, no scratch pad | `MP:skills/engineering/domain-modeling/SKILL.md:64`; `MP:skills/engineering/domain-modeling/GLOSSARY-FORMAT.md:27-31` |
| ADR gate | Offer an ADR only when hard to reverse, surprising without context, and a real trade-off; one-paragraph template; create directories lazily | `MP:skills/engineering/domain-modeling/SKILL.md:40,66-74`; `MP:skills/engineering/domain-modeling/ADR-FORMAT.md:11-15,32-40` |
| Synthesize after interviewing | Writing the spec is a separate, non-interview pass that synthesizes what was discussed, uses the glossary vocabulary, respects ADRs, and lists real out-of-scope items | `MP:skills/engineering/to-spec/SKILL.md:7,13,67-69`; `MP:docs/engineering/to-spec.md:26-28,71` |
| Stateful wrapper | Resolved terms go to the glossary as they happen; only qualifying decisions become ADRs; everything else stays in the conversation until the brief is written | `MP:docs/engineering/grill-with-docs.md:5,29-39,68` |
| No question cap; split scope | Do not cap questions; if the session runs long, the scope is too big - split the work | `MP:docs/productivity/grilling.md:67`; `RW:SPEC.md:23` |

### Matt primitives to call by name

- **`grilling`** - model-invoked; the interview engine (`MP:skills/productivity/grilling/SKILL.md:1-4`; `MP:README.md:265`; `MP:docs/productivity/grilling.md:86`). Call it the way `grill-with-docs` does: "Call the Skill tool twice, for 'grilling' and 'domain-modeling'" (`MP:skills/engineering/grill-with-docs/SKILL.md:7`).
- **`domain-modeling`** - model-invoked; glossary and ADR discipline (`MP:skills/engineering/domain-modeling/SKILL.md:1-4`; `MP:README.md:245`; `MP:docs/engineering/domain-modeling.md:89`). Call it by name explicitly; it is the primitive models most often skip (`MP:docs/engineering/domain-modeling.md:9`).
- **`writing-for-agents`** - model-invoked writing reference for the brief and glossary output (`MP:skills/productivity/writing-for-agents/SKILL.md:1-4`; `MP:README.md:266`).
- **Do not call:** `grill-with-docs`, `grill-me`, `to-spec` (user-invoked: `MP:skills/engineering/grill-with-docs/SKILL.md:4`; `MP:skills/productivity/grill-me/SKILL.md:4`; `MP:skills/engineering/to-spec/SKILL.md:4`). `grill-with-docs` is the right *template* but is code-repo-scoped; `grill-research` is its research analog and calls the same two primitives directly.

### Code-specific things to drop

- **Cross-reference with code** (`MP:skills/engineering/domain-modeling/SKILL.md:56-58`) -> cross-reference against `SOURCES.md`, existing notes, and the brief instead; past research files are not auto-loaded, so pull them in explicitly (`RW:SPEC.md:49`).
- **`to-spec`'s code template**: explore-the-repo step (`MP:skills/engineering/to-spec/SKILL.md:13`), test seams (`:15-17`), User Stories / Implementation Decisions / Testing Decisions sections (`:31-65`), tracker publishing and `ready-for-agent` label (`:19`), setup prerequisites (`:9`).
- **Code-framed ADRs**: "the code says what the app does" and architectural/integration/technology-lock-in examples (`MP:skills/engineering/domain-modeling/ADR-FORMAT.md:26,42-50`) -> keep only the three gates and one-paragraph format for lasting research decisions (`RW:SPEC.md:68`).
- **Programming-specific glossary rule**: "general programming concepts don't belong" (`MP:skills/engineering/domain-modeling/GLOSSARY-FORMAT.md:30`) -> generalize to generic textbook terms vs project-specific research vocabulary.
- **`grill-with-docs` packaging**: `disable-model-invocation` frontmatter and one-line delegation body (`MP:skills/engineering/grill-with-docs/SKILL.md:1-7`) -> the wrapper pattern is mirrored; the file is not copied.

### Genuinely new research wrapper logic

- **A research-specific frontier**: question, hypotheses, exclusions, definitions, evidence standards, stopping point (`RW:tickets/06-grill-research-skill.md:9`; `RW:SPEC.md:18,22`). `grilling` supplies the tree/frontier mechanism but no domain branches (`MP:skills/productivity/grilling/SKILL.md:6-8`).
- **Question narrowing**: turn a broad topic into a narrow answerable question; state the scope, what evidence counts, and what would make the question answered; split if too large for one session (`RW:SPEC.md:20-23`).
- **Outputs**: a scoped research brief (`SPEC.md` in a project) locking deliverables, inclusion/exclusion criteria, evidence standards, and open questions (`RW:SPEC.md:25-26,74`); glossary entries (`RW:SPEC.md:18`); stopping criteria (`RW:SPEC.md:66`; `RW:tickets/06-grill-research-skill.md:9`).
- **Brief records, does not invent**: mirror `to-spec`'s rule that a spec is a decision record and anything in it the user never said is a defect (`MP:docs/engineering/to-spec.md:26-28`); the brief is a snapshot, while glossary/ADRs last (`MP:docs/engineering/to-spec.md:54`; `RW:SPEC.md:68`).
- **Stopping semantics**: research supports a decision, never makes it; a lasting decision goes to an ADR, research notes hold facts that may change (`RW:SPEC.md:66-68`).
- **Evidence standards as a gate**: Matt's research names only source kinds and has no source-quality gate (`MP:docs/engineering/research.md:45`); the brief's evidence standards are where the research workflow adds that gate (`RW:SPEC.md:22,26`).

## 2. `run-ticket`

Job in the workflow: Stages 3-6 - execute one research ticket per fresh session against primary sources, produce a falsifiable artifact, and write back to `SOURCES.md`, `HANDOFF.md`, and `notes/` (`RW:SPEC.md:28-49`; `RW:tickets/07-run-ticket-skill.md:9`).

### Patterns to mirror

| Pattern | What to copy | Source |
|---|---|---|
| Primary sources, cited file | Investigate primary sources only; follow every claim to the source that owns it; write one Markdown file citing each claim's source; save where the repo keeps notes, else say where | `MP:skills/engineering/research/SKILL.md:8-12`; `MP:docs/engineering/research.md:3-5,25,65-69` |
| Delegated legwork, not outsourced thinking | Reading is the legwork you delegate; the decision stays with the researcher | `MP:docs/engineering/research.md:25`; `RW:SPEC.md:11` |
| Fresh context, one ticket | Research runs in a fresh context window; each ticket fits one fresh context window; clear between tickets | `MP:skills/engineering/research/SKILL.md:6`; `MP:skills/engineering/to-tickets/SKILL.md:33`; `MP:docs/engineering/implement.md:41`; `RW:SPEC.md:41,47` |
| Ticket-led start, no reopening | Read the ticket and its spec; state the ticket title before starting; ask if the reference is ambiguous; do not reopen the settled plan | `MP:skills/engineering/implement/SKILL.md:9`; `MP:docs/engineering/implement.md:5,73` |
| Ticket shape | Blocking edges + frontier; acceptance criteria; a criterion must be able to fail ("name the observation that would show it false") | `MP:skills/engineering/to-tickets/SKILL.md:38,65,69-82`; `MP:docs/engineering/to-tickets.md:77` |
| Question decides the shape | "A prototype is throwaway code that answers a question. The question decides the shape." | `MP:skills/engineering/prototype/SKILL.md:8` |
| Capture the answer and evidence | Capture the answer, then keep the prototype as a primary source on a throwaway branch with a context pointer | `MP:skills/engineering/prototype/SKILL.md:19-26`; `MP:docs/engineering/prototype.md:24-30` |
| Handoff content | Dated; "every claim true then but may have moved on - check state"; a suggested-skills section; reference paths/URLs instead of copying; redact sensitive data | `MP:skills/productivity/handoff/SKILL.md:8-18`; `MP:docs/productivity/handoff.md:30-34` |
| Research-ticket resolution | Research ticket = AFK, resolved by a subagent that calls Skill `research`; research tickets are the one exception to wayfinder's one-ticket-per-session rule; findings go on a throwaway `research/<name>` branch with a context pointer from the ticket, pushed, no PR, never merged | `MP:skills/engineering/wayfinder/SKILL.md:77,105,115` |
| Close with review | `implement` calls `code-review` after the work; the research analog hands the note to `two-axis-audit` | `MP:skills/engineering/implement/SKILL.md:17`; `RW:SPEC.md:51-54` |
| Glossary terms | Use glossary vocabulary; challenge or update terms as they settle; ADR only on the three gates | `MP:skills/engineering/domain-modeling/SKILL.md:44-74`; `RW:SPEC.md:68` |

### Matt primitives to call by name

- **`research`** - model-invoked (`MP:skills/engineering/research/SKILL.md:1-4`; `MP:README.md:243`); the primary-source legwork primitive; wayfinder resolves a research ticket by a subagent calling Skill `research` (`MP:skills/engineering/wayfinder/SKILL.md:77`; `RW:tickets/07-run-ticket-skill.md:9`). When a subagent is already running, apply the "do the work directly" guard (`MP:docs/engineering/research.md:35`).
- **`domain-modeling`** - model-invoked; term discipline during the run (`MP:skills/engineering/domain-modeling/SKILL.md:44-74`; `MP:README.md:245`; `RW:tickets/07-run-ticket-skill.md:9`).
- **`handoff`** - named in ticket 07 (`RW:tickets/07-run-ticket-skill.md:9`) but user-invoked (`MP:skills/productivity/handoff/SKILL.md:5`; `MP:skills/productivity/writing-for-agents/SKILL-MECHANICS.md:10`): mirror its content rules for `HANDOFF.md`, do not Skill-call it.
- **`writing-for-agents`** - model-invoked writing reference for note and ticket prose (`MP:skills/productivity/writing-for-agents/SKILL.md:1-4`; `MP:README.md:266`).
- **Do not call:** `implement`, `to-tickets`, `to-spec` (user-invoked; mirror patterns) (`MP:skills/engineering/implement/SKILL.md:4`; `MP:skills/engineering/to-tickets/SKILL.md:4`; `MP:skills/engineering/to-spec/SKILL.md:4`); `prototype` (model-invoked but code-shaped; mirror question-first spike only) (`MP:skills/engineering/prototype/SKILL.md:1-4,21-26`); `code-review` (git-diff code review; the research analog is `two-axis-audit`) (`MP:skills/engineering/code-review/SKILL.md:17-57`).

### Code-specific things to drop

- **`implement`'s TDD/seams/typecheck/test loop** (`MP:skills/engineering/implement/SKILL.md:11-13`; `MP:docs/engineering/implement.md:33-47`) and its commit-to-current-branch + `code-review` close (`MP:skills/engineering/implement/SKILL.md:15-17`) -> replaced by research-note branch + `two-axis-audit` handoff (per 0.1 and `RW:SPEC.md:51-54`).
- **`to-tickets`' vertical slicing through schema/API/UI/tests, wide-refactor expand-contract, user quiz, tracker publishing, labels/sub-issues, prefactoring** (`MP:skills/engineering/to-tickets/SKILL.md:29-40,42-63`; `MP:docs/engineering/to-tickets.md:27-29,35-42,44-54`).
- **`prototype`'s UI/HTML/variant/framework/persistence/test rules** (`MP:skills/engineering/prototype/SKILL.md:21-26`; `MP:skills/engineering/prototype/LOGIC.md:22-50`; `MP:skills/engineering/prototype/UI.md:36-92`) -> keep only question-first, throwaway, and capture-answer-as-primary-source (`MP:skills/engineering/prototype/SKILL.md:8,19-26`).
- **`research`'s background-and-keep-working model** (`MP:skills/engineering/research/SKILL.md:6`), **no stopping criterion** (`MP:docs/engineering/research.md:57`), **no reuse of past files** (`MP:docs/engineering/research.md:49`), **no source gate** (`MP:docs/engineering/research.md:45`) -> `run-ticket` owns the stopping rule, write-back, and human spot-check (`RW:SPEC.md:66,93,96`).
- **`handoff`'s temp-directory location and travel-only trigger** (`MP:skills/productivity/handoff/SKILL.md:8`; `MP:docs/productivity/handoff.md:3,11-20`) -> the project's `HANDOFF.md` at repo root (`RW:SPEC.md:80`; `RW:tickets/07-run-ticket-skill.md:9`).
- **Code cross-reference in `domain-modeling`** (`MP:skills/engineering/domain-modeling/SKILL.md:56-58`) and code-framed ADR content (`MP:skills/engineering/domain-modeling/ADR-FORMAT.md:26,42-50`).
- **Research-ticket scope**: Matt's `research` ticket is an AFK external-fact lookup that always blocks a grilling ticket (`MP:skills/engineering/wayfinder/SKILL.md:77`); this workflow's research tickets also cover scope/terms, evidence matrix, counterarguments and numerical comparison (`RW:SPEC.md:34-41`), so the wrapper is broader than Matt's ticket type.

### Genuinely new research wrapper logic

- **Input contract**: only `SPEC.md` (research brief), the current ticket, and the relevant slice of `SOURCES.md`; fresh context; bring past research files in explicitly when needed (`RW:SPEC.md:48-49,94`; `RW:tickets/07-run-ticket-skill.md:9`).
- **Falsifiable per-ticket artifact**: claim-to-source mapping, table, or calculation - not a generic summary (`RW:SPEC.md:93`; `RW:tickets/07-run-ticket-skill.md:9`; `RW:tickets/03-scientific-research-workflow-v0-map.md:14`).
- **Explicit stopping rule** per ticket (`RW:SPEC.md:66`; `RW:tickets/07-run-ticket-skill.md:9`), filling Matt's research gap (`MP:docs/engineering/research.md:57`).
- **Write-back protocol**: `notes/<ticket>.md` (one output file per ticket), `SOURCES.md` (verified primary links, DOIs, datasets), `HANDOFF.md` (state between sessions) (`RW:SPEC.md:75,79-80`; `RW:tickets/07-run-ticket-skill.md:9`). Matt's research has no shared source ledger or handoff write-back (`MP:skills/engineering/research/SKILL.md:11-12`; `MP:docs/engineering/research.md:49`).
- **Ticket state and closure**: Matt's `implement` has no completion step and never closes the ticket (`MP:docs/engineering/implement.md:53`; `MP:docs/engineering/to-tickets.md:80`); this repo records resolution as an `## Answer` + `Status: resolved` (`RW:docs/agents/issue-tracker.md:30`), so `run-ticket` must name who writes back and resolves.
- **Human QA gate**: the researcher spot-checks primary claims and equations; a citation is checkable but does not guarantee the source is trustworthy or the interpretation correct (`RW:SPEC.md:32,96`; `MP:docs/engineering/research.md:45`).
- **Spike pass**: a quick throwaway pass to test whether sources, datasets or equations are tractable before full synthesis (`RW:SPEC.md:43-44`) - research's analog of Matt's question-first prototype (`MP:skills/engineering/prototype/SKILL.md:8`).
- **Branch + context-pointer resolution**: the `research/<name>` throwaway branch, push, no PR, never merged, context pointer from the ticket (`MP:skills/engineering/wayfinder/SKILL.md:115`) - the git convention this ticket's own resolution follows.

## 3. `two-axis-audit`

Job in the workflow: Stage 7 - audit a ticket's output on two separate axes, Axis 1 Standards (citation hygiene, math/logic checks, neutrality) and Axis 2 Spec (does it answer the brief), with a human QA gate (`RW:SPEC.md:51-54,89-96`; `RW:tickets/08-two-axis-audit-skill.md:9`).

### Patterns to mirror (from `code-review`)

| Pattern | What to copy | Source |
|---|---|---|
| Two independent axes | Standards = "is it built right?"; Spec = "is it the right thing?"; a change can pass one and fail the other; report separately so one axis cannot mask the other | `MP:skills/engineering/code-review/SKILL.md:6-9,82-89`; `MP:docs/engineering/code-review.md:3-5` |
| Parallel fresh-context sub-agents | Run both axes as parallel sub-agents with fresh context so they do not pollute each other; aggregate the reports | `MP:skills/engineering/code-review/SKILL.md:11,58-60`; `MP:docs/engineering/code-review.md:63-65` |
| Validate inputs before spawning | Pin/check the fixed point; fail on a bad input or empty output in front of the user, not inside sub-agents | `MP:skills/engineering/code-review/SKILL.md:17-23`; `MP:docs/engineering/code-review.md:20` |
| Spec resolution and missing-spec behaviour | Search the spec in a fixed order; if none exists, skip the Spec axis and report "no spec available" instead of inventing requirements | `MP:skills/engineering/code-review/SKILL.md:25-32,74` |
| Standards priority | Repo/brief documents first, then a fixed judgement-call baseline; the repo overrides the baseline; skip what tooling already enforces | `MP:skills/engineering/code-review/SKILL.md:34-57`; `MP:docs/engineering/code-review.md:44-46` |
| Every finding cites its basis | Standards: cite the rule + file (or named heuristic + quoted passage). Spec: quote the spec line | `MP:skills/engineering/code-review/SKILL.md:66,72,87` |
| Findings are leads | Sub-agent output is a hypothesis, not evidence; read each citation; there is no convergence guarantee - act on cited findings and stop | `MP:docs/engineering/code-review.md:73,77` |
| Report shape | Separate `## Standards` and `## Spec` blocks; one-line closing summary: total findings per axis and the worst issue per axis, no cross-axis winner | `MP:skills/engineering/code-review/SKILL.md:76-80` |
| Sub-agent prompts are self-contained | Paste the full baseline and the brief/spec contents into each sub-agent prompt because the sub-agent has no other access to them | `MP:skills/engineering/code-review/SKILL.md:62-72` |

### Matt primitives to call by name

- **`writing-for-agents`** - model-invoked writing reference for the report format and checkable verdict criteria (`MP:skills/productivity/writing-for-agents/SKILL.md:1-4,45-52`; `MP:README.md:266`).
- **`research`** (optional) - model-invoked; to re-check a disputed claim against the source that owns it (`MP:skills/engineering/research/SKILL.md:1-4`; `RW:SPEC.md:32`).
- **`domain-modeling`** (optional) - when the audit finds terminology drift or a glossary/ADR conflict (`MP:skills/engineering/domain-modeling/SKILL.md:44-62`; `RW:docs/agents/domain.md` "Flag ADR conflicts").
- **Do not call `code-review` by name**, even though it is model-invoked (`MP:skills/engineering/code-review/SKILL.md:1-4`; `MP:README.md:247`): its inputs are a git fixed point/diff, codebase standards documents, and a Fowler code-smell baseline (`MP:skills/engineering/code-review/SKILL.md:17-57`). `two-axis-audit` is its research analogue and mirrors the mechanics only.

### Code-specific things to drop

- **Git fixed point and diff mechanics**: commit/branch/tag/`HEAD~5`, `git diff --merge-base`, untracked files, `git log <fixed-point>..HEAD --oneline`, `git rev-parse` validation (`MP:skills/engineering/code-review/SKILL.md:17-23,62-67`; `MP:docs/engineering/code-review.md:20`) -> pin the note, ticket and brief paths and verify they exist and are non-empty before spawning.
- **Spec search in commit messages / `docs/` / `specs/` / `.scratch/` / branch name** (`MP:skills/engineering/code-review/SKILL.md:25-32`) -> look up the research brief and ticket (`RW:docs/agents/issue-tracker.md:8,19`).
- **`CODING_STANDARDS.md` / `CONTRIBUTING.md` and the 12 Fowler smells** (`MP:skills/engineering/code-review/SKILL.md:34-57`) -> replace with the research standards checklist (below); the smells' code-fix actions (`:45-56`) go too.
- **"Skip anything tooling enforces"** (`MP:skills/engineering/code-review/SKILL.md:37,66`) -> v0 has no scripts or tooling (`RW:tickets/03-scientific-research-workflow-v0-map.md:29`).
- **Tracker setup** (`MP:skills/engineering/code-review/SKILL.md:13`) -> this repo uses local Markdown tickets (`RW:docs/agents/issue-tracker.md:3,21-30`).

### Genuinely new research wrapper logic

- **Axis 1 Standards content**: citation hygiene, math/logic checks, neutrality (`RW:SPEC.md:53`; `RW:tickets/08-two-axis-audit-skill.md:9`). Mirror `code-review`'s baseline shape: each item states what it is -> how to fix; always a judgement call; the brief's evidence standards override (`MP:skills/engineering/code-review/SKILL.md:38-57`; `MP:docs/engineering/code-review.md:44-46`).
- **Axis 2 Spec content**: missing or partial requirements from the brief/ticket, scope creep, and claims that look answered but are wrong; quote the brief/ticket line for each finding (`RW:SPEC.md:54`; `RW:tickets/08-two-axis-audit-skill.md:9`; `MP:skills/engineering/code-review/SKILL.md:72`).
- **What it audits against**: the research brief (`SPEC.md`), the current ticket, the note/evidence artifact, and its cited sources; the human QA gate spot-checks primary claims, equations and edge cases (`RW:SPEC.md:96`; `RW:tickets/08-two-axis-audit-skill.md:9`).
- **Report/verdict**: two separate blocks, per-axis totals, worst issue per axis, no overall winner; end at the human QA gate rather than a merged verdict (`MP:skills/engineering/code-review/SKILL.md:78-80`; `RW:SPEC.md:96`).
- **Pull vs push separation**: keep style/formatting rubrics out of drafting sessions and in this review pass (`RW:SPEC.md:95`) - the research analog of `code-review`'s two-axis split (`MP:docs/engineering/code-review.md:3-5`).
- **Independence and leads**: prefer a fresh session to audit; same-context review is confirmation bias, and findings are hypotheses to check (`MP:docs/engineering/code-review.md:63-65,73`).
- **Guards**: add "perform this audit directly; do not invoke `two-axis-audit` or spawn additional agents" to each sub-agent brief (`MP:docs/engineering/code-review.md:59-61`); treat findings as leads and stop after cited ones rather than looping for a clean pass (`MP:docs/engineering/code-review.md:77`).

## Sources inspected

- Skills: `MP:skills/engineering/{grill-with-docs,domain-modeling,research,to-spec,to-tickets,implement,code-review,prototype,wayfinder}/SKILL.md`; `MP:skills/productivity/{grilling,grill-me,handoff,writing-for-agents}/SKILL.md`.
- Companion files: `MP:skills/engineering/domain-modeling/{ADR-FORMAT,GLOSSARY-FORMAT}.md`; `MP:skills/engineering/prototype/{LOGIC,UI}.md`; `MP:skills/productivity/writing-for-agents/SKILL-MECHANICS.md`.
- Docs: `MP:docs/engineering/{research,grill-with-docs,domain-modeling,to-spec,to-tickets,implement,code-review,prototype}.md`; `MP:docs/productivity/{grilling,handoff,writing-for-agents}.md`; `MP:README.md`; `MP:AGENTS.md`.
- Repo: `RW:SPEC.md`; `RW:tickets/03,04,05,06,07,08`; `RW:docs/agents/{issue-tracker,domain}.md`.
