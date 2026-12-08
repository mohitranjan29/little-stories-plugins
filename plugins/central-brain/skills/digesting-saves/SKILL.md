---
name: digesting-saves
description: "Summarises what the team saved in Central Brain's library over a week or month (themes, standouts, who saved what), or one teammate's taste. Use for a saves digest or what someone saves."
---

# Digesting the team's saves

## The weekly digest

1. Call Central Brain's `library` tool, view `saved`, with `whose: "team"`, `days: 7` and `limit: 60`.
2. `library` view `patterns` with the same filters: formats, hooks and categories, and what beat usual.
3. The digest, on one screen:
   - **The week in two lines:** how many reels, from how many people, and the strongest theme
   - **Themes:** three to five, each with two or three reel links and what to borrow
   - **Standouts:** the five breakouts, one line each on why they worked
   - **Who saved what:** one line per person, so people see each other's finds
   - **Try this week:** three ideas, each tied to one of our pages
4. For a month, use `days: 30` and add what changed since the month before (run `patterns` twice).

## One person's taste

`library` view `saved` and view `patterns` with `whose` set to the teammate's name. Describe their taste: the niches, formats, hooks and creators they keep saving, and what that says about the briefs they will enjoy. Keep it kind and useful, for briefing and pairing people, never for judging them.

## Rules

- Link every reel you mention. Borrow mechanisms, never words.
- If the set is thin, say so and suggest more people send reels to Drop or import their Instagram saves.
- Show each theme's reels and the standouts with `show_reels` (one section per theme) rather than as lists of links.
