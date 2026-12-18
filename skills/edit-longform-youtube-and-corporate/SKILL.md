---
name: edit-longform-youtube-and-corporate
description: >-
  Use when editing long-form YouTube videos (5-60 min), corporate and explainer
  videos, training videos, interviews for brands or event highlight/recap videos
  in 16:9.
---
# Long-form YouTube, corporate, explainer and event highlight videos

Run `edit-realism-native-feel` FIRST. Talking-head craft: `edit-podcast-and-talking-head`. Short cutdowns: `edit-short-form-vertical`. Ads: `edit-premium-ads-and-teasers`.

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

(Long-form: one setting per sequence; B-roll must match the story and the look; the 4-6 shots rule is for product demos. Cuts: 10-15 s visual changes in the first 30 s are about visual variety, not shot count; individual shots still avoid <0.6 s runs.)

## Structure templates
**YouTube long-form (8-20 min)**
| Time | Beat |
|---|---|
| 0:00-0:30 | Value line + stakes, open mid-action (no channel intro, no greeting); on-screen text anchors the hook; pattern interrupt at 0:25-0:35 |
| 0:30-1:00 | Promise/roadmap in one line; optional preview of the payoff |
| 1:00-end-90 s | 3-8 segments; each raises a new question or stakes, mini-payoff each; alternate explanation, demo, interview, story; chapter title cards <=2 s |
| last 60-90 s | Payoff/verdict, one short wrap, one CTA/next video; end screen 10-20 s; end promptly |
**Corporate / explainer (60-120 s; 4-7 min for training)**: 0-20 s answer or stakes (talking head or strong visual, lower third with the question) > 20-50 s problem + surprising proof > 50 s-end-45 s 2-3 steps, a new visual every 15-20 s, each step with a reason and an example > last 30-45 s recap + one clear CTA > 5-30 s hand-off/end card. Words: 30 s = 55-75, 60 s = 120-150, 90 s = 175-220, 120 s = 235-300 (planning; do a timed read).
**Event highlight (60-180 s)**: 0-3 s the peak moment (crowd, applause, key speaker line) > 3-20 s arrival/atmosphere (wide, detail, people) > middle: 3-5 beats of programme highlights, speakers with 3-6 s soundbites + name lower thirds > last 10-15 s emotional payoff + date/sponsors/CTA. Always natural sound of the event under the music. Also cut a 15-30 s vertical version.

## Pacing and cut rhythm
Cut every 10-15 s early, relax to 20-40 s once trust is set (older audiences prefer calmer, 25+ at 20-40 s); vary angle/b-roll/zoom/graphics at each change; clarity beats cut density. Event/montage sections 1.5-3 s per shot. Use J/L cuts; match cuts for time jumps; graphics on screen >=2 s. Remove dead air, keep breaths. Chapters every 2-4 min of material.

## Hook patterns
Value line ("In 8 minutes you will..."), specific number/outcome, confession or stake, "most people get X wrong", cold open on the climax then rewind. Match the thumbnail/title promise within 10-15 s (clickbait that loses viewers is penalised). Corporate: the answer first, brand second (no logo animation intro).

## Captions, text, safe zones (16:9, 1920x1080)
- Title-safe 90% (96 px sides, 54 px top/bottom); action-safe 93%. Lower thirds: name + role, 5 s at first appearance, inside title-safe, Inter/Outfit-class sans, 44 px caps on an 80% plate that appears with the text. Subtitles/captions: <=2 lines, <=42 chars per line, 1-7 s; upload SRT for accessibility; open-burned only for social cutdowns (use vertical safe zones: Reels top 14%/bottom 35%/sides 6%, TikTok top 240/bottom 660/sides 120, Shorts top 288/bottom 672/right 192 on 1080x1920).
- Accessibility: caption contrast >=4.5:1 (WCAG); redact private info; screen recordings zoomed to readable size (>=1.2x on UI text).
- Contrast treatment: stroke/shadow or soft scrim; no hard boxes before text.

## Audio
- Dialogue/VO: **-14 LUFS integrated, <=-1 dBTP** for YouTube/web (YouTube only turns louder files down); **corporate for broadcast/TV/intranet policies: -23 LUFS EBU R128 (UK/EU) or -24 LKFS ATSC A/85 (US), true peak <=-1 / <=-2 dBTP, dialogue-gated**. Pick one target per deliverable and state it.
- Music: bed ducked 18-22 dB under speech, rises in transitions; licensed for the use (commercial licence for corporate/paid; log project ID); mood fits brand (calm corporate, not trailer drones). Event: keep real ambience; SFX sparse; no stock cheers over real crowds.
- VO: human recording preferred; script to length; room tone under cuts.
- Tools: `duck-music-under-vo.sh`, `loudnorm-two-pass.sh in out -14 -1` (or -23 -1).

## Grading
Correct on scopes first (log > transform, exposure on the waveform, white balance, skin on the vectorscope line), then one look per video. Corporate: neutral, clean, brand-colour accents only in graphics. Events: natural with slightly lifted shadows; match multi-camera. Keep skin natural. Consistent look across b-roll sources (one style per edit).

## Export specs (`toolkit/export-presets.sh`)
| Output | Size | fps | Codec | Bitrate | Audio |
|---|---|---|---|---|---|
| YouTube 1080p | 1920x1080 16:9 | source (24/25/30) | H.264 High, closed GOP fps/2, 2 B-frames, 4:2:0, MP4 faststart | 8 Mbps (12 Mbps at 48-60 fps) | AAC-LC 384k 48 kHz |
| YouTube 4K | 3840x2160 | source | H.264/HEVC | 35-45 Mbps (53-68 at 48-60 fps) | AAC 384k |
| Corporate web/intranet | 1920x1080 | 25/30 | H.264 | 5-8 Mbps | AAC 192-256k |
| Broadcast | 1920x1080 | 25 / 29.97 | ProRes 422 HQ | ~70 Mbps | PCM 24-bit; -23 / -24 |
| Social cutdown | see edit-short-form-vertical | | | | |
Deliver SRT, chapter list and thumbnail request (graphics are Maestro's job) with the file.

## Self-QA checklist
- [ ] **Realism gate PASS** (authentic setting, no AI-voice-over padding, b-roll consistent, no seams hidden by effects).
- [ ] First 30 s: value line, stakes, early visual change; promise matches the title.
- [ ] Every segment adds a question or mini-payoff; no section whose purpose is unclear; end promptly.
- [ ] Lower thirds/titles inside title-safe; subtitles accurate and readable; no mid-word cuts.
- [ ] Loudness target met and stated; music licensed, ducked, mood-matched; no clipped peaks.
- [ ] Frame QC at 0s, 1s, 3s, mid, end (`qc-frames.sh`) plus chapter starts; colour consistent across sources.
- [ ] Permissions/model releases for people on screen; rights log; nothing published.

## Tool path
ffmpeg (trim, concat, `export-presets.sh`, `loudnorm`, `duck`, `qc`), DaVinci Resolve free for grading if on the user's machine, whisper-style transcript for text-based editing. OpusClip (new project) to extract social cutdowns only. Higgsfield only with approval and for insert shots, never for the main story. TubeAlfred: retention/structure of top videos in the niche (intro length, segment count, cut rate).

## Process rules (every job)
1. **Brief first:** send ONE bundled question card (format, platform, length, tone, references, must-haves, deadline) and start only on the answers. Never ask piecemeal; never guess and burn tokens.
2. **Usage first:** check plan usage before heavy work. Skip optional/learning work at 25% or more of weekly usage; never push past 30%.
3. **Free tools first:** ffmpeg / Remotion in the toolkit, then OpusClip, then Higgsfield (credits ONLY with the user's explicit approval for that job, quote first). TubeAlfred for reference research.
4. **OpusClip:** create NEW projects/collections only. Never edit, rename or delete existing client items (brand kits, templates, recipes, projects).
5. **Never publish, schedule, post or upload without the user's explicit yes** for that file.
6. **Frame QC** with `toolkit/qc-frames.sh` at 0s, 1s, 3s, midpoint, end, and LOOK at them (text in safe zone, logo intact, same light/grade, nothing cut mid-word).
7. **Rights log:** note the licence for every clip, track, font and AI-generated shot; flag AI shots in the delivery note (platform AI labels are volatile; re-check).
8. **Deliver** with a one-paragraph note: what it is, the realism-gate result, flaws fixed, anything unresolved. If the gate fails, do NOT deliver as final: fix it, or report "not shippable" with options.
