# Central Brain for Claude

The connector (`https://brain.littlestorieshq.in/api/mcp`) gives Claude the brain's data. These twenty skills teach Claude the team's workflows, so it reaches for the right tools in the right order:

| Skill | Use it for |
| --- | --- |
| finding-ideas | Ideas for a page from team saves, trends and the formats that win in its niche; which format; what to jump on this week |
| building-hook-banks | Twenty hooks for a topic or page from breakout reels, in the page's voice |
| writing-reel-scripts | Scripts, hooks and captions in a page's voice, from its Page DNA; checking a script against the DNA |
| writing-client-posts | Studio clients: posts, carousels and captions with every fact and RERA number from the client brain; fact checks |
| turning-reels-into-carousels | A reel or topic as an Instagram or LinkedIn carousel, facts from the client brain only |
| localising-reels | A winning reel remade for a language page, in Roman letters, mechanism kept |
| briefing-a-shoot | A reference reel as a reference pack, a shot list and an edit brief |
| studying-reels | Any reel link: why it works, its transcript (Gemini reads new ones), remixes; finding reels; what's hot |
| analysing-creator-profiles | Any creator's handle: the profile analysed (Radar adds new ones), what our pages should borrow |
| mapping-a-niche | A niche's leaders, winning formats and hooks, and its gaps; a client pitch outline |
| seeding-a-new-page | A starting DNA for a new page from what wins in its niche |
| digesting-saves | What the team saved this week or month; one teammate's taste |
| briefing-my-work | Brief me, what's late, plan my week, who is free |
| planning-content | A week or month of posts for a page or client |
| reviewing-the-content-mix | A month of a page or client against its DNA and its niche: do more, do less, try |
| reporting-to-clients | Monthly or campaign reports |
| answering-brand-dms | The Sales Inbox: who is waiting, drafting replies to brand DMs, the deals pipeline, logging a call |
| making-a-video | A new video, film or batch the house way: live craft, the thinking layer, script board, then LS Builder or your own Claude makes it, into Reviews |
| fixing-a-video | Review notes into a new version, every changed moment proved with stills |
| proposing-a-rule | A lesson into a proposed rule for the craft approver, with evidence (nothing goes live until they approve) |

## Install

**Teammates, one line (Claude Code).** In a terminal: `claude plugin marketplace add mohitranjan29/little-stories-plugins && claude plugin install central-brain@little-stories && claude mcp add --transport http central-brain https://brain.littlestorieshq.in/api/mcp`, then `/mcp` in Claude Code to sign in to Central Brain (skip the last part if the connector is already added). Then, once: `/plugin` → Marketplaces → little-stories → turn on auto-update, so changes reach you by themselves (it is off by default for GitHub marketplaces). The skills, the slash commands (`/make_video`, `/fix_video`, `/propose_rule`) and the live house craft come with it, on your own Claude plan. No GitHub access to the craft repo is needed: the craft arrives through the connector, always current.

**claude.ai, Claude Desktop and the phone (Team plan).** An owner adds it once for everyone: Organization settings → Plugins & skills → Add → Sync from GitHub (this repository) or Upload (the zip from brain.littlestorieshq.in/api/mcp/skills/central-brain.zip). Set it to "Installed by default". The connector itself is added under Organization settings → Connectors; each person then connects it once and signs in.

**Just for yourself.** Customize → Plugins → Add → Upload the plugin zip. Or upload single skills under Customize → Skills (each at brain.littlestorieshq.in/api/mcp/skills/<skill-name>.zip).

**Claude Code.** Signed in with your claude.ai account, the org's plugins arrive by themselves. Otherwise:

```
/plugin marketplace add mohitranjan29/little-stories-plugins
/plugin install central-brain@little-stories
```

`little-stories-plugins` is a public copy of `plugins/` and `.claude-plugin/` from this private repository, so teammates need no GitHub access. `.github/workflows/sync-public-plugins.yml` copies them on every push to main that touches them (`scripts/sync-public-plugins.sh`; the deploy key is the `PLUGINS_DEPLOY_KEY` secret). Never edit the copy: changes are made here.

## Changing a skill

Edit the SKILL.md here and bump `version` in `.claude-plugin/plugin.json` (and in the marketplace entry at the repository root). The public copy drops the version, so Claude Code there treats every copied change as an update; the bump still matters for the zip and for anyone on the org sync. Everything in this folder is public once merged: no keys, client facts or client names. Keep each description under 200 characters with the words people actually say in it. Tool names in the skills are the connector's (`pages`, `client`, `reel`, `read_reel`, `profile`, `add_profile`, `reels`, `trends`, `my_work`, `tasks`, `projects`, `calendar`, `team`, `analytics`, `ops`, `search`, `home`, `sales`, `sales_update`, and for videos `craft`, `craft_search`, `craft_propose`, `craft_proposals`, `script_board`, `builder_job_send`, `builder_job_status`, `review_upload_link`, `review_add`, `review_notes`, `review_status`, `work_items`, `work_link`, `voice`, `transcript`, `clip_fetch`, `google_images`, `reddit`, `image_gen`, `video_gen`, `media_status`, `sfx`, `music`): rename one and the skills must change with it.
