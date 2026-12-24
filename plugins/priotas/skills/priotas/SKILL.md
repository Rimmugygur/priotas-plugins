---
name: priotas
description: Manage tasks, projects, inbox captures and planning in Priotas. Use when the user asks to work with their Priotas workspace, what is overdue or due, or to review their Priotas inbox or projects.
---

# Priotas

Use the connected Priotas MCP tools. Start with `priotas_get_workspace_summary`
to identify the workspace, its kind and available access. Discover tools by their
`priotas_` names; the host may add a plugin namespace. At the start of a
conversation the server may still be connecting, so if no `priotas_` tools are
listed, search the available tools for `priotas_` first; the host waits for a
connecting server inside that search. Only when the tools stay unavailable, ask
the user to connect Priotas and start a new conversation. Never request tokens
or passwords in chat.

If Priotas refuses a connection that worked before, the user may have signed out
everywhere or reset their password, which disconnects every assistant. Ask them
to connect Priotas again, and do not retry.

If a call is refused because Priotas is read-only, the user's trial or
subscription has ended. Tell them what the message says and stop there: do not
retry, and do not look for another tool that gets it done. Reading still works,
and so do deleting to the trash and restoring from it, when they ask for that.
They subscribe in the app, under Plan and billing on the Account page. Somebody
who owns or administers a team they are in can also pay for their plan, in the
same place. You cannot do either for them, you never change who pays for whom,
and you never ask for a card. Once they say it is done, the call works again
without reconnecting.

## Which read answers which question

Pick the read by the question. Each of these is one call.

| The user asks | Personal connection | Team connection |
|---|---|---|
| What is overdue, on today, tomorrow or this week; explain my dashboard | `priotas_get_agenda` | `priotas_get_agenda` |
| What do I have coming up in one team | `priotas_get_agenda` with that `workspaceId` | `priotas_get_agenda` |
| What is coming up, late or overdue for a whole team, everyone's | `priotas_get_team_agenda` with its `workspaceId` | `priotas_get_team_agenda` |
| One list by date (late, today, this week, undated) | `due` on `priotas_list_next_actions` or `priotas_list_waiting` | `due` on `priotas_list_tasks` |
| Plan my day | the `plan-day` skill | the `plan-day` skill |
| My weekly review; what needs my attention this week | `priotas_get_weekly_review` (the `weekly-review` skill walks it) | not offered |
| What is a team working on; one person's, unassigned or blocked tasks there | `priotas_list_tasks` with its `workspaceId` and `assignee` | `priotas_list_tasks` with `assignee` |
| What did others finish for me | `priotas_list_review_queue` | `priotas_list_review_queue` |
| One thing the user names or describes; what is left on a project | `priotas_search`, then `priotas_get_item` | the same |

The agenda and the weekly review hold only what is the user's to deal with:
everything in their personal workspace, with or without an assignee, the team
tasks assigned to them, and the look-again dates of what sits in Someday in
team projects they own. That last kind can be a task assigned to a colleague:
it is there because the project is the user's, so name it as a look-again date
in their project, not as their task. A team task is the user's only when it is
assigned to them, so never report a colleague's task as the user's.

There are two agendas, and the question picks one. "What do I have coming up",
"what am I behind on", "what is on my plate in the Design team" are about the
user: `priotas_get_agenda` (with the team's `workspaceId` for one team), which
holds what is the user's to deal with, as described above. "What is coming up
in the Design team", "what is overdue for the team", "who is behind" are about
the team: `priotas_get_team_agenda`, one team's dashboard, everyone's. It is
also the read for what is late for everyone: the team's task list leaves out
project deadlines and look-again dates. Every row there names who holds it,
and it is the user's only when `mine` is true. Say whose each item is, and
never report a row as the user's unless `mine` is true. When `coverage` is
`limited` the user's access to the team is limited to some projects or areas,
and the lists and the counts hold only the work there: say the answer is not
the whole team's. When you cannot tell which the user means, ask, or answer
with their own agenda and offer the team's.

Find items with `priotas_search` or `priotas_list_projects` with `q`, then
read details with `priotas_get_item`. Use returned IDs, not guessed identifiers.

`priotas_search` and `q` on every list match the same way. Pass the words the
user used, in any order, with or without accents: they match an item's title,
its notes or body, its labels, its comments, and the names it carries (its
project, lane, context, and in a team its assignee or owner). So a thing the
user describes ("the task about the printer quote") is found by a word from
its notes or a comment, not only by its title. A part of a word matches in a
title only, and a small typo in a title is forgiven. Put words in double
quotes to match them as a phrase, exactly as written, and a minus before a
word to leave out what holds it. A project is not found by the title of a task
inside it: search for the task, which names its project. A comment or a label
added a moment ago is found a few seconds later.

On a personal connection `priotas_search` searches the personal workspace and
the user's teams together, so a hit can sit in a team. Every hit carries its
`workspaceId`, `workspaceName` and `workspaceKind`: say which team it is in,
and pass that `workspaceId` to `priotas_get_item` and to the write tools to act
on it there. Pass `workspaceId` to the search itself to keep it to one
workspace. In a team the user did not allow for this assistant the search finds
only the user's own tasks and projects, so finding nothing there does not mean
the team holds nothing: say so when it matters. A team connection searches its
own workspace only. A hit also gives its `status`, its `project` (id and
title) and `matchedIn`, where the match is: title, context for a name it
carries, body or comment. For body and comment, `snippet` is the piece that
matched. `total` is how many items match in all: when it is more than the hits
returned, narrow the search with more words, `kinds` or `workspaceId`. On a
personal connection `q` needs at least two letters or digits, unless
`workspaceId` keeps the search to one workspace.
A project's details include its tasks. Respect an explicitly named alternative
source such as GitHub; this skill does not redirect unrelated work into Priotas.

## Dates: planned and deadline

A task, a project and a waiting-for can carry two dates. The **deadline** is
when it must be done. The **planned date** (a waiting-for's follow-up date, a
reminder's time, the look-again date of something in Someday) is when the user
means to deal with it. They are different promises, so keep them apart in what
you say and in what you write.

`priotas_get_agenda` is the user's dashboard in one call: `pastDeadline`,
`slipped`, `today`, `tomorrow` and `next7Days` (and `later` with `to`), plus the
inbox, To review and stalling-project counts. It holds only the user's own
items, as their dashboard page does: on a personal connection the team tasks
assigned to them too, and the look-again dates of what is in Someday in team
projects they own, whoever holds those tasks. No other work of a colleague's
is on it.
`workspaceId` narrows it to the user's items in one workspace, for "what do I
have coming up in" a team. It narrows the lists only: the counts stay the
connection's own, and an empty answer is about that workspace, not about
everything. `dates` is `all`, `planned` or `deadline`: use `all` unless the
user asks for only their deadlines or only their plans.

`priotas_get_team_agenda` is one team's dashboard for everyone: the same
lists, `dates`, `to` and `notRead`, over the team's tasks, projects and
look-again dates, with the team's inbox and stalling-project counts. A task carries `assigneeId`
and `assigneeName` (absent when nobody holds it), a project its owner, and
`mine` says whether the user holds the row. A team has no waiting-fors or
reminders, and To review stays on the user's own agenda. On a personal
connection it needs the team's `workspaceId` and works only in a team the user
allowed for this assistant; a team connection takes no `workspaceId`.
Everyone's is everything the user can see in the team, as on the team's task
list: a member whose access is limited to some projects or areas gets only
the work there, counts included, with `coverage: "limited"`.

- Late is two lists. With `dates: "all"`, the default, `pastDeadline` is a
  deadline that has passed and `slipped` is a planned, follow-up, remind or
  look-again date that has passed while any deadline is still ahead. An item
  whose deadline is today is then due today, not late.
- Something in Someday (kind `someday`, or a project marked `parked`) is placed
  by its look-again date alone. A deadline it keeps is not read until it is
  active again, so it can be in `slipped` with a passed deadline on its row,
  and it is never in `pastDeadline`.
- `dates` changes what the lists hold. With `"planned"` only plans are read:
  every passed plan is in `slipped`, whatever its deadline, and `pastDeadline`
  is empty. With `"deadline"` only deadlines are read and `slipped` is empty.
  Say which you used when you explain a row.
- Use `all` unless the user asks for only deadlines or only plans. A read by
  one kind says nothing about the other, so its answer carries `notRead`,
  counted over the same work as the lists against what `all` returns. `late`
  and `inWindow` are the items it left out: past their deadline, or with a
  deadline in the window, after a read by plans; slipped, or planned in the
  window, after a read by deadlines. `lateOnThisAnswer` is how many of its
  own rows are late by the date it did not read. When a count is not zero,
  say so ("three more have slipped and four are planned this week") or read
  again with `all`. Say that nothing is past its deadline, or that nothing
  has slipped, only from `all` or when `late` and `lateOnThisAnswer` are
  both zero.
- Asked what is overdue, answer from `all` with both lists, deadlines first,
  named separately, never as one count: "Nothing is past its deadline. One
  follow-up has slipped: Logo from Anna, planned for 17 November."
- Say "due" and "overdue" only for deadlines. A plan is "planned for" and
  "slipped".
- Each entry's `dateField` says which date placed it. It is not what to write.
  To reschedule ("move it", "push it", "do it Friday") write the entry's
  `planField`: `plannedDate`, `followUpDate` or `remindAt`. Write `deadline`
  only when the user says deadline or due. If a new planned day would fall
  after the deadline, say so and ask before touching the deadline.

For one list by date, `priotas_list_next_actions`, `priotas_list_tasks` and
`priotas_list_waiting` take `due` (`overdue`, `today`, `tomorrow`, `week`,
`none`) and `dates`. `due: "overdue"` with `dates: "deadline"` is what is past
its deadline; with `dates: "planned"`, what has slipped. The two task lists
take `sort: "date"`.

Areas sit above projects (Home, Work, a client) and have no status or dates.
`priotas_list_areas` lists them and `priotas_search` finds one by name. For
"what's open in Work", ask the task list for that `areaId`
(`priotas_list_next_actions`, or `priotas_list_tasks` in a team), not one
`priotas_get_item` per project; add `projectId: "none"` for only the tasks filed
directly on the area. Next actions hide blocked tasks, so ask again with
`blocked: true` when the user wants the whole open workload. Pass the area's
`workspaceId` for a team area; from the personal connection next actions are the
user's own tasks there and `priotas_list_tasks` with `assignee: "everyone"` is
everyone's. When the user names an area for new work, file it there with
`areaId`.

A task and a project are each in one lane or none: `lane`, one plain word
(up to 30 characters, stored lowercase). A task's lane is one of its
project's lanes, the columns of the project's board; a task filed directly
on an area takes a word its area's task board groups by, and a task filed
nowhere is in none. A project's own `lane` is its place on its area's
Projects board. `lane` works on `priotas_create_task`, `priotas_update_task`,
`priotas_clarify_inbox_item`, `priotas_update_item` (an idea in Someday, a
capture's draft), `priotas_create_project` and `priotas_update_project`.
Setting another lane replaces the current one, and `lane: ""` on an update
takes the item out of its lane. `priotas_list_tasks` and
`priotas_list_next_actions` filter by `lane`: one, or several
comma-separated.

Labels say what a task or a project is about: many per item (at most 10),
plain words under the lane's rule, the workspace's own vocabulary. Read it
with `priotas_list_labels` (each label with how many tasks and projects carry
it; a team's with its `workspaceId`) and reuse those words before making a new
one. `labels` on `priotas_create_task`, `priotas_create_project` and
`priotas_clarify_inbox_item` is the whole set. On `priotas_update_task`,
`priotas_update_item` (an idea in Someday, a capture) and
`priotas_update_project`, `labels` replaces the whole set (`[]` clears it),
while `addLabels` and `removeLabels` change only the words they name: use
those to tag or untag an item without touching its other labels, and never
send them with `labels`. An item over 10 labels is refused whole.
`priotas_list_tasks`, `priotas_list_next_actions`, `priotas_list_projects` and
`priotas_list_inbox` filter by `labels` (comma-separated, any of them). A label
is not a lane (the one column of a board an item sits in) and not a context
(the user's own, where or with what the work is done). In a team the user did
not allow, the user's own rows still take label changes.

Renaming or deleting a label changes every task and project in the workspace
that carries it, including items some members cannot see: `priotas_rename_label`
(`from`, `to`) and `priotas_delete_label` (`label`). Use them only when the user
asks for exactly that, and never delete a label because it looks unused. In a
team they need the team allowed and the user its owner or an admin. Renaming
onto a label already in use would merge the two and is refused: tell the user
to do that in Priotas, under Workspace settings, Labels.

Personal lists include team tasks assigned to the user. Preserve each returned
`workspaceId` when acting on those rows. A write's result names the workspace
the row lives in too: pass that `workspaceId` back on the next call for the
row. On a personal connection
`priotas_get_workspace_summary` also lists the team workspaces the user allowed
for this assistant: pass a
team's `workspaceId` to `priotas_list_tasks` for its tasks and to
`priotas_list_people` for its members, and to `priotas_create_project`,
`priotas_create_area` or `priotas_create_task` to create there (the user owns a
project created this way). You have the access the user has there: you can edit
and finish any task they can reach, and assign one with `assigneeId` (a `userId`
from `priotas_list_people`, `""` to unassign). Assigning tells that person, so
do it when asked. Changing a project's owner stays the person's decision.

`priotas_list_tasks` always needs `assignee`, which says whose tasks you are
asking for: `everyone` for everyone's, `me` for the user's own, `none` for
the unassigned, or a member's `userId`. A call without it is refused.
Everyone's is every task the user can see in the team. For a member whose
access is limited to some projects or areas that is only the tasks there, so
never call such a page the whole team's. A row
there is the user's only when it is assigned to them, so never report a
colleague's task as the user's. For the user's own work use
`priotas_list_next_actions` or `priotas_get_agenda`.
`priotas_list_inbox` with a team's `workspaceId` reads that team's captures,
and `priotas_clarify_inbox_item` with the same `workspaceId` clarifies one,
into a task, a project or `someday`. A team's capture is the team's:
clarifying it puts the work in front of everyone, so do it only on the user's
word, one capture at a time, never as a batch. It needs a team the user
allowed for this assistant, and the reply names the team it landed in.

The user chooses which teams an assistant on a personal connection works in.
The summary says how many teams are not allowed. In a team that is not allowed
you still read and update the user's own rows there, the ones the merged lists
show (tasks assigned to them, projects they own or pinned): get, update, finish
and comment work with the row's `workspaceId`. You also read what else their own
lists show from it: the Someday tasks in projects they own, and the tasks they
delegated. Everything else there is refused
(everyone's tasks, the people, creating anything, another person's task), and
on the user's own rows these are refused too: a change of assignee, a
move to another project or area, a change of blockers (`blockedBy`,
`blocks`), a move to Someday, reopening a finished task, completing a
project, marking work reviewed, following, pinning, making a task a step,
a project's lanes, editing a comment and deleting. A call that asks for one of
those with other fields is refused whole, so send the other fields on their
own. When a call says
this assistant isn't allowed to work in a team, do not retry it and do not look
for another way in: tell the user they can allow that team in Priotas under
Account, Connected assistants, and carry on with what does not need it.

Contexts and note folders are the user's own names for where work is done
and where notes are filed. Never guess one: `priotas_list_contexts` gives each
context's id and how many open next actions carry it, and
`priotas_list_note_folders` gives the folder tree with each folder's path.
Use an id from there as a `contextId` or a note's `folderId`. Create one
(`priotas_create_context`, `priotas_create_note_folder`) only when the user
asks for it; a name that already exists is refused and the error names the
one to use. `priotas_update_context` renames a context, and
`priotas_update_note_folder` renames a folder or moves it under another.
Deleting either stays with the user.

A note is linked to the items it is about, where an item is `{kind, id}` and
`kind` is `task`, `project`, `waiting`, `reminder`, `note` or `area`. There are
two ways, and they can hold the same item:

- Attach it. `links` on `priotas_create_item` (kind `note`), and `addLinks` and
  `removeLinks` on `priotas_update_item`, each a list of `{kind, id}`. Nothing
  is written in the note's text, and the links the note already has stay,
  the person's included. This is what "put this note on the Launch project" or
  "file it under the Home area" asks for.
- Mention it. `[[kind:id|Title]]` in `bodyMd` shows as a link in the text and
  links the note too. Use it when the sentence itself refers to the item. These
  links follow the text: take the wiki link out and that link goes. A link
  inside a code block or inline code is only text.

Every link in a result carries its `source`: `manual` (attached) or `body` (from
the text). `removeLinks` takes off an attached link only. If the text names the
item too, the note stays linked and the result says "Still linked from the
note's text": to unlink it fully, edit the body, and say so to the user rather
than calling `removeLinks` again. To find the notes on an item, call
`priotas_list_items` with kind `note`, `linkedKind` and `linkedId`. Notes and
the items they link live in the personal workspace: a team item's id is not
found.

Team workspaces use tasks and projects;
personal workspaces also have inbox, next actions, waiting-fors and Someday (tasks and projects shelved for later).
The tool inventory depends on workspace kind and granted scopes.

For an unstructured idea the user wants saved, use `priotas_capture`, with a
`projectId` or an `areaId` (one or the other) when the user names where it
belongs. A capture
is a task in Inbox; clarifying it with `priotas_clarify_inbox_item` moves it into
the flow (or converts it in place), so what it became keeps the capture's id.
An idea in Someday (a capture clarified with `as: someday`) needs no project,
in a team either: it can sit in a project, on an area or in neither.
A clarify into a task takes the rest in the same call: `areaId` to file it on
an area, `parentTaskId` to make it the next step of a task, `blockedBy` and
`blocks`, and `repeat`. If one of those is refused after the capture was
clarified, the error says so: fix that part with `priotas_update_task`, do
not clarify again.
In a team, a capture the person has started to clarify can carry
`clarifyDraft.assignee` in `priotas_list_inbox`: a member's `userId`, `me`,
or `none` when they chose that nobody holds it. Absent means they have not
decided. The list's text says it on the capture's line as `saved assignee`,
and who holds the capture now as `held by`. When you clarify that capture
into a task or `someday` for them, keep
their choice: pass the `userId` as `assigneeId`, use `assignToMe` for `me`,
and pass `assigneeId: "none"` for `none`. Say the choice in your proposal ("as
a task for Anna, as you saved"), so the user's yes covers it. With no saved
choice pass neither, unless the user names a person: whoever holds the capture
keeps it (a new capture is nobody's), and assigning tells that person. There
is one exception, the move's own: a capture that already has a holder (a task
sent back to the inbox keeps one), clarified into a project that person has no
access to, is unassigned by the move, as any task moved out of its assignee's
reach is. The person who gave it to them and the task's followers are told;
the holder is not, since they cannot open it where it now is. Say so before
you move such a capture. A
project has an owner, not an assignee, so a clarify into a project takes
neither.
Reverting a clarify on the Assistant changes page brings the capture back to
Inbox, on the project it waited in, with the choices saved on it. A clarify
that also assigned is two changes there, the assignment and the clarify:
undoing both, in either order, puts everything back, except a holder the move
itself unassigned (above): the capture comes back with nobody, and the user
assigns it again. A clarify into a step (`parentTaskId`) adds a third change,
the step. Those are undone from the top of the page down: the assignment, the
step, then the clarify. In another order Priotas may ask the user to confirm a
revert, because the task has changed since.
Never move work back to the inbox: that is the person's decision. Planning and review requests
can be answered with reads; they do not by themselves authorize changing dates,
assignments or statuses.

Someday is a place a task or a project waits in, out of the flow. When the
user asks for it, move a task there or back with `status` (`someday` or
`active`) on `priotas_update_task`, in the same call as a move to a project
or an area if they want that too; `plannedDate` is then the date to look at
it again. `priotas_create_task` takes `status: someday` for a task that
starts there. A project moves with `status` on `priotas_update_project`; in
Someday it takes its tasks out of everyone's lists, so in a team say that
before you do it. A status on a done task or on a capture is refused: reopen
the one, clarify the other. Suggest a move to Someday in a review; make it
when the user says yes.

Tasks and reminders can repeat. Set a rule with `repeat` on `priotas_create_task`,
`priotas_update_task` and, for reminders, `priotas_create_item` and
`priotas_update_item` (a reminder rule carries `tz`, the person's zone);
`stopRepeating` ends it. Only send the rule's shape (unit, every, weekdays,
monthDay or ordinal and weekday, basis, until); the server owns the anchor and
the occurrence. Finishing a repeating task creates the next instance, which the
finish result names; reads carry `repeat`, `seriesId` and `nextOccurrence`.

Complete requested work with `priotas_finish_task` and a concrete summary of the
result. `priotas_update_task` cannot set completion status. Write Markdown in
notes and descriptions; preserve attachment references when editing bodies.

A step is a task inside another task. `parentTaskId` on `priotas_update_task`
makes an existing task the last step of that task, and an empty string takes
a step out again. A step is where its task is, so joining takes the task's
project, area and place (which can take it out of its lane) and
`parentTaskId` is not combined with `projectId`, `areaId` or `status`.
`afterId` or `beforeId` places a step among its sibling steps, and any other
task in the manual order of its list. Steps are worked in order: a later step
waits for the ones before it. A task cannot be made a step of a capture,
since that would move it back to the inbox: clarify the capture first.

Every project keeps its own lanes, in order, each with an optional limit:
they are its board's columns. Typing a lane on a task adds it to the
project's list, and a lane stays when its last task leaves it.
`priotas_get_item` on a project lists its Lanes with how many tasks each
holds and its limit. `lanes` on `priotas_update_project` replaces the whole
list, in order, each `{lane, limitCount}` (`limitCount` optional): read the
current list first and send it back with your change. A lane write never
drops a lane that tasks are in: one you leave out that still has tasks is
kept after the ones you listed, and the result says which lanes it kept
because they have tasks; an empty lane you leave out is dropped. Removing a
lane that tasks are in is the user's, in Priotas, where they choose where its
tasks go. `renameLane` (`{from, to}`) renames one lane, and every task in it
goes with it. Renaming onto a lane that already exists would merge two lanes
and is refused: tell the user to do that in Priotas. `lanes` and
`renameLane` do not go in the same call: rename first, then reorder.

An area keeps its own lanes the same way: the columns of its Projects board,
which its projects sit in. A project given a lane while it is in an area, or
moved into one with its lane, adds the lane to the area's list, and a lane
stays when its last project leaves it. `priotas_get_item` on an area lists its
Lanes with how many projects each holds and its limit. `lanes` and
`renameLane` on `priotas_update_area` work as on a project, with projects in
place of tasks: send the whole list in order (read it first), a lane with
projects in it is never dropped by the list, a rename takes every project in
the lane along, a rename onto an existing lane is refused, and removing a
lane with projects in it is the user's, in Priotas. In a team the user did not
allow, an area's lanes are refused: an area is never one of the user's own
rows.

To bring a finished task back, call `priotas_reopen_task` with `reasonMd`: why
it comes back, which is posted as a comment for whoever finished it. It keeps
its assignee. A reopened step reopens its task. Skip one occurrence of a
repeating task with `priotas_skip_occurrence`; tick a reminder with `done` on
`priotas_update_item` (a repeating reminder moves on to its next occurrence
instead, and the result says which happened).

Complete a project with `priotas_finish_project` and a summary of what was
achieved. It does not finish the project's tasks, so read them first
(`priotas_get_item`) and tell the user what is still open before you complete
it. `status: active` on `priotas_update_project` reopens a completed project.

`priotas_mark_reviewed` takes a finished task off the user's To review list
(`priotas_list_review_queue`). Use it when the user has looked the work over
and says it is fine, never to clear the list for them. `priotas_set_follow`
follows or unfollows a team task or project for the user, with `reviews` to
put its finished work on their To review list; it sets the user's own follow
only. `priotas_set_pin` pins a team project to the user's personal Projects
list or takes it off. `priotas_update_comment` replaces the text of a comment
the user wrote; someone else's comment is refused.

`priotas_convert_item` changes an item's kind in place. When the new kind
cannot hold something the item has (steps, blockers, comments, an assignee, a
repeat rule, a field), the call is refused and lists what would be dropped.
Tell the user exactly what is on that list and ask. Only after they say yes,
call again with `acknowledgeLoss: true`; never set it on your own, and never
recreate the item to get around the refusal. What the conversion drops is kept
for 30 days: Revert on the user's Assistant changes page brings the item back
as it was, and tells them if something could not return. Four refusals are
final, with or without `acknowledgeLoss`: into a note (a note does not convert
back, so only a lossless conversion is allowed), a capture in the inbox that
would lose something (clarifying it is the user's then), a project that still
holds work, and a team the user did not allow. For those, direct the user to
Change type in Priotas.

To delegate a personal task, convert it to a waiting-for with
`priotas_convert_item` (`to: waiting`, `who`); a team task is delegated by
assigning it, never by converting. Its planned date becomes the follow-up date when you
leave `followUpDate` out; pass a date to set another, or an empty string for no
follow-up date.

## Weekly review

`priotas_get_weekly_review` returns the review page's own sections in one call
(personal connections): `inbox`, `projects` (`stalled`, `waitingOn`,
`somedayDue`), `actions` (`pastDeadline`, `slipped`, `unblocked`, `undated`),
`waiting.late`, `toReview` (counts by project, by who finished and by
workspace), `someday.due` and `ahead` (the week's hard dates). Every list
carries its `total` and `hasMore`. Where `hasMore` is true, say so and read on
with `limit` (up to 200) and `offset`. `waiting.late` also holds team tasks the
user delegated (`delegatedTask: true`): those have a deadline and no follow-up
date. The lists are live, so after any change
in a section read it again from the start and never carry an `offset` across a
change. For a long To review queue give the counts and read one group with
`priotas_list_review_queue` (the group's `projectId`, `completedBy` or
`workspaceId`), never every row unasked. An `ahead` entry's `dateField` says
why it is in the week, not what to write: to move one write its `planField`,
and `deadline` only when the user says deadline or due. A delegated task in
`waiting.late` is changed only in a team the user allowed for this assistant;
from any other team it is there to read. The `weekly-review` skill walks the
review step by step. Marking the review done is the user's.

`priotas_list_waiting` is what the user is waiting on: their waiting-fors and,
read-only, the team tasks they delegated. For the late ones pass
`due: "overdue"`. Late means the deadline has passed, or the follow-up date
has passed while any deadline is still ahead. An item whose deadline is today
is due today, not late, and a delegated team task counts by its deadline alone.
`projectId` keeps one project's.

Delete only what the user asked you to delete, with `priotas_delete_item`
(kind `task`, `project`, `waiting`, `reminder`, `note`, `area`, or `inbox` for
a capture). Nothing is destroyed: the item goes to the trash with everything
on it (a task's steps, comments, files and blockers), waits there 30 days, and
the user restores it from the Trash page or from Assistant changes. Say what
went with it; the result lists it. A project or an area must be empty first:
when the delete is refused for that, say what is still in it and ask, do not
delete its tasks to get there. In a team, deleting a project takes the
workspace owner or an admin. `priotas_list_trash` lists what is in the trash
and `priotas_restore_item` brings one back by its `trashId`; if the result has
`notes`, tell the user what could not be put back. You cannot delete forever
or empty the trash: those are the user's, in Priotas.

Only report a change after the tool confirms it. If a write has an uncertain
outcome, read the affected item before retrying, especially for captures and
creation. Users can inspect and revert assistant changes in Priotas under
Account → Assistants → Assistant changes. A revert goes back the way the app
would: reverting a reopen finishes the task again, and the page says what
stayed as it was (a parent task that stays open, a task that no longer
repeats).
