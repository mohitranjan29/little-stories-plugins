---
name: studying-reels
description: "Breaks down and remixes reels from a link (Central Brain or a new Gemini read) and finds reels in the brain and the team's library. Use for reel links, why a reel works, remixes or what's hot."
---

# Studying and remixing reels

## One reel from a link

1. Call Central Brain's `reel` tool with the link. A picture of the reel shows under your answer.
2. If it says the reel is not in the brain, call `read_reel` with the link. Tell the person first: a **quick** read takes about 45 seconds; **deep** (the fuller model) about 90, for a reel worth studying closely. If it says Gemini is still watching, call `read_reel` again with the same link: nothing is paid twice.
3. If `read_reel` says Instagram walled the link, ask for the creator's @handle and call again with `creator` set.
4. Answer in four short lines: the hook and its type, the beats, the payoff, the format and look. Do not repeat what the picture shows.

## Several reels

Each new reel costs about 45 seconds. Say the estimate first, read **three at most**, then ask whether to go on. Reels already in the brain are free and instant: prefer them.

## Remixing for a page

Read the page's DNA first (`pages` with the page). Keep the mechanic (hook type, beats, payoff) and move the subject into the page's world. Give three remix angles, each with its first line in the page's voice. Then follow the writing-reel-scripts flow for the one they pick.

## What the team saved (the learning library)

Every reel and profile people send to Drop, read here, follow on Radar or bring in from Instagram Saved is filed with its format, niche, hook, why it worked and what to borrow. Use `library`:

- "What have I saved about X": `library` with `words` (add `format`, `category` or `performance`). `whose: "team"` for everyone's, or a teammate's name.
- "What works in a niche": `library` view `patterns` with `category` (and `scope: "all"` to include everything Radar and Page DNA read). Name the reels behind each pattern, with links.
- Creators someone sent: view `profiles`. Reels like one reel: give `reel` (view `similar`).
- A sheet of it: view `export` gives CSV; save it as a file for the person.

Cards marked `depth: caption` were learned from the caption only: weigh them lightly.

## Finding reels

- What is breaking out: `reels` with `from: "flagged"`, `sort: "multiple"`, `days: 7` (add `category`). Say when Radar last read its creators.
- Reels about a subject: `reels` with `words`.
- One creator's best: `reels` with `creator` and `sort: "views"`.
- What is working for a page or niche: `trends` (view `topics`, or `outliers` for a page).

The covers show as a strip under your answer; the person can open all of them full screen. Add the pattern you see (topics, hooks, formats) and which of our pages each suits.

## Showing reels

When you would list more than two reels, call Central Brain's `show_reels` tool with sections (a title each, the reels by link, best first) instead of writing a list. Each cover plays the reel when tapped. Then write only the takeaway: the pattern and what to do with it.

## If `pages` is missing

The person has no access to Page DNA, or none to this page. Say so in one line: an owner can give it on God mode → People. Give the remix angles in general terms, and ask for two or three of the page's scripts before writing in its voice. Never write as if you had read the page's DNA.

## How fresh it is

Radar's creators are not read every day. Trends, flagged reels and outliers come with the date Radar last read them (`radar`): say that date next to anything you call new, rising or "this week". When it is more than three days old, say the numbers are from then, and that something newer may be missing.
