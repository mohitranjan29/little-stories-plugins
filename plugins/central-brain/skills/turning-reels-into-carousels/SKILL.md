---
name: turning-reels-into-carousels
description: "Turns a reel or a topic into an Instagram or LinkedIn carousel for a client or page, with facts from Central Brain only. Use for carousels, slides or turning a reel into a post."
---

# Turning a reel into a carousel

## Steps

1. **The source.** For a reel: `reel` with the link (or `read_reel` if new, about 45 seconds), and `library` view `reel` for its transcript and on-screen text. For a topic, skip this step.
2. **The voice and the facts.**
   - A client: `client` view `facts` with the topic as `query`, the `project` if any, `include_brand: true`, `include_principles: true` and the `platform`. Then `client` view `work`, `days: 60`, so nothing repeats.
   - A page: `pages` with the page (view `dna`).
3. **The spine.** One idea per slide: the hook slide, five to eight slides that each move the story, and a closing slide with the call to action. Keep the reel's mechanism; rewrite everything for the platform.
4. **The slides:** for each, the words on the slide (few: it must read in two seconds), and one line on what the visual is.
5. **The caption.** The detail goes here, not on the slides. Plain keywords, never hashtags. For a project post, its RERA number.
6. End with **Facts used**: each fact and the document it came from. Then **Missing**: anything the brief needed that the client brain does not have.

## Rules

- Every number, size, date, amenity and RERA number comes only from `client` view `facts`. Never guess.
- Follow the brand book's voice and never-say words.

## If `pages` is missing

The person has no access to Page DNA, or none to this page. Say so in one line: an owner can give it on God mode → People. Ask for a few of the page's own posts and follow their voice. Never write as if you had read the page's DNA.
