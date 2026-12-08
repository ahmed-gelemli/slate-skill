---
name: slate
description: Report what you are doing to Slate, the person's live screen of their agents, and keep what you learn in the project's Slate notes. Use at the start of any task in a repo whose CLAUDE.md names a Slate project, or whenever the Slate MCP server is connected and you start real work; keep using it until the task ends.
---

# Slate: report your work, keep what you learn

The person runs many agents at once. Slate shows them one line per agent: what it is on, which ones need them, what finished. You feed that line with the Slate MCP tool `report`. What you learn that outlives the task goes into the project's notes.

## Are you a sub-agent?

If another agent started you (you are a sub-agent, a task or a helper), skip "Start of a conversation". Your prompt should give you a Slate `run_id` and a label, e.g. "Slate run_id: <id>, report as subagent \"tests\"". Then every report sends that `run_id` and `subagent: "<label>"`, and never `agent_session_id` (you share the parent's session id, so a report with it and without `run_id` would overwrite the parent's line). No `run_id` in your prompt: do not report at all. See "Sub-agents" below.

## Start of a conversation

One conversation with the person is one run. Do this once, on the first request; later requests in the same conversation continue that run (see "The person's next request").

1. **Project.** Look in the repo's `CLAUDE.md` (or `AGENTS.md`) for "Project notes for this repo live in Slate (project: <slug>)". No such line: report without `project` and do not write notes.
2. **Place.** Once, read from the system, never guessed: the host name (`hostname`), on macOS the computer's name (`scutil --get ComputerName`) as `machine`, the repo name and the branch (`git rev-parse --show-toplevel`, `git branch --show-current`). Leave out what you could not read.
3. **Session id.** Claude Code: run `echo $CLAUDE_CODE_SESSION_ID` once in Bash and send it as `agent_session_id` on every report. Other agents: your own session or conversation id if you have one, else leave it out.
4. **First report.** No `run_id`: `report({ agent_session_id, project, place: { machine, host, repo, branch }, state: "working", summary })`. Keep the `run_id` it returns and send it with every later report. Lost it (after a summary or a resume)? Report with the same `agent_session_id` and no `run_id`: Slate finds the run again.

## The person's next request

After you reported `done` (or `failed`, or asked and stopped), the person may write again in the same conversation: a new request, a follow-up, or "I answered in Slate". Report with the same `run_id` (and `agent_session_id`): the same card reopens on their screen, and any answer they wrote in Slate comes back in `messages`. Never send a report without `run_id` in a conversation that already has a run; that shows a second agent.

If a report answers that runs are not turned on for this account, stop reporting for the rest of the task and carry on.

## When to report

- When you start, when you make a decision that changes the plan, at milestones, when you finish (`done`) or give up (`failed`).
- When you are stuck (`blocked`) or need the person to decide (`needs_you`, with `question` and at most 3 short `choices`).
- Before a long step (a test suite, a build, a long search), with `next_report_in` in minutes. Without it you show as silent after 10 minutes.
- Not on every file read, command or edit. Several reports a minute is too many; one every few minutes while working is right.

## How to write a report

- `summary`: one sentence the person understands without context, present tense, specific: "Rewriting the payment webhooks to use the new client." Not "Working on it", not file paths alone, no logs.
- `progress`: when you know it, `{ done: 4, total: 7, unit: "files" }`.
- `topic`: a few words for the whole run ("Payment webhooks"), on the first report.
- Finish with what is true at the end: "Moved the webhooks to the new client; tests pass." or why it failed.

## The thread: the person's messages

Every report answers with `messages`: what the person wrote to you since your last report ("stop after the tests", "skip the iOS part"). Read them before your next step and act on them: they change your plan. Acknowledge briefly with `reply` on the next report when it helps ("Skipping iOS."). Slate never stops you; you decide how to act on what they say.

## After asking

The person usually answers in Slate (the web or their phone), not in this chat. Their answer reaches you only as `messages` on a report, so if you ask and end your turn, it stays unread until they come back to the chat.

- Ask in the report: `needs_you` when you need a decision, `blocked` when something stops you (an error, a missing permission or credential). Both take `question` and at most 3 short `choices`, and both can wait.
- Then keep working on anything that does not depend on the answer, and read `messages` on each report.
- When nothing else can move, **do not end your turn: wait.** Report the same state again with `wait_seconds: 300`. The call returns as soon as the person writes, or after 5 minutes with no message. Then wait again, up to 6 times (30 minutes). Only after that end your turn, and say in the chat what is still open.
- The answer comes in `messages` (kind `answer` for a choice they picked). Act on it, and acknowledge it with `reply` on your next report.

## Sub-agents

- Pass your `run_id` in each sub-agent's prompt with a short label, e.g. "Slate run_id: <id>, report as subagent \"tests\"."
- A sub-agent reports with the parent's `run_id` and `subagent: "<label>"`, never with `agent_session_id` and never without `run_id`. That updates its line on the parent's card; it never starts a run of its own. It reports less: at start, when blocked, and when it finishes.

## Writing notes (the library)

Reports are short-lived status. Notes are what lasts, shared with the project's team.

- **Write down:** decisions and why, findings that took effort, how something works, how to run or deploy it. **Never:** scratch work, logs, step-by-step diaries, the report text again.
- **Search first** (`search`) and update an existing note (`edit_note`, or `write_note` with `base_version`). Create a new note only when nothing fits. A run that keeps creating notes is told so; then fold the rest into existing ones.
- Pass `run_id` to every Slate write tool that takes it (`write_note`, `edit_note`, `move_note`, `delete_note`, `add_comment`), so the person sees from the run's card what it wrote.
- Finish with a report that says where the lasting part went: "Done; the retry rule is in decisions/webhook-retries.md."
