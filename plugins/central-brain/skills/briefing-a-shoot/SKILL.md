---
name: briefing-a-shoot
description: "Turns a reference reel into a reference pack, a shot list and an edit brief for one of our pages or clients, from Central Brain's reads. Use for references, shoot briefs, shot lists or edit notes."
---

# Briefing a shoot from a reference

## Steps

1. **The reference.** Call Central Brain's `reel` tool with the link. If it is not in the brain, `read_reel` (quick, about 45 seconds; say so first). For the card with its transcript, on-screen text and what is in frame, also call `library` view `reel` with the link.
2. **More like it.** `library` view `similar` with the reel, `limit: 8`.
3. **Who it is for.** `pages` with the page (view `dna`), or `client` view `facts` with `include_brand: true` for a client. If there is a task for it, `tasks` with `words` to find it, then `tasks` view `task` for its brief and dates.
4. **The reference pack:** the main reel and five to seven similar ones. One line each: what to borrow (mechanism, never words) and its link.
5. **The shot list:** for each beat of the reference (hook, beats, payoff, CTA), our version:
   - seconds, framing (close-up, medium, wide), where, who is on screen
   - what is said or shown, and the on-screen text with its style
   - props and b-roll to collect
6. **The edit brief:**
   - length, and cuts per minute from the reference's measured pace
   - caption style, text on screen, music under the voice or leading, sound effects
   - the opening frame, and what must land in the first two seconds
7. End with what to check before the shoot: facts (a client's come only from `client` view `facts`), rights, and the location.

## Rules

- The brief is for our page or client, in its voice and world: keep the mechanism, change the subject.
- Keep it to what a shoot team can act on: no essays, one line per shot.
- Show the reference pack with `show_reels` (the reference first) so the team can play each one.

## If `pages` is missing

The person has no access to Page DNA, or none to this page. Say so in one line: an owner can give it on God mode → People. Ask for the page's voice, length and audience in a few lines, and brief from those. Never write as if you had read the page's DNA.
