---
name: plan-day
description: Plan the user's day in Priotas from what is past its deadline, what has slipped, what is on today and their next actions in date order. Use when the user asks to plan their day, what to do today, or what is most pressing in Priotas.
---

# Plan my day in Priotas

Use the connected Priotas MCP tools (their names start with `priotas_`; the
host may add a plugin namespace). If none are listed, search the available
tools for `priotas_` first: the host waits for a connecting server inside that
search. Only when they stay unavailable, ask the user to connect Priotas.

1. Call `priotas_get_agenda` once. Its `pastDeadline`, `slipped` and `today`
   lists are what presses, and `counts` says how full the inbox and the To
   review list are. It holds only the user's own items.
2. Call `priotas_list_next_actions` with `sort: "date"` for the open actions in
   date order. On a team connection use `priotas_list_tasks` with
   `assignee: "me"` and `sort: "date"`.
3. Propose an ordered plan of at most six items, each with a reason. Say which
   are past their deadline and which have slipped their plan. They are
   different things: a deadline is when it must be done, a planned date is
   when the user meant to do it.
4. Ask before changing anything. When the user agrees, set `plannedDate` on the
   chosen actions with `priotas_update_task`. Never set or move a deadline to
   make a plan fit: write `deadline` only when the user says deadline or due.

Rules:

- A request to plan is answered with reads. Change only what the user agrees
  to, and nothing they did not ask about.
- Move work to Someday, reopen a task or complete a project only when the user
  says so. Delete only what they ask you to delete.
- If the connection has no write tools, give the plan and let the user make
  the changes in Priotas.
- Preserve each row's `workspaceId` when acting on a team task.
