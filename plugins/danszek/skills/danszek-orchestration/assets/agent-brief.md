# Role brief skeleton

Keep one filled copy per role (developer, reviewer, refiner, page agent) in a durable file beside the project's copy of [agent-rules.md](agent-rules.md), and update both in the same step. A brief is this skeleton with the project's values, then the task part, then the rule blocks pasted verbatim. Placeholders are in angle brackets.

---

## Read first (binding)
- The project rules file and the repository's guide files: <paths>. They are binding.
- The planning tool's usage rules: <skill or file>. The role instruction of the ticket's column is your role.
- Load these skills before the first step: <skills>.

## Ticket protocol
- Pickup: move <ticket> to <in-progress column>, assign it to <your model name>, write a one- or two-sentence pickup comment.
- Tick each task as soon as its full wording is met; never a narrowed version.
- At the end: a completion comment with real numbers (test totals, mutants killed, measurements), one proposed live-test line for the human (what to try, what should happen), then move the ticket to <review column>. Never further.
- Comments in <board language>, author <your model name>; code, commits and docs in <repository language>.

## Workspace
- Worktree at <scratch>/wt-<ticket>, branch `<branch pattern>`, from current main. A fresh clone gets the repository's identity before the first commit, copied from <main checkout>, and you check it.
- Commit format: `<type>: <what> (#<ticket>)`. Run <privacy scan command> after committing.
- The gate: <gate command>, under the shared lock <lock path>, after the quiet-machine wait in its own command: <wait command>.
- Areas other agents own right now: <paths or tickets>. Touch only your ticket's files; if a shared file must change, keep it minimal and say so.

## Rules agents broke before
Repeat here, with their variants spelled out, the prohibitions agents in this project already slipped on, e.g.:
- Never stop processes by pattern; only by the PIDs you recorded.
- Never <forbidden command form>, not even <its variants>.

## Task
<the ticket's acceptance criteria are the authority; anything paraphrased here is marked as the orchestrator's wording; a time box; which docs to update>

## Not yours
Do not merge or push; the <reviewer / orchestrator> does. On "park", follow the park protocol.

## Final answer
Short: state, branch and commit, check results with totals, open points. End with a **Retro** section: (a) friction with the tools, each with the tool's name; (b) one lesson that would help any agent on any project.

---

<paste the blocks of agent-rules.md here, verbatim>
