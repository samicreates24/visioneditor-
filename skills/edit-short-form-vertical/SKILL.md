---
name: edit-short-form-vertical
description: >-
  Use when editing or creating organic TikTok, Instagram Reels, YouTube Shorts
  or other short vertical clips (15-70 s), including clips cut from longer
  videos and UGC-style product videos.
---
# Short-form vertical (TikTok, Reels, Shorts), organic

Run `edit-realism-native-feel` FIRST (the gate below is that skill's checklist). For AI clip-finding from long videos use the existing `viral-short-form-clipping` skill (OpusClip) and then finish here. For paid ads use `edit-premium-ads-and-teasers`; for talking-head sources `edit-podcast-and-talking-head`.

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

## Structure template (default 15-35 s; story clips 45-70 s)
| Time | Beat | Notes |
|---|---|---|
| 0.0-1.0 s | **Hook on frame 1** | Visible motion or a face plus a 3-7 word hook line in the first second; no logo, no "hey guys", no run-up |
| 1-3 s | Hook delivery / promise | The title's promise is delivered or teased; first visual change by 1-1.5 s |
| 3-20 s | One idea, 2-4 beats | Each beat advances one thing: claim, example, proof; B-roll/insert only where it explains |
| last 3-5 s | Payoff | Answer, result or punchline; end on motion/last word, hard cut |
| loop | Last frame flows into the first | TikTok/Shorts: loop-friendly; Reels: end on a share-worthy moment |
UGC/product demos: 15-25 s, hook 1 s, demo by 3 s, result, CTA text; 4-6 shots of 3-5 s in one real setting.

## Pacing and cut rhythm
- Talking-head sources: a visual change every 1-1.5 s (cut, punch-in 105-115%, insert); nothing static over 2 s; remove pauses >0.3 s and fillers. Hard floor: no run of cuts under 0.6 s.
- Product/UGC: average shot 2-4 s; cut on action; carry an object or direction across each cut.
- Energy curve: tight open, one breath on the key line, tighten before payoff. Beat-sync cuts only if music is the point and the mood fits.
- Inserts <=40% of runtime when the person is the brand.

## Hook patterns (first 1-3 s; pick one and keep the promise)
Story open ("I lost 10k in a week...") · number/list promise ("3 mistakes...") · bold claim · question · pattern interrupt (object reveal, before/after, mid-action open) · curiosity gap with a visible payoff later. Hook line on screen by 0.2 s and spoken by 1 s. Reference check: pull 3 niche examples with TubeAlfred (search + video research) and note hook type, first-second visual, cut rate.

## Captions, text and safe zones
- House caption (organic "casual"): Montserrat Black, ALL CAPS, 96 px on 1080x1920, white with one accent word (#FFD400) about 1 chunk in 3, 1-2 words per chunk, centre at 58-62% of height, pop 85>100% in 100 ms. Contrast: 8 px black outline + soft shadow; `--scrim` (soft gradient band, max ~45%) on bright shots. No hard boxes or bars before the words; a subtle rounded plate only if it appears with the words.
- Reading speed: 5-10 words per second max on screen; keep each chunk >=0.35 s.
| Platform (1080x1920) | Keep clear of text/faces/logos | Source |
|---|---|---|
| TikTok in-feed | top 240 px (12.5%), bottom 660 px (34.4%), sides 120 px (11.1%); right rail: nothing at x>780 below y=840 | TikTok safe-zone template (720x1280) x1.5 |
| Instagram/Facebook Reels, Stories | top 14% (269 px), bottom 35% (672 px), sides 6% (65 px); keep ~140 px on the right for icons | Meta Ads Guide |
| YouTube Shorts (and Shorts ads) | top 288 px (15%), bottom 672 px (35%), left 48, right 192 (18%) | Google universal video ad safe zones; organic has no official px, use the same |
| Meta feed 4:5 (1080x1350) | no official %; keep bottom ~10% and sides ~6% clear (house rule) | Meta says keep bottom/sides free |
| Safest union for any vertical | text block inside x 140..940, y 288..1248; caption centre ~58% height | house rule |
- Build: `toolkit/burn-captions-ass.sh in.mp4 caps.srt out.mp4 --platform tiktok|reels|shorts --upper [--scrim]` (SRT cues = 1-2 word chunks; chunk by word timestamps from the transcript).
- Hook text above the product/lid, never on a logo. Watermarks: no third-party logos (Reels penalises watermarked reposts).

## Audio
- Speech first. Loudness **-14 LUFS integrated, true peak <=-1 dBTP** for TikTok, Reels, Shorts (platforms publish no number; -14/-1 is the practitioner target and YouTube only turns loud files down, so do not go quieter than -14).
- Music: optional, low, mood-matched, **ducked 14-20 dB under speech** (`toolkit/duck-music-under-vo.sh`); prefer platform libraries (TikTok Commercial Music Library / Instagram licensed music for business) or royalty-free with a licence note; no unlicensed chart music in anything brand-owned. Trending sounds only on personal-account organic posts, never in ads.
- SFX: sparse, picture-matched, >=6 dB under voice; room tone under UGC.
- VO: <=2.5 words per second of clip, natural cadence (see realism skill).
- Measure: `toolkit/loudnorm-two-pass.sh in out -14 -1`, then re-check.

## Grading
Natural, slightly lifted blacks, no crushed teal-orange look; one grade across all shots (match skin tones on the vectorscope line); light grain only to unify. Phone UGC: leave exposure shifts and small focus hunts. Podcast clips may be punchier (+contrast, +sharpen). Use `phone-look-finish.sh` only for graded real footage; never as a seam-hider.

## Export specs (see `toolkit/export-presets.sh`)
| Target | Size / aspect | fps | Codec | Bitrate | Audio |
|---|---|---|---|---|---|
| TikTok | 1080x1920, 9:16 (min 540x960) | 30 (source fps if 24/25) | H.264 High, 4:2:0, MP4, faststart | CRF 18, max ~10 Mbps (TikTok floor 516 kbps; <=500 MB) | AAC 192k, 48 kHz |
| Reels | 1080x1920 (Meta recommends 1440x2560 if the master has the pixels) | 30 | H.264, fixed fps, square pixels | CRF 18, max 10 Mbps | AAC >=128k stereo |
| Shorts | 1080x1920; up to 3 min (verify, volatile) | 30 | H.264 High | CRF 17, ~10-12 Mbps | AAC 256k |
Clean master, no watermark; one export per platform; captions burned only if the platform's native captions are not used.

## Self-QA checklist (start with the gate)
- [ ] **Realism gate (edit-realism-native-feel) PASS** (stranger test with sound; one setting/style; no seams hidden by effects; no entry blur; crop <=1.3x).
- [ ] Hook visible by 0.2 s and delivered by 1-3 s; promise kept.
- [ ] No cut <0.6 s runs; avg >=1-1.5 s; no static hold >2 s; ends on motion/payoff.
- [ ] Captions legible on the brightest and darkest frame, inside the platform safe zone, no mid-word cuts.
- [ ] Loudness -14 LUFS / <=-1 dBTP; music ducked; no digital silence; sounds match objects.
- [ ] Frames at 0, 1, 3, mid, end reviewed (`qc-frames.sh`); logo/face intact.
- [ ] Rights logged; AI shots flagged; nothing published.

## Tool path (fastest, free first)
1. Long source > clip candidates: OpusClip via `viral-short-form-clipping` (new project only), or ffmpeg + a transcript.
2. Reframe 16:9 > 9:16: `toolkit/reframe-16x9-to-9x16.sh in out --x 0.5` or `--pan 0.3:0.7` (warns above 1.3x; 1080p landscape is 1.78x, prefer 4K or a native-vertical source).
3. Captions `burn-captions-ass.sh` (or `remotion-captions` once tested) > music duck > `loudnorm-two-pass.sh` > `export-presets.sh in out tiktok|reels|shorts` > `qc-frames.sh`.
4. Higgsfield or other paid generation only with credit approval and only for a physics shot (see realism skill).
5. Study: TubeAlfred (trending Shorts in the niche), public web; log hooks/formats into the study library, no posting.

## Process rules (every job)
1. **Brief first:** send ONE bundled question card (format, platform, length, tone, references, must-haves, deadline) and start only on the answers. Never ask piecemeal; never guess and burn tokens.
2. **Usage first:** check plan usage before heavy work. Skip optional/learning work at 25% or more of weekly usage; never push past 30%.
3. **Free tools first:** ffmpeg / Remotion in the toolkit, then OpusClip, then Higgsfield (credits ONLY with the user's explicit approval for that job, quote first). TubeAlfred for reference research.
4. **OpusClip:** create NEW projects/collections only. Never edit, rename or delete existing client items (brand kits, templates, recipes, projects).
5. **Never publish, schedule, post or upload without the user's explicit yes** for that file.
6. **Frame QC** with `toolkit/qc-frames.sh` at 0s, 1s, 3s, midpoint, end, and LOOK at them (text in safe zone, logo intact, same light/grade, nothing cut mid-word).
7. **Rights log:** note the licence for every clip, track, font and AI-generated shot; flag AI shots in the delivery note (platform AI labels are volatile; re-check).
8. **Deliver** with a one-paragraph note: what it is, the realism-gate result, flaws fixed, anything unresolved. If the gate fails, do NOT deliver as final: fix it, or report "not shippable" with options.
