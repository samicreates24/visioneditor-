---
name: edit-podcast-and-talking-head
description: >-
  Use when editing podcasts, interviews, highlight clips, webinars or any
  long-form talking-head video, whether the output is a full episode, a 15-70 s
  clip or a trailer.
---
# Podcast, interview and talking-head editing

Run `edit-realism-native-feel` FIRST. Clip-finding automation: existing skill `viral-short-form-clipping` (OpusClip, new projects only). Vertical finishing: `edit-short-form-vertical`. Ads from podcast footage: `edit-premium-ads-and-teasers`.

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

(For podcasts "one setting" = keep the real studio/room; inserts must be rights-cleared and stylistically consistent. Fast talking-head cut rates are allowed down to 0.8 s but never below 0.6 s runs.)

## Structure templates
**Full episode (YouTube 16:9, 30-120 min)**
| Time | Beat |
|---|---|
| 0:00-0:45 | Cold open: best 10-30 s quote or teaser montage (<=3 cuts), then a title sting <=3 s |
| 0:45-2:00 | Guest intro + stakes (lower third at first appearance, 5 s) |
| body | Topic chapters of 5-12 min; chapter marks in the description; a mini-payoff every 2-4 min |
| last 60-90 s | Wrap, one CTA, end screen 10-20 s |
**Highlight clip (9:16, 15-35 s; story clip 45-70 s)**
0-3 s: the punchline/claim as the first words (re-cut so the clip opens on it, not on set-up) > 3-25 s: one idea with context in one sentence > last beat: the payoff or reaction, hard cut or loop. One speaker's idea per clip; never start mid-sentence or end mid-word.
**Trailer/promo (30-60 s):** cold open line, 3-4 strongest moments, guest + title card, CTA.

## Pacing and cut rhythm
- Two-camera conversation: cut on speaker change and on emphasis; hold a wide for 4-8 s; reaction shot 0.8-1.5 s on punchlines. Jump-cut within the same shot only with a 105-115% punch-in alternation (A/B/A framing) so cuts do not look like glitches.
- Clip mode: visual change every 0.8-1.5 s (speaker, reaction, insert, punch-in); remove pauses >0.3 s and fillers; keep breaths at cut points so speech stays human.
- Long-form: a visual change every 10-15 s in the first 30 s, relaxing to 20-40 s once trust is set; retention dips in analytics mark cuts to make.
- Cut on action/word boundary; J- and L-cuts (audio leads or trails) hide the join; never cut inside a laugh.
- Inserts (B-roll, graphics) <=40% of a clip's runtime; only where something is named; licensed or owned.

## Hook patterns
Story open (first-person "so the day I..."), question, bold claim, number promise, tension ("everyone told me not to"). Headline text 3-7 words in the first second with one accent word. Never open with greetings or a logo. For episodes: cold open = the best quote, promise kept inside the first 5 min.

## Captions, text, safe zones
- Clips: house caption (Montserrat Black caps 96 px, white + one #FFD400 accent word, 8 px outline + soft shadow, 1-2 words, centre ~58-62% height); cinematic/authority mode: Inter Black mixed case, white + #E3262B accent, soft shadow, 2-4 words, lower-middle 60-66%.
- Keep face in the upper-middle third, clear of captions. Safe zones (1080x1920): TikTok top 240 / bottom 660 / sides 120; Reels top 14% / bottom 35% / sides 6%; Shorts top 288 / bottom 672 / right 192. Union: text inside x 140-940, y 288-1248.
- Episodes (16:9): lower thirds and titles inside 90% title-safe (5% margins = 96 px sides, 54 px top/bottom on 1920x1080); subtitles 2 lines max, 42 chars per line, 1-7 s each, white with outline; caption/transcript always accurate (proof-read names).
- Build: `toolkit/burn-captions-ass.sh` for clips; SRT upload (not burned) for long-form.
- Contrast: stroke/shadow or soft scrim; no hard boxes before the words. Redact private info (pixelate).

## Audio (the thing that makes podcasts feel real)
- Dialogue first: high-pass 80 Hz, gentle de-noise (`arnndn` or `afftdn`) only as needed, de-ess, compress 2-3:1, remove cross-talk by ducking the other mic -10 to -15 dB; keep room tone under cuts so silence is never digital.
- Loudness: **YouTube/social clips -14 LUFS, true peak <=-1 dBTP**; **audio-only podcast feeds -16 LUFS stereo (-19 mono), <=-1 dBTP** (Apple/Spotify-style practitioner guidance; re-check the host); **broadcast -23 LUFS EBU R128 (+-0.5 LU, <=-1 dBTP) or -24 LKFS ATSC A/85 (+-2 dB, <=-2 dBTP)**.
- Music: intro/outro sting only, or a bed ducked 18-22 dB under speech (`toolkit/duck-music-under-vo.sh in.mp4 bed.wav out.mp4 -18`); licensed for the channel; mood matched to the show.
- Measure with `toolkit/loudnorm-two-pass.sh in out -14 -1` (or -16, -23 as needed).

## Grading
Correct first (exposure, white balance on a grey/white reference, skin on the vectorscope line), then a light look. Match the two cameras (same white balance, contrast, sharpness) before any look. Clips: slightly punchier (+contrast, +sharpen). Keep background and skin natural; no heavy teal-orange.

## Export specs (`toolkit/export-presets.sh`)
| Output | Size | fps | Codec | Bitrate | Audio |
|---|---|---|---|---|---|
| YouTube episode | 1920x1080 (4K if shot in 4K) 16:9 | source (24/25/30/50/60) | H.264 High, closed GOP = fps/2, 2 B-frames, CABAC, 4:2:0 | 8 Mbps (<=30 fps) / 12 Mbps (>30 fps); 4K 35-45 Mbps | AAC-LC 384k stereo 48 kHz |
| Clip: TikTok/Reels/Shorts | 1080x1920 | 30 | H.264 High | CRF 17-18, <=10-12 Mbps | AAC 192-256k |
| Audio feed | n/a | n/a | MP3 128k mono/ 192k stereo or AAC 128k | n/a | -16 LUFS |
Chapters + SRT + thumbnail (via Maestro for graphics) delivered alongside; do not publish.

## Self-QA checklist
- [ ] **Realism gate PASS** (real room, real voices, no AI-voiced filler, inserts consistent, nothing looks composited).
- [ ] Clip opens on its hook, no cut-off first word, no mid-word end; context in <=1 sentence.
- [ ] Speakers readable at phone size; faces clear of captions; names spelled right.
- [ ] No cut run <0.6 s; avg 0.8-1.5 s (clips) / sensible for long-form; no dead air >0.3 s except intentional.
- [ ] Both mics balanced, no clipped peaks, loudness on target, room tone continuous.
- [ ] Frame QC at 0s, 1s, 3s, mid, end done (`qc-frames.sh`); lower thirds inside safe area.
- [ ] Rights for inserts/music logged; client permission for named guests in paid use; nothing published.

## Tool path
Free first: ffmpeg (`reframe-16x9-to-9x16.sh --pan` follows the active speaker; split-screen via `hstack/vstack`), whisper-style transcript for cuts/captions. OpusClip (new project: AI clipping + captions + reframe, then re-rank against this skill's hook rules; never touch existing client kits/templates). Higgsfield only with credit approval (e.g. a single physics-free B-roll). TubeAlfred: study top clips of the show's niche (hook, cut rate, caption style).

## Process rules (every job)
1. **Brief first:** send ONE bundled question card (format, platform, length, tone, references, must-haves, deadline) and start only on the answers. Never ask piecemeal; never guess and burn tokens.
2. **Usage first:** check plan usage before heavy work. Skip optional/learning work at 25% or more of weekly usage; never push past 30%.
3. **Free tools first:** ffmpeg / Remotion in the toolkit, then OpusClip, then Higgsfield (credits ONLY with the user's explicit approval for that job, quote first). TubeAlfred for reference research.
4. **OpusClip:** create NEW projects/collections only. Never edit, rename or delete existing client items (brand kits, templates, recipes, projects).
5. **Never publish, schedule, post or upload without the user's explicit yes** for that file.
6. **Frame QC** with `toolkit/qc-frames.sh` at 0s, 1s, 3s, midpoint, end, and LOOK at them (text in safe zone, logo intact, same light/grade, nothing cut mid-word).
7. **Rights log:** note the licence for every clip, track, font and AI-generated shot; flag AI shots in the delivery note (platform AI labels are volatile; re-check).
8. **Deliver** with a one-paragraph note: what it is, the realism-gate result, flaws fixed, anything unresolved. If the gate fails, do NOT deliver as final: fix it, or report "not shippable" with options.
