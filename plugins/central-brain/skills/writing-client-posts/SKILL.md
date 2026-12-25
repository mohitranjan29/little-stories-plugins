---
name: writing-client-posts
description: "Writes or fact-checks client posts, carousels and captions with every fact and RERA number from Central Brain's client brain. Use for anything written for a client."
---

# Writing for a client

The client's brain in Central Brain is the only source of facts: sizes, prices, dates, amenities, RERA numbers. Their brand book sets the voice and the never-say words.

## Steps

1. **Read the facts and the voice.** Call Central Brain's `client` tool (view `facts`) with a plain-words `query` ("clubhouse amenities" and the project's name), the `project` if there is one, `include_brand: true` and the `platform` (instagram or linkedin). For carousels add `include_principles: true`.
2. **See what was already made.** `client` with view `work`, `days: 60`, so you do not repeat angles or lines.
3. **A page with its own DNA?** If the client has a Page DNA page for this channel (`pages` with no page lists them), read its `dna` and `examples` too; the DNA wins over the brand book on how a reel sounds.
4. **Angles first.** Five one-line angles; wait for the pick unless a finished draft was asked for.
5. **Write**, then end with **Facts used**: each fact and the document it came from. Then **Missing**: anything the brief needed that the brain does not have. Never guess a number.

## Rules that always apply

- A project post carries its RERA number, exactly as the client brain gives it.
- Follow the brand book's voice and never-say words.
- Captions carry plain keywords, never hashtags.
- Carousel slides: few words on each slide; the caption carries the detail.

## Fact-checking a draft

List each claim. Check it against `client` view `facts` first, then your own web search. Mark each one **supported**, **wrong** (with the fix and its source) or **not found**.

## If `pages` is missing

The person has no access to Page DNA, or none to this page. Say so in one line: an owner can give it on God mode → People. Follow the brand book's voice from `client`, and say the page's own DNA was not read. Never write as if you had read the page's DNA.

If `client` is missing too, stop: its facts are the only source. Say which access is missing, and never write a fact from memory.
