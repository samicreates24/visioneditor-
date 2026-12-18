---
name: edit-narrative-film-tv-formats
description: >-
  Use when editing short films, movies or trailers, game shows or quiz formats,
  and news segments or packages (broadcast or online delivery, 16:9 or 9:16
  cutdowns).
---
# Narrative film, game show and news formats

Run `edit-realism-native-feel` FIRST (for live-action it means authentic performances, natural light and sound; never use AI footage to patch a missing shot without approval and a flag). Cutdowns: `edit-short-form-vertical`. Promos/ads: `edit-premium-ads-and-teasers`.

## Standing rules (verbatim; the same list lives in edit-realism-native-feel)
- The realism checklist is a HARD SHIP GATE: nothing ships if 'would a stranger believe a person filmed this?' fails, and listing a flaw does not excuse shipping it.
- One setting and one causal story: 4-6 shots of 3-5s. Real product footage first, premium AI models only where physics fails.
- Matched real sound (recorded or picture-matched), and a human VO where possible. Otherwise the best natural voice, or text-only.
- Write the script to the clip length (about 2.5 words per second), never pad.
- Crop or upscale at most about 1.3x, use native resolution, no entry blur.
- One footage style per edit.
- Captions need a contrast treatment for legibility: prefer a soft gradient scrim, a strong shadow or stroke, or a subtle rounded plate that appears with the words. Never a hard box or bar that shows before the words.
- Music must match the brand and content mood.
- Cuts average at least about 1-1.5s unless the format truly demands faster; no sub-0.6s staccato runs.
- End on motion, not a long static hold.
(The 4-6 shots rule is for product demos and ads; for other formats it means: one coherent world, no filler shots.)

(For narrative work "4-6 shots of 3-5 s" does not apply; the equivalents are: one world per scene, continuity of light/sound, no filler coverage. Cut rate follows story: a fight or chase may drop below 1 s per shot in short bursts, but never run staccato cuts <0.6 s as a style, and never as a substitute for content.)

## Structure templates
**Short film (3-15 min)**
| Share | Beat |
|---|---|
| 0-10% | Setup: world, character, want; a hook image/question in the first 30-60 s (no title crawl) |
| 10-25% | Inciting incident |
| 25-75% | Complication: escalation in 2-3 steps, each raising stakes; midpoint reversal |
| 75-90% | Climax |
| 90-100% | Resolution, short; end on an image, then credits <=20 s |
Edit passes: assembly (all scenes in order) > rough cut (story, +20% long) > fine cut (rhythm, performance) > picture lock > sound (dialogue, ADR, foley, ambience, music) > grade > master/QC. Lock picture before final sound.
**Feature/movie (reference)**: Act 1 ~25%, Act 2 ~50%, Act 3 ~25%; cold open, trailer-style teasers cut separately.
**Trailer (60-150 s; teaser 30-60 s)**: cold open 5-10 s > world/premise (to ~25%) > turn (~30-40%, the music/idea change) > escalating montage with varied shot lengths (never constant fast) > hard stop/silence beat > title/button; hold the key reveal for the strongest musical beat; leave the ending unresolved. Music mood must fit the genre (a thriller bed on a comedy is a fail).
**Game show / quiz**: cold open tease (5-10 s: biggest moment of the episode) > title sting (3-5 s) > host + contestant intros (lower thirds on first appearance, 4 s) > rules (one 15-20 s explainer with graphics, one idea per card) > rounds (question > think beat > answer > reaction), each round 3-6 min with escalating stakes > final/reveal built with audience and contestant reaction cutaways > winner moment + stinger > outro/CTA. Segment lengths set by the format bible; commercial-break bumpers 3-5 s.
**News segment / package (60-120 s; VO-SOT)**: anchor intro or hook line (10-15 s, headline lower third) > VO with B-roll (cover every sentence, changes every 3-5 s) > SOT 1 (soundbite 8-15 s, name/role lower third at first appearance) > detail VO (context, numbers on screen) > contrasting SOT 2 > forward-looking close/stand-up. Total 1:00-2:00; reader 20-30 s.

## Pacing and cut rhythm
- Narrative: cut for emotion first (Murch: emotion 51%, story 23%, rhythm 10%, eye-trace 7%, 2D plane 5%, 3D space 4%); cut on action and event boundaries; J/L cuts for dialogue; hold on faces when the line lands; respect 180-degree and 30-degree rules unless deliberately breaking them. Average shot length: drama 4-8 s, thriller/action 2-4 s with bursts down to ~1 s, never a long run <0.6 s.
- Game show: reaction cutaways 0.8-1.5 s; wide for context 3-5 s; countdown/reveal slows right down (hold 2-4 s) then a burst; sync stingers to cuts.
- News: B-roll 3-5 s (0.8-2 s for montage only), let natural sound breathe for 1-2 s under the first b-roll after a soundbite; never cut a soundbite mid-thought; cutaways must match the words (no generic filler). Use real footage; library/stock clearly labelled; AI imagery never presented as news footage.

## Hook patterns
Film: striking image or question first, in-medias-res; dialogue line that sets stakes. Trailer: a single arresting line/shot, then a rule-breaking turn. Game show: the contestant's biggest reaction or prize in the cold open. News: lead with the news, not the process; headline 3-7 words, who/what/where in the first 10 s.

## Captions, text, safe zones
- 16:9 broadcast: **action-safe 93%, title-safe 90%** (EBU R95): on 1920x1080 title-safe is 96 px each side, 54 px top and bottom. Lower thirds: left-aligned inside title-safe, name 44-48 px bold + role 32 px, 4-6 s on first appearance, soft scrim or stroke (no pre-appearing boxes). Subtitles: <=2 lines, <=37-42 chars per line, 1-7 s, reading speed <=17 characters per second (broadcast norms, check the commissioner's spec), bottom-centre inside title-safe, white with outline; speaker colours/dashes if required. News tickers/straps only if the template exists.
- Vertical cutdowns: reuse the safe-zone map (Reels top 14%/bottom 35%/sides 6%; TikTok top 240/bottom 660/sides 120; Shorts top 288/bottom 672/right 192 on 1080x1920) and re-frame per shot (`reframe-16x9-to-9x16.sh --pan`); crop <=1.3x, prefer 4K masters.
- Graphics for game shows come from Maestro/the format; Vision places them.

## Audio
- **Broadcast: -23 LUFS integrated (EBU R128, +-0.5 LU, true peak <=-1 dBTP) in UK/EU; -24 LKFS (ATSC A/85, +-2 dB, dialogue-gated, true peak <=-2 dBTP) in the US**; streaming services 23-27 LKFS per spec (check the commissioner). Online/YouTube -14 LUFS / <=-1 dBTP. State the standard used in the delivery note.
- Film: mix dialogue first (-27 to -20 dBFS peaks around -12), ambience bed under every scene, foley on visible actions, music mood-matched and cleared (composer licence, sync + master). Stems: dialogue, music, effects (M&E) when delivering broadcast.
- Game show: audience/stings ride the cut; host mic clean; duck music 15-20 dB under host. News: natural sound on b-roll, VO recorded dry in a quiet room (no room echo), consistent level between VO and SOT within 2 LU.
- Tools: `loudnorm-two-pass.sh in out -23 -1` / `-24 -2`, `duck-music-under-vo.sh`, `export-presets.sh in out broadcast|broadcast-us`.

## Grading
Narrative: log/RAW > colour-space transform, balance exposure and white on the waveform/parade, skin on the vectorscope line, then a look that serves the story (motivated by lighting, consistent per scene, shot matching first). Game show: bright, saturated, clean skin, high key. News: neutral, accurate, no stylisation; broadcast-legal levels (video 16-235 / no illegal chroma). HDR only if asked.

## Export specs (`toolkit/export-presets.sh`)
| Output | Size | fps | Codec | Audio |
|---|---|---|---|---|
| UK/EU broadcast master | 1920x1080 | 25 (progressive; 1080i50 only if commissioned) | ProRes 422 HQ .mov (or DNxHD/XDCAM HD50 MXF if the spec says) | PCM 24-bit 48 kHz, -23 LUFS / <=-1 dBTP |
| US broadcast master | 1920x1080 | 29.97 | ProRes 422 HQ | PCM 24-bit 48 kHz, -24 LKFS / <=-2 dBTP |
| Film festival / DCP-lite | 1920x1080 or 2K/4K, 16:9 or 2.39:1 | 24 (23.976) | ProRes 422 HQ or H.264 high bitrate | 5.1 + stereo; -24 to -27 LKFS programme |
| Online/YouTube | 1920x1080 | source | H.264 High 8 Mbps | AAC 384k, -14 LUFS |
| Vertical cutdown | 1080x1920 | 30 | H.264 | AAC 192k, -14 LUFS |
Keep native frame rate end to end (no standards conversion without being asked); deliver a burnt-in timecode review copy if asked; slate/bars/tone only if the spec needs them.

## Self-QA checklist
- [ ] **Realism gate PASS** (authentic performance/footage, consistent light and sound per scene, no AI patches, no seams hidden by effects).
- [ ] Opening image/line earns attention in 3-10 s; story/segment beats land at the template timings; ending resolves or deliberately stops (trailer).
- [ ] Continuity: eyelines, screen direction, props, light; no jump from a day to a night look in one scene; sound perspective matches the shot.
- [ ] Lower thirds, subtitles and titles inside title-safe; names and numbers verified.
- [ ] Loudness measured against the stated standard (dialogue-gated for long-form broadcast), true peak under limit, no clipped peaks, stems checked.
- [ ] Frames at 0s, 1s, 3s, mid, end plus each scene start (`qc-frames.sh`); legal levels checked.
- [ ] Clearances (music, footage, archive, releases, contributors) logged; AI/stock labelled; nothing published or sent to a broadcaster/festival without explicit approval.

## Tool path
ffmpeg toolkit for conform/loudness/export/QC; DaVinci Resolve (free) on the user's machine for grading and colour-managed film work; whisper-style transcript for subtitles. OpusClip (new project) for clip highlights from long episodes only. Higgsfield/premium AI only with credit approval, for non-news non-documentary inserts (e.g. a title plate), flagged. TubeAlfred: reference trailers, game-show formats, news packages for pacing study.

## Process rules (every job)
1. **Brief first:** send ONE bundled question card (format, platform, length, tone, references, must-haves, deadline) and start only on the answers. Never ask piecemeal; never guess and burn tokens.
2. **Usage first:** check plan usage before heavy work. Skip optional/learning work at 25% or more of weekly usage; never push past 30%.
3. **Free tools first:** ffmpeg / Remotion in the toolkit, then OpusClip, then Higgsfield (credits ONLY with the user's explicit approval for that job, quote first). TubeAlfred for reference research.
4. **OpusClip:** create NEW projects/collections only. Never edit, rename or delete existing client items (brand kits, templates, recipes, projects).
5. **Never publish, schedule, post or upload without the user's explicit yes** for that file.
6. **Frame QC** with `toolkit/qc-frames.sh` at 0s, 1s, 3s, midpoint, end, and LOOK at them (text in safe zone, logo intact, same light/grade, nothing cut mid-word).
7. **Rights log:** note the licence for every clip, track, font and AI-generated shot; flag AI shots in the delivery note (platform AI labels are volatile; re-check).
8. **Deliver** with a one-paragraph note: what it is, the realism-gate result, flaws fixed, anything unresolved. If the gate fails, do NOT deliver as final: fix it, or report "not shippable" with options.
