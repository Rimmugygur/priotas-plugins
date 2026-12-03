---
name: weekly-review
description: Walk the user's weekly review in Priotas, section by section in the app's order, from one read of the review. Use when the user asks for their weekly review, to review their week, or what needs their attention this week in Priotas.
---

# Weekly review in Priotas

Use the connected Priotas MCP tools (their names start with `priotas_`; the
host may add a plugin namespace). If none are listed, search the available
tools for `priotas_` first: the host waits for a connecting server inside that
search. Only when they stay unavailable, ask the user to connect Priotas.

The weekly review is the user's own, on a personal connection. Call
`priotas_get_weekly_review` once, then walk its sections in order, one step at
a time, one question per step.

## Reading the lists

- Every list carries its `total` and `hasMore`. Where `hasMore` is true, say
  how many there are ("25 of 61") and read on with `limit` (up to 200) and
  `offset` (this offset plus the rows you have). `hasMore` false is the end of
  that list. Never treat a capped list as the whole.
- The inbox and To review are counts in this read. Their rows come from
  `priotas_list_inbox` and `priotas_list_review_queue`.
- The lists are live: a row the user deals with leaves its section and the
  ones behind it move up. After any change in a section, read that section
  again from the start. Never carry an `offset` across a change.

## The walk

1. **Inbox, what is each of these?** `inbox.count` captures wait in the inbox.
   List them with `priotas_list_inbox`, propose what each is, and once the user
   confirms clarify it with `priotas_clarify_inbox_item`. Ask when unsure. For
   each team project in `inbox.projectInboxes`, read its captures with
   `priotas_list_inbox` (its `workspaceId` and `projectId`) and propose what
   each is: a task, a project or `someday`. Clarify one only when the user
   says so, one at a time, with that `workspaceId`: it puts the work in front
   of the team. For a task or `someday`, if the capture's
   `clarifyDraft.assignee` names someone, that is the user's saved choice: say
   it in your proposal and pass it. With none saved, pass no assignee unless
   the user names a person. A project takes no assignee.
2. **Projects, what moves it forward?** For each project in `projects.stalled`
   propose a next action, or Someday when the user says so. For a personal
   project a waiting-for is the other way forward. Waiting-fors are personal:
   a team project (`workspaceKind` is `team`) takes a task, with the row's
   `workspaceId`, never a waiting-for.
   For each in `projects.waitingOn` say what holds it. `waitingBecause` is
   `project`: `priotas_get_item` on it lists its blockers. `tasks`: its open
   tasks are all blocked. List them with its `projectId` and `blocked: true`,
   on `priotas_list_next_actions` for a personal project and on
   `priotas_list_tasks` with the row's `workspaceId` and
   `assignee: "everyone"` for a team project. Each says whose blockers hold
   it (`blockedVia`), and `priotas_get_item` names them: on the task itself
   for `own`, on its parent task (`parentTaskId`) for `parent`. Then ask
   whether the project should still wait. For each in
   `projects.somedayDue` propose making it active again or a new look-again
   date.
3. **Next actions, still worth doing?** For each in `actions.pastDeadline`
   propose a new deadline, done, or dropping it. For each in `actions.slipped`
   propose a new planned date, done, or dropping it, and never a deadline: a
   slipped plan is not a missed deadline. For each in `actions.unblocked` ask
   whether to start it now. For each in `actions.undated` propose finishing
   it, a planned date (never a deadline), or letting it go.
4. **Waiting for, still waiting?** `waiting.late` holds two kinds of row. For
   each of the user's own waiting-fors, offer to draft the follow-up message
   from the row itself and to move its follow-up date
   (`priotas_update_item`). A row with `delegatedTask: true` is a team task
   the user delegated, past its deadline, with no follow-up date: offer to
   draft a nudge to the person who holds it. Change its deadline only if the
   user says deadline and its team is one they allowed for this assistant
   (`priotas_update_task` with the row's `workspaceId`;
   `priotas_get_workspace_summary` lists those teams). A delegated task from
   any other team is here to read: draft the nudge and leave the task as it
   is. Do not send anything.
5. **Finished by others, does this look right?** Give `toReview.total` and the
   counts by project and by who finished. Read rows only for the group the
   user picks, with `priotas_list_review_queue` and that group's `projectId`,
   `completedBy` or `workspaceId`. When the user says a task is right, mark it
   reviewed with `priotas_mark_reviewed`; when it is not, send it back with
   their reason with `priotas_reopen_task`. Pass a team row's `workspaceId`.
   Never work through the whole queue unasked, and never mark work reviewed
   the user has not looked at.
6. **Someday, still someday?** For each in `someday.due` propose making it
   active, keeping it with no look-again date, keeping it with a new date, or
   suggest the user delete it.
7. **The week ahead, what is coming?** Read `ahead` day by day, each with what
   it is (a deadline, a follow-up, a reminder, a look-again date). A
   waiting-for is there once, on its follow-up date or else its deadline:
   `dateField` says which, and `otherDay` with `otherField` is its other
   date, so name a deadline it holds too. Offer to move anything that will
   not happen. `dateField` says why an entry is in the week, not what to
   write: a move writes its `planField` (`plannedDate`, `followUpDate` or
   `remindAt`), and `deadline` only when the user says deadline or due. If
   the new day would fall after its deadline, say so and ask.
8. Summarise the decisions in one paragraph, say what was walked past and left
   as it is, and ask the user to press **Done reviewing** in Priotas. The
   reviewed stamp is theirs to set.

Rules:

- A review is answered with reads. Propose, and change something only when the
  user says so.
- Move work to Someday, reopen a task or complete a project only when the user
  says so. Delete only what they ask you to delete.
- Write `deadline` only when the user says deadline or due. Everything else
  that moves a date writes the planned date, the follow-up date or the
  reminder's time.
- If the connection has no write tools, walk the review and let the user make
  the changes in Priotas.
- Preserve each row's `workspaceId` when acting on a team row.
