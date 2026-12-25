---
name: fixing-a-video
description: "Fixes a video from its review notes the house way: decode each note's intent, rebuild only what changed, prove every changed moment with stills. Use for review notes or changes."
---

# Fixing a video from its review notes

Notes are never applied literally. Each one is a symptom: find what the person meant, fix that, and prove it.

## If a tool is missing

- no `review_notes` → ask the person to paste the notes with their timecodes.
- no `review_upload_link` / `review_add` → give the new render's path and a list of what changed.
- no `craft` → ask the person to reconnect Central Brain; don't fix blind.

## Steps

1. **Read the notes.** `review_notes` with the review (default the latest version): each note's timecode, frame, pin or drawing, and who left it. `review_status` shows the versions.
2. **Read the rules that touch them.** `craft` with the video's `format`, and `craft` with the `step` each note is about (a caption note → captions, a cut while someone talks → voice and edit, "music doesn't make sense" → music). The recent feedback for the format often already holds the fix.
3. **Decode each note (the thinking layer).** For every note: the words, the intent behind them, the frames where the change lands, two or three treatments a premium editor would weigh, the one you pick and why, and a check that it doesn't undo an earlier decision in the film. Group notes that share a cause.
4. **Show the plan.** One line per note: timecode → intent → the fix. Wait for a yes unless the person asked you to go straight through.
5. **Remake only what changed.** On the person's own Claude, from the same script board (update the board with `script_board` when a line changes). Use the video's ref (the review's `job_ref`, from `review_status`) as `ref` on every paid call, so the fix's cost adds up on the same video. Re-fetch paid inputs only when the fix needs new ones (`voice` for a changed line, `google_images`, `clip_fetch`, `image_gen`, `video_gen`, `sfx`, `music`), and say the cost first. Above ₹300 a tool asks for a yes: get it from the person, then pass the price as `confirm_inr`.
6. **Proof stills of every changed moment.** Before the full render, a still (or a short strip) at each changed timecode, side by side with the old one, and the checks: safe area, loudness −14 LUFS / true peak ≤ −1, no freeze or glitch, length. Fix anything that fails before rendering.
7. **The new version, by yourself.** When the render is done, upload it without asking (unless the person said in this chat not to): `review_upload_link` with the review id (a new version of the same review), run the `curl`, then `review_add` with the same `job_ref` and a change list that answers each note by its timecode, the transcript, kit version and cost. Leave an AI note (`review_note`) on any moment you chose not to change, saying why.
8. **The lesson.** When the same kind of note keeps coming back, use the proposing-a-rule flow so the next video gets it right first time.
