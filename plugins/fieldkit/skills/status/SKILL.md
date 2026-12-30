---
name: status
description: Report the goal, completed work, remaining tasks, and recommended next actions for a Codex session or the sessions it manages. Explicit invocation only.
---

# status

Report the state of the work and what should happen next. Use the current session unless the user specifies another Codex chat. If the target manages other sessions, cover each managed session with pending work, including work on hold. Mention newly completed work once when it matters, then omit it from routine updates unless the user asks for it.

## Get the status

Use the latest available report if it answers the request and there is no reason to think the work has changed. Check the broader goal, especially if the latest update covers only a narrow action such as syncing a branch. Read only enough history to fill material gaps.

Ask the relevant session for a fresh, report-only update if the available report is stale or incomplete and the request authorizes messaging it. Ask only for the missing facts. Wait briefly for a reply. If none arrives or the chat cannot be contacted, give the last known status and say what still needs confirmation. When the session is the current chat, use its history directly.

Status requests are for reporting. Carry out a recommended action only if the user separately authorizes it.

## Present the report

For a single session, lead with the person's name when known and the actual linked chat title when available. State the overall goal in one sentence. Present the work in this table.

| Done | Remaining | Suggested action |
|---|---|---|
| What was delivered and verified | Group related unfinished tasks and their blockers | Match each next action to its owner |

Use one row per session. For a manager, add **Session** and **Goal** columns to the same table, with one row for each managed session. Group its pending work and corresponding next actions within that row, preserving distinct blockers and owners. Keep unrelated work out of the report. If a decision requires separate approval, ask for it below the table rather than adding another row.

For every pending item, include enough context for a reader with no project background to understand the issue, the verified outcome, and the concrete next step, without opening another session. State the owner and any decision needed when known.

End with **one recommended next step** across the report and a short reason for doing it first. If it requires the user's approval, ask them directly and name the exact action and target. If someone else can take the next step, name them. If no action is needed, say so.

## Apply the anti-slop filter

Before replying, review the draft and rewrite anything that fails these checks.

- Could the user tell exactly which task, PR, environment, or decision you mean? Replace vague phrases with the relevant name, link, or route.
- Would they have to ask “where?”, “why?”, or “what am I approving?” Include the relevant fact when available. Say what is unverified when the evidence is incomplete.
- Does the evidence support the status? Distinguish local tests, GitHub CI, merge, deployment, and live verification. “Three PostgreSQL tests failed locally against the staging branch” is clearer than “three failed on staging.”
- Does every remaining task have a concrete suggested action? Give the actor and action. If a blocker has a known cause, say what it prevents and who can unblock it.
- Does every detail help the user understand the outcome or decide what to do? Cut routine tool activity, repeated history, and unchanged details that do not affect the next action.

Show the edited report. Keep the filter internal.
