---
name: making-a-video
description: "Makes a video the house way: live craft, the thinking layer, the script board, then LS Builder or your own Claude makes it, and it lands in Reviews. Use for any new video, film or batch."
---

# Making a video, the house way

The flow is always: **craft → script board → make it (send it to LS Builder, or make it on your own Claude) → Reviews → fix from the notes.** Central Brain gives you the live house craft, the script board, LS Builder's job queue, Reviews, and the paid tools (voice, photos, clips, transcripts) charged to the person's wallet. The house craft is the rulebook: follow it over your own habits.

The person sees two things arrive on their LS Builder home: the **script**, when you save it with `script_board`, and the **video**, when it lands in Reviews.

## If a tool is missing

These tools come from parts of LS Builder that may not be switched on for this person yet. When one isn't in your tool list, say which one in a line and carry on with the closest step by hand:
- no `craft` → ask the person to reconnect Central Brain (it holds the rules); never make a video without the rules.
- no `script_board` → write the script as `[HOOK] / [BEAT n · seconds · visual · on-screen text] / [CTA]` in the chat.
- no `builder_job_send` → make it on the person's own Claude (step 4b), or stop at the approved script.
- no `review_upload_link` / `review_add` / `review_notes` → give the render's path and ask the person to share it for review.
- no `voice`, `transcript`, `clip_fetch`, `google_images`, `image_gen`, `video_gen`, `sfx`, `music` → say what you would have fetched or made; never use another account or key.

## Steps

1. **Read the craft for the job.** `craft` with the `format` (e.g. `vibe-edit`). It returns HOUSE-RULES.md, RULES.md, TASTE.md, the format's FORMAT.md with its crafts, and recent feedback on that format, with how fresh the repo is. Anything under **Approved, not yet synced** is already a rule. For a step later on, `craft` with `step` (script, voice, visuals, captions, music, edit, qc) gives just those rules; `craft_search` finds one ("safe area", "room tone"). Unknown format: `craft` without one lists the formats.
2. **The thinking layer, before anything is made.**
   - **Intent:** what the client and the viewer should feel and do, in one line. Not the brief's words: what they mean.
   - **Look first:** the reference reels, the client's last approved videos, the footage you have (Library, `footage_search`). Note what wins.
   - **Treatments:** two or three ways a premium editor would make it, each in two lines, with what it costs and risks.
   - **Fit:** check each against the house rules, the format and the feedback log; drop the ones that break a rule.
   - **Director's note:** pick one, say why in three lines, and what would make you change course. Show the person this note and wait for a yes unless they asked you to go straight through.
3. **The visual script.** `script_board` with the hook (on frame 0, with the voice or action in the first frames), the beats (VO, on-screen text, visual, b-roll, music cue, seconds, energy, purpose), the CTA, target seconds and wpm. Fix every warning it gives. Share the link; the person approves the board.
4. **Make it, one of two ways.** Ask the person which, unless they said. For a, read "The job card" below first: the board's text only starts the card.
   - **a. Send it to LS Builder.** `builder_job_send` with the approved script as one job card (the board's "Copy as job card" text is the card). Voices come from the person as Name=voice_id pairs (`voice_list` shows the account's voices): never pick or invent one. Nothing is made until an approver says yes; tell the person the request id and that `builder_job_status` shows where it is. When the server finishes, the video lands in Reviews by itself: you don't upload it.
   - **b. Make it on your own Claude.** Build it here from the board. **First pick one ref for this video** (short, lower case, e.g. `brand-topic-01`), tell the person, and pass it as `ref` on every paid call for this video (and `client` when it is for one). A new cut is the same ref with `-v2`, `-v3`; a test is the ref with `-test`. That is how the person's LS Builder home adds up what the video cost; steps with no ref land in Experiments. Paid tools only as needed: `voice` (and `voice_timing` for word times), `transcript`, `clip_fetch` (YouTube slices), `google_images` (real photos), and for made media on ElevenLabs: `image_gen` (generated images; Codex still works too), `video_gen` (generated clips; it answers with a job, `media_status` picks it up a minute later), `sfx` (sound effects) and `music`. `image_gen`, `video_gen`, `sfx` and `music` take `fresh: true` for a new take instead of the last identical one. `voice` does not: change the words, the voice or a setting to get another take. `price` quotes first when a call is large, and always before `video_gen`. A call above ₹300 is not made at first: it answers `needs_confirmation` with the price. Ask the person, and only after their yes call again with `confirm_inr` set to that price. Respect the wallet: images, video and `watch` are off until an owner switches them on, and each day has its own limit (usually 20% of the month, back at midnight IST). When a tool says `wallet_empty`, `service_off` or `client_budget_empty`, stop that step and tell the person who can raise it (an owner, on God mode → Wallets). When it says `working` or `still_running`, the same request is already being made: wait and pick it up, don't ask for it another way. When it says a file was made but could not be saved, don't retry straight away: it would be paid for again. Never top up or route around any of this.
5. **One sample before volume.** The first video must pass review before the rest are made. Never make a batch on an unapproved sample, and never loosen a rule to get it through.
6. **Check before review** (4b). Stills of the hook, every caption and every key moment: captions and key info inside the safe area (x 70–1010, y 250–1480), loudness −14 LUFS with true peak ≤ −1, no freeze or glitch, length right.
7. **Into Reviews, by yourself** (4b). As soon as a render is finished, upload it without asking: `review_upload_link` → run the `curl` (and `cover_curl`) → `review_add` with `job_ref` = the video's ref, the title, the client and page when known, the transcript words, the kit version and the cost. Tests and drafts you keep go up too, titled "Draft: …" or "Experiment: …". Skip it only when the person said in this chat not to upload. Only the person and the people who look after LS Builder see it. (4a needs nothing here: it arrives on its own.)
8. **Read the notes.** `review_notes` once people have watched it; to fix them, use the fixing-a-video flow.
9. **Keep the lesson.** If this job taught something every video should follow, use the proposing-a-rule flow. Don't edit the rules yourself.

## The job card (step 4a)

1. `builder_info` with view `cards`: the engines, what each card needs, and a filled example.
2. Pick the engine with the person: `exam-pages` (short exam-page videos), `pilot` (one new vertical format) or `yt4k` (a long 16:9 YouTube explainer). A one-off film has no engine: arrange it with an owner, or use 4b.
3. Start from the board's "Copy as job card" text. Add the id in the engine's pattern (`T` and 3 or 4 digits for `pilot`, `Y` and 3 digits for `yt4k`; `exam-pages` makes its own from page and nn) and every required key. `pilot` and `yt4k` need `frame`: an https link that opens a mock-up image itself, with no sign-in. Ask the person for what the board does not say; don't guess ids, limits or a frame.
4. `builder_job_send`. If it lists problems, nothing was saved: fix them all, then send again. Pass on any `warning` it returns, such as nobody being set to approve.
5. If a request fails or is rejected, `builder_job_status` with its id gives `what_to_change` and `send_again`, the whole request to correct and send.

## Rules that always apply

- The craft is read fresh for each job; never from memory of an earlier chat.
- Every visual matches the words over it; dialogue is never cut mid-thought; the song plays as a song.
- Say what each paid step costs before you run it when it's more than a few rupees.
- One ref per video, on every paid call; the finished render goes to Reviews by itself unless the person says not to.
- Something made for no video yet (a test, a look): give it its own ref. If it later becomes part of a video, `work_link` files it there (`work_items` lists what is loose).
