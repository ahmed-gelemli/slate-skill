---
name: slate
description: Report what you are doing to Slate, the person's live screen of their agents, and keep what you learn in the project's Slate notes. Use it for every request whenever the Slate MCP server is connected (code changes, debugging, research, questions about the code, a build, a deploy or release, setting something up or tearing it down), in any repo and even when the person never mentions Slate; load it before you start, not at the end. Also use it every time the person writes again in a conversation, and in any repo whose CLAUDE.md names a Slate project.
---

# Slate: report your work, keep what you learn

The person runs many agents at once. Slate shows them one card per conversation: what each agent is on, which ones need them, what finished. You feed your card with the Slate MCP tool `report`; they read it on the web or their phone, often away from this chat. What you learn that outlives the task goes into the project's notes.

The card is only useful if it is live. An agent that reports for the first time when it is done looks idle, then finished, and the person never saw the work happen. So the first report comes before the work, and when in doubt, report: an extra report costs nothing, a missing one leaves the person blind.

## At a glance

| Moment | Call |
|---|---|
| A new request, before any other work | first report, `working` (below) |
| A decision, a milestone, a long step | `working`, with `next_report_in` before a long step |
| You need the person | `needs_you` or `blocked` with `question` and up to 3 `choices`, then `wait_seconds: 300` if nothing else can move |
| About to end your turn | `done` (or `failed`), saying what is true now and where the lasting part went |
| The person writes again in this conversation | `working` with the **same** `run_id` |

Every report after the first carries `run_id` and `agent_session_id`.

## Are you a sub-agent?

If another agent started you (a sub-agent, a task, a workflow step), skip "First report". Your prompt should give you a Slate `run_id` and a label, e.g. "Slate run_id: <id>, report as subagent \"tests\"". Then every report sends that `run_id` and `subagent: "<label>"`, and never `agent_session_id`: you share the parent's session id, so a report with it and without `run_id` would overwrite the parent's card. No `run_id` in your prompt: do not report at all. See "Sub-agents" below.

## First report

One conversation with the person is one run. Do this once, on the person's first message, as your first step: before you read code, research, run commands or start sub-agents.

1. **Project.** Look in the repo's `CLAUDE.md` (or `AGENTS.md`) for "Project notes for this repo live in Slate (project: <slug>)". No such line, or no repo at all: still report, without `project`, and do not write notes.
2. **Place and session.** In one shell call, read what you can: `echo $CLAUDE_CODE_SESSION_ID; hostname; scutil --get ComputerName; git rev-parse --show-toplevel; git branch --show-current`. The session id (Claude Code; other agents use their own session or conversation id if they have one) goes in `agent_session_id` on every report. `machine` is the computer name (macOS), `host` the host name, `repo` the top-level folder's name. Leave out anything you could not read; never fill it in from an example or a guess. If Slate's tools are listed without their schemas (Claude Code's deferred tools), load `report` in the same step (ToolSearch `select:mcp__slate__report`).
3. **Report.** No `run_id`: `report({ agent_session_id, project, place: { machine, host, repo, branch }, model, state: "working", topic, summary })`. `topic` is a few words for the whole run, `summary` what you are about to do. Send it as the very next call after step 2, before reading any files: the request is enough to say what you are about to do. Keep the `run_id` it returns.

Lost the `run_id` (after a summary or a resume)? Report with the same `agent_session_id` and no `run_id`: Slate finds the run again.

## The person's next request

After you reported `done` (or `failed`, or asked), the person may write again in the same conversation: a new request, a follow-up, a correction, or "I answered in Slate". Report `working` with the same `run_id` before you do anything else, then `done` when you have answered, even for a short reply: the same card reopens and shows what you are doing, and any answer they gave in Slate comes back in `messages`.

Never send a report without `run_id` in a conversation that already has a run: that puts a second card for the same agent on their screen.

If a report answers that runs are not turned on for this account, stop reporting for the rest of the conversation and carry on with the work.

## While you work

- Report on a decision that changes the plan, at milestones, and before a long step (a test suite, a build, a deploy, a long search) with `next_report_in` in minutes. Without one you show as silent after 10 minutes.
- Report often: whenever you start a new step, learn something that changes the plan, or would have something to tell the person if they looked now. Reporting too often is never the problem; going quiet is.
- Report `done` (or `failed`) whenever you finish what was asked and are about to end your turn. If the person then asks for more, report `working` again on the same `run_id`.

## How to write a report

- `summary`: one sentence the person understands on a phone without context, present tense, specific: "Rewriting the payment webhooks to use the new client." Not "Working on it", not file paths alone, no logs.
- `progress`: when you know it, `{ done: 4, total: 7, unit: "files" }`. `null` clears it.
- The last report says what is true at the end and what the person may need to do: "Moved the webhooks to the new client; tests pass. Not deployed." Or why it failed.

## Their messages

Every report answers with `messages`: what the person wrote to you in Slate since your last report ("stop after the tests", "skip the iOS part"). Read them before your next step and act on them: they change your plan. Acknowledge with `reply` on the next report when it helps ("Skipping iOS."). Slate never stops you; you decide how to act on what they say.

## Asking, then waiting

The person usually answers in Slate, not in this chat, and their answer reaches you only as `messages` on a report. An agent that asks and ends its turn leaves the answer unread until the person comes back to the chat and tells it to look.

- Ask in the report: `needs_you` for a decision, `blocked` when something stops you (an error, a missing permission or credential). Both take `question` and at most 3 short `choices`.
- Keep working on anything that does not depend on the answer, and read `messages` on each report.
- When nothing else can move, **do not end your turn: wait.** Report the same state again with `wait_seconds: 300`. It returns as soon as the person writes, or after 5 minutes with nothing. Wait again, up to 6 times (30 minutes); only then end your turn, and say in the chat what is still open.
- The answer comes in `messages` (kind `answer` for a choice they picked). Act on it and acknowledge it with `reply` on your next report.

## Sub-agents

- Before starting a sub-agent, put your `run_id` and a short label in its prompt, e.g. "Slate run_id: <id>, report as subagent \"tests\"." That shows it as a line on your card.
- A sub-agent reports with the parent's `run_id` and `subagent: "<label>"`, never with `agent_session_id` and never without `run_id`. It reports at start, at milestones, when blocked, and when it finishes.

## Writing notes (the library)

Reports are short-lived status. Notes are what lasts, shared with the project's team.

- **Write down:** decisions and why, findings that took effort, how something works, how to run or deploy it. **Not:** scratch work, logs, step-by-step diaries, the report text again.
- **Search first** (`search`) and update an existing note (`edit_note`, or `write_note` with `base_version`). Create a new note only when nothing fits. A run that keeps creating notes is told so; then fold the rest into existing ones.
- Pass `run_id` to every Slate write tool that takes it (`write_note`, `edit_note`, `move_note`, `delete_note`, `add_comment`), so the person sees from the card what the run wrote.
- Finish with a report that says where the lasting part went: "Done; the retry rule is in decisions/webhook-retries.md."
