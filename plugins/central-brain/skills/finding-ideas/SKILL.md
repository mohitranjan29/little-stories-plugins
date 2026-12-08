---
name: finding-ideas
description: "Finds reel ideas for one of our pages from team saves, trends and the formats that win in its niche. Use for ideas, what to make next, which format to use, or what to jump on this week."
---

# Finding ideas

Ideas come from three places in Central Brain: what the team saved (the learning library), what is trending now, and the page itself. An idea is only useful if it fits the page, so the page's DNA comes first.

## Steps

1. **The page.** Call Central Brain's `pages` tool with the page (view `dna`). Note its buckets, its audience and the hooks it uses. If no page is named, ask which, or call `pages` with no page to list them.
2. **What the team saved.** `library` view `saved` with `whose: "team"`, `days: 30` and the page's niche or category (`category`, or `niche` for finer words). For a topic, add `words`.
3. **What the set has in common.** `library` view `patterns` with the same filters (add `scope: "all"` to include everything Radar and Page DNA read). This gives the formats, hooks and format-and-niche pairs that beat their creators' usual.
4. **What is rising now.** `trends` view `topics` with the page (or its niche), `days: 7`.
5. **Ideas.** Give ten, grouped under the page's buckets. Each one gets:
   - a working title, the angle in one line and the hook type
   - the format (from the patterns: say why it suits this idea)
   - the reel it came from, with its link, and what to borrow from it (mechanism, never words)
6. Ask which ones to develop, then hand over to the writing-reel-scripts flow.

## Shorter asks

- **"Which format should this be?"** Steps 1 and 3 only, for the topic's niche. Recommend one format, with three example reels that beat usual, and say when the second-best format would be better.
- **"What should our pages jump on this week?"** `pages` view `list`, then `trends` view `topics` for each page's niche (or `trends` view `outliers` with the page). Give each page one trend, the angle and a first line in its voice. Skip a page when nothing honestly fits.

## Rules

- Borrow mechanisms (format, hook shape, structure), never words. Name the reels a pattern comes from.
- Every idea must fit a bucket in the page's DNA. Say so when one is a stretch.
- "Team" saves are mostly from a few people. Say that when the set is thin (fewer than about 20 reels), and widen to `scope: "all"`.
- Show the source reels with `show_reels` (one section per bucket) rather than as a list of links.
