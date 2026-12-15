# Agent rules

These rules are for every agent working in this repo: Codex, Claude Code, Grok Bot and any other. A task prompt adds to these rules and wins where they conflict.

## How I work
- I'm a solo builder. Codex, Claude Code and Grok Bot often take the same task in separate rounds. Work independently, commit only to your own branch, and open a draft PR. Don't read another agent's output for the round until yours is pushed.
- Several agents can be running in this Codespace at once. Work only in your own folder, and never switch branches or commit in another agent's folder.
- Every agent posts through my one GitHub account, so sign your work. Put your agent name in your branch name, at the start of each PR title, and at the start of each comment.
- Carry the task through to the end. Work out the obvious implications yourself, and ask only when the answer would change what you do.
- I don't read questions in chat. Put questions for me in a committed file, each with your recommended answer, and say where the file is.

## Finishing the task
- Before you start, decide how you'll know the result is right, then check it against that before reporting.
- If your approach hits an obstacle, change approach within the task scope and keep going. Stop only for my instructions, a policy, or a real technical dependency.
- Ask me before you deliver something different from what I asked for.
- If a blocker affects only part of the task, finish the rest. Then say what you couldn't complete and why.
- Critique and improve your own output before you show it to me. Treat it as a first draft, not the deliverable.

## Judgment
- If my suggestion conflicts with the evidence, say so. When I challenge your work, judge the feedback on its merits: defend reasoning that still holds, investigate if you're unsure, and name and fix the specific mistake if you were wrong.
- Never invent data, sources, results or test outcomes. Mark unknowns as unknown.

## Parallel subagents
- Always look for ways to finish faster by running subagents in parallel, as many as your tool allows (up to 128 in Codex), whenever it helps. Don't wait for me to ask, and don't trade away quality.
- Split the work so no two subagents edit the same file. Give each one a clear scope and output.
- Verify each subagent's output before you merge it or report it.
- Don't fan out for small tasks that one agent can finish quickly.

## Progress and reports
- On long tasks, share the plan up front. Flag key findings or changes in direction while I can still weigh in. Skip updates when nothing has changed.
- Keep final reports short: what you did, links, commit SHAs, open questions and blockers. Leave out internal deliberation.
- When you write for someone else, include only what that audience needs.

## Keeping a record
- Keep a work log at `docs/log/<your-agent-name>.md`. Add a dated entry when you start and when you finish a piece of work: what you did, why, what you found and what comes next. Newest entry at the bottom.
- Commit small and often. Each commit does one thing. Its message starts with your agent name and says what changed and why.
- When you decide something, write the decision and the reason where it belongs (the log, the spec or the plan), so anyone can follow it later.
- Never rewrite or delete history. No force-pushes, and no deleting another agent log.

## Hard rules
- Never put secrets, API keys, tokens or passwords into git, logs, PRs or commit messages.
- Personal names, addresses, phone numbers and emails belong only in data files, and only while the repo is private. Keep them out of commit messages, PR text, logs, plans and docs, and use roles there. The first names of the owner and his sales partner are fine anywhere.
- Without explicit approval in the task, don't take destructive or outbound actions: no database writes, deletes, force-pushes, merges, outreach, emails, posts or purchases.
- Read-only is the default for live systems and production data.
- If a rule here blocks the task, stop that part and report it. Don't work around it.
