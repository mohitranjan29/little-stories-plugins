---
name: briefing-my-work
description: "Briefs a teammate from Central Brain: what is with them, late, due today and this week; or plans their week. Use for brief me, what's on my plate, what's late, plan my week, team load."
---

# Briefing someone on their work

## The brief

1. Call Central Brain's `my_work` tool (leave `person` out for the person asking).
2. Call `projects` with view `late` for what is late across projects.
3. Optionally call `reels` with `from: "drops"` and `days: 3` for new drops.
4. Answer in this order, briefly, linking each item: what is with them now, what is late and whose it is, what is due today, then this week, then new drops. Only what needs action. Start with one line on the day.

## Planning the week

Call `my_work` and `calendar` (view `publishing`, this week). The calendar shows as an agenda under your answer. Give a plan day by day, Monday to Saturday: what to do first each day, what is late and must go today, and anything posting that depends on them. Late things go on top.

## The team

- Who is free or overloaded: `team` (hours due against hours they have, minus leave).
- Deadlines and meetings: `projects` with view `deadlines`.
- A line's health this month: `projects` with view `cycles`.
