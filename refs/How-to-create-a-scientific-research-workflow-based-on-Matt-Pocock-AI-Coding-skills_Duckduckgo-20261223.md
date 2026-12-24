# How to create an AI workflow for my research tasks based on Matt Pocock's AI coding workflow?

A research-focused version of Matt Pocock’s workflow can turn a question into a scoped investigation, then into cited findings and a decision. Start by narrowing the question; delegate source-checking to a background agent that uses primary sources and saves a cited Markdown file, then review the findings and use them in planning or design.

For longer projects, track open questions as decision tickets and resolve each through research, discussion, or a prototype; set a clear stopping point, verify claims against their sources, and explicitly bring past research files back into context when needed.

Build a research workflow around scoped questions
A research-focused version of Matt Pocock’s workflow moves from a clear question to sourced findings, then to a decision. Use an AI agent for reading and organizing evidence, but keep the judgment and decision-making with you.

1. Define what you need to know
Turn a broad topic into a narrow, answerable question, such as how one API behaves in a particular version.
State the scope, what evidence counts, and what would make the question answered.
If the topic is too large for one session, break it into smaller questions rather than asking for an open-ended survey.
2. Delegate the source work
Ask a background agent to investigate the question using primary sources, such as official documentation, source code, specifications, or first-party APIs.
Have it trace each finding to the source that supports it and save the results in a cited Markdown file in your repo.
Keep working while the agent reads, then review its citations and claims yourself. A citation is useful for checking a claim, but does not guarantee the source is trustworthy or the interpretation is correct.
3. Turn open questions into decisions
For longer projects, track unresolved questions as decision tickets. Resolve each through the method that fits:

Need	Approach
External fact	Research
Your own preference or decision	Discussion or interview
Whether an approach works in your codebase	Prototype
Set a stopping point for each ticket. Research supports a decision; it does not make the decision for you.

4. Reuse findings deliberately
Research files are not automatically loaded into later sessions. When you need one again, explicitly bring it into context and use it to plan or design. For lasting decisions, record the decision separately, such as in an architecture decision record; keep research notes for facts that may change.
