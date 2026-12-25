---
name: proposing-a-rule
description: "Proposes a house rule, taste note or format/craft change to the craft approver with evidence (craft_propose). Use when a lesson should become a rule; nothing goes live until they approve."
---

# Proposing a rule

The house craft (rules, taste, formats, crafts) changes only when the craft approver says yes. Anyone on the team can propose; nobody needs GitHub. A good proposal is one rule, in the house's words, with proof.

## If a tool is missing

No `craft_propose` → the person isn't on the team list for proposals (owners and editors) or Central Brain needs reconnecting. Write the proposal out (file, section, text, why, evidence) so they can send it to the craft approver.

## Steps

1. **Is it a rule?** It should hold for every future video of its kind, not just this client's taste this week. One client's preference belongs in their kit; a one-off fix belongs in the review.
2. **Check what's there.** `craft_search` with the key words, and `craft` (with `format` / `step` when it's narrow). If a rule already says it, the lesson is to follow it, not to add one. If a rule says something close but wrong, propose a **replace** with the exact current text.
3. **Pick the place.**
   - `house_rule` → HOUSE-RULES.md: every video, every format (sections are dated, newest first, or topics such as Standing).
   - `rule` → RULES.md: how the builder works (process, budgets, approvals).
   - `taste` → TASTE.md: the house eye (looks, pacing, what feels premium).
   - `format` with `target` (e.g. `vibe-edit`) → that format's FORMAT.md.
   - `craft` with `target` (e.g. `dialogue-cut`) → that craft's CRAFT.md.
   Give `section` with the heading it belongs under when there is one.
4. **Write it the house way.** A bold one-line rule, then the detail in a sentence or two, numbers where they matter (seconds, frames, LUFS, pixels). Quote the approver's own words when it came from them. Show the person the draft.
5. **Send it.** `craft_propose` with kind, target, section, the text (or `mode: replace` with `replaces`), **why** (what happened that this rule would have prevented or repeated), and **evidence**: review ids or links, reel links, film codes. Proposals without evidence are usually rejected.
6. **Follow it.** `craft_proposals` shows where it is (waiting, approved not yet synced, live, not taken) and the approver's note. Once approved, `craft` shows it on top straight away; it reaches the repo with the build server's next sync.
