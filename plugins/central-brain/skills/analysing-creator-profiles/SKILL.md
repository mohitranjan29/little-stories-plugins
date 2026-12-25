---
name: analysing-creator-profiles
description: "Analyses a creator's Instagram or YouTube profile with Central Brain, adding it via Radar if new, and says what our pages should borrow. Use when given a handle or profile link."
---

# Analysing a creator

1. Call Central Brain's `profile` tool with the handle. A profile card shows under your answer.
2. If it says they are not in the brain, call `add_profile`. The default **quick** read takes the latest 25 posts in about 5 seconds. Offer the **full** read (100 posts, about 15 seconds) when they want more history. Only Instagram Business and Creator accounts can be read, plus any YouTube channel. Set `watch: true` only if they want the creator on Radar's watchlist, read again whenever Radar's sweep runs (its daily run is off for now).
3. For the reels behind the numbers, open their top three with `reel`. If any reel is not in the brain, `read_reel` takes about 45 seconds each: say so, and ask before reading more than three.
4. Answer in five short points: topics, hooks, format, cadence and timing. Then say what one of our pages should borrow and what it should not. The card already shows the numbers; add the reasons behind them.

Say when the creator was last read (`last_read`): the numbers are from that day. If it is more than three days ago, offer `add_profile` to read them again.
