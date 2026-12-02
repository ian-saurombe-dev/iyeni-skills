---
name: sprintify
description: use this skill when working on a Jira task, or when I ask what to work on, to rank my tickets, or to plan my sprint

---

look at all the tickets that are assigned to me
rank them according to difficulty and priority
give me a step by step plan to complete each ticket in easy to follow steps

only use open tickets in the current sprint, and just list the ticket numbers of any backlog tickets
if Jira isn't connected, stop and tell me to connect Atlassian in claude.ai connector settings, and don't guess what my tickets are
find the linked GitHub issue for each ticket and read its latest "Handoff:" line, and flag the ticket if it has no GitHub issue

rate difficulty as S, M, L or XL with a confidence level
use story points if they're set, otherwise look at the ticket and the code
bump the size up a level for payments, push notifications, migrations or production data

rank by priority first, then due date, then tickets already in progress, then quick wins
put blocked tickets at the bottom and name what's blocking them
if one of my tickets blocks another, it goes first

flag tickets that are blocked, have no GitHub issue, have unclear acceptance criteria, haven't been updated in 14 days, or are due within 3 days
for each ticket, list the questions I should ask its author before I start
for each step, say which files to touch and how I'll know the step is done

every plan follows our workflow:
1. GitHub issue linked
2. branch claude/<slug> from fresh main
3. local Docker databases
4. failing test first
5. scrummy-review
6. a PR that says "Closes #N"
7. @claude review
8. update the Handoff line
9. stop, because Nyasha or Wadzy merges

start with a one-line summary, then a table of the ranked tickets, then the plans
save a snapshot to state/last-run.json and start the next run with what changed since then
never comment on, move or edit tickets or GitHub issues without asking me first
never make up fields, story points, file paths or numbers, and say "not checked" if you didn't verify something
