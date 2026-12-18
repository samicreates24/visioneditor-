---
name: edit-premium-ads-and-teasers
description: >-
  Use when cutting paid or performance video ads, brand films, sizzle reels,
  product demos for ads or teasers for Meta, TikTok or YouTube in 9:16, 4:5 or
  16:9.
---
# Premium and performance ads, brand films, sizzle reels, teasers

Run `edit-realism-native-feel` FIRST: ads that look AI or catalogue-flat lose trust. Organic cuts: `edit-short-form-vertical`. Long brand films: `edit-longform-youtube-and-corporate`.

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

(Teasers and sizzle reels: average shot >=1-1.5 s, shortest shot 0.6 s; a "beat-cut montage" at 0.55 s was a rejected pattern. Rising energy comes from shot content and sound, not from staccato.)

## Structure templates
**Performance ad, main cut 21-34 s (TikTok, Reels, Shorts)**
| Time | Beat |
|---|---|
| 0-1 s | Hook: mid-action visual + 3-7 word headline on frame 1 (branding by 3 s, small) |
| 1-3 s | Problem/promise, first visual change by 1-1.5 s |
| 3-8 s | Demo: the product doing its one job (real footage, one setting) |
| 8-22 s | Proof: result, before/after, reviews, numbers (only substantiated claims), 2-4 benefit beats |
| last 3-4 s | CTA: spoken + on-screen, matching the platform button (Learn More / Shop Now / Get Quote / Book Now) |
Cutdown 9-15 s: same hook, one benefit, CTA. Make 3-5 hook variants per concept, then CTA tests; judge on cost per result, not CTR.
**Teaser / sizzle (15 s Meta teaser)**: 0-1.5 s strongest moving shot + hook text > 1.5-10 s proof montage (6-9 shots, 1-2 s each, varied lengths, one theme per shot) > 10-12.5 s one benefit line > 12.5-15 s CTA over live footage. Brand logo small from ~0.25 s. Sizzle reel (60-90 s): hook, 3 acts of proof, credits/CTA.
**Brand film (60-180 s):** cold open image, problem, journey, proof, resolution, logo; music-led, restraint.
**UGC-style product ad (15-25 s):** one home setting, 4-6 shots x 3-5 s, hands only if needed, real product sounds, human or natural VO, "Ad" label, CTA text.

## Pacing and cut rhythm
Quick but legible: average 1-2 s; fastest shot 0.6 s and only for 2-3 shots at a hit; hold 1-1.5 s under a label; breathe before the payoff; hard cuts on action/beat; transitions must reveal something new (no whooshes, zoom-into-self, flashes). Open on the single strongest moving shot, not a logo or establishing shot. Pick the music first, then cut to its bar structure, varying shot length. End on motion, not a static end card (animate the CTA in <=1.5 s, hold the last shot).

## Hook patterns
Bold claim + number ("3 reasons..."), pattern interrupt (object reveal, before/after, unexpected action), problem moment ("this keeps happening"), curiosity gap with visible payoff, social proof opener. Sound-off first: the hook must work as text + picture. Test at least 3 variants.

## Captions, text, safe zones
| Platform (1080x1920) | Keep clear of text/faces/logos | Source |
|---|---|---|
| TikTok in-feed | top 240 px (12.5%), bottom 660 px (34.4%), sides 120 px (11.1%); right rail: nothing at x>780 below y=840 | TikTok safe-zone template (720x1280) x1.5 |
| Instagram/Facebook Reels, Stories | top 14% (269 px), bottom 35% (672 px), sides 6% (65 px); keep ~140 px on the right for icons | Meta Ads Guide |
| YouTube Shorts (and Shorts ads) | top 288 px (15%), bottom 672 px (35%), left 48, right 192 (18%) | Google universal video ad safe zones; organic has no official px, use the same |
| Meta feed 4:5 (1080x1350) | no official %; keep bottom ~10% and sides ~6% clear (house rule) | Meta says keep bottom/sides free |
| Safest union for any vertical | text block inside x 140..940, y 288..1248; caption centre ~58% height | house rule |
- Ad overlay UI (CTA button, advertiser line) sits in the bottom band: keep all copy above it. 4:5 feed: no official %, keep ~10% bottom, ~6% sides clear. 16:9 YouTube in-stream: titles inside the central 90%.
- One idea per text card; labels 1-2 words held ~1 s; headline 88-96 px, high contrast (white + stroke/shadow or a soft scrim; dark text on a dark clip is a fail); nothing over the product or faces; required labels ("Ad", disclosure, price/claim footnotes) readable (>=36 px) and not hidden by the UI.
- Cinematic/authority look: Inter Black mixed case, white + one accent (#E3262B), soft shadow; serif title cards (Instrument Serif) 0.6-1 s. Brand fonts/colours come from the brief (do not invent).

## Audio
- Loudness **-14 LUFS, <=-1 dBTP** for Meta, TikTok, YouTube ads; **-23 LUFS (EBU R128, <=-1 dBTP)** for UK/EU broadcast ads; **-24 LKFS (ATSC A/85, <=-2 dBTP)** for US broadcast ads. Sound-off must still work.
- Music must be **licensed for commercial/advertising use** (Envato Elements/Epidemic-type licence registered per project, or platform commercial libraries; TikTok Commercial Music Library for TikTok ads). Log the licence/project ID. No instrumental "thriller" bed on a food ad: mood matches brand and content. Duck 14-20 dB under VO (`duck-music-under-vo.sh`).
- VO: human where possible, <=2.5 words/s, natural cadence; hero sounds on visible action; room tone.

## Grading
One look across all shots. Product colour true to the listing (compare to the real photo). Dark cinematic grade only for authority/brand films; product ads stay natural. Match every shot's contrast/sharpness; light grain only if sources differ.

## Export specs (`toolkit/export-presets.sh`)
| Placement | Size / aspect | fps | Codec | Bitrate | Audio | Other |
|---|---|---|---|---|---|---|
| TikTok in-feed (non-Spark) | 1080x1920, 9:16 (min 540x960; 1:1, 16:9 allowed) | 30 | H.264 MP4/MOV | >=516 kbps, use CRF 18 / <=10 Mbps | AAC 192k | <=500 MB, up to 10 min; rec 21-34 s |
| Reels/Stories (Meta) | 1080x1920 min, recommended 1440x2560 | 30 | H.264, fixed fps, square pixels, progressive | 8-12 Mbps | AAC stereo >=128k | <=4 GB; no edit lists |
| Meta feed 4:5 | 1080x1350, recommended 1440x1800 (`RES=1440x1800`) | 30 | H.264 | ~8 Mbps | AAC >=128k | <=4 GB |
| YouTube ads/Shorts ads | 1080x1920 or 1920x1080 | 24-30 | H.264 High | 8-12 Mbps | AAC 384k | closed GOP |
| Broadcast | 1920x1080 | 25 (UK) / 29.97 (US) | ProRes 422 HQ .mov | ~70 Mbps | PCM 24-bit 48k | -23 LUFS/-1 dBTP or -24 LKFS/-2 dBTP |
Deliver 9:16 first, then a **properly re-framed** 4:5 (re-crop per shot; never letterbox or pad landscape into portrait); portrait must be FULLY filled.

## Self-QA checklist
- [ ] **Realism gate PASS** (native resolution, crop <=1.3x, no entry blur, one footage style, matched sound, no staccato, motion ending).
- [ ] Hook working sound-off by 1 s; branding by 3 s; CTA matches the button and the landing page.
- [ ] All claims substantiated/compliant; "Ad"/disclosure present; no competitor logos; talent/music/footage permissions logged (e.g. confirm talent permission covers paid use).
- [ ] Text inside safe zones, high contrast, no hard boxes before text; UI-overlap checked in the platform preview.
- [ ] Loudness on target; music mood fits and is licensed for ads; ducking clean.
- [ ] Frames at 0s, 1s, 3s, mid, end reviewed; product colour/logo verified against the listing.
- [ ] 9:16 + 4:5 (+16:9 if asked) exported; nothing uploaded or published.

## Tool path
ffmpeg toolkit (reframe with pan, captions, duck, loudnorm, presets, qc) > Remotion captions (once tested) for animated CTA > OpusClip (new project: cinematic mode, CTA end card, 9-15 s cutdown via duplicate; never existing client items) > Higgsfield / premium AI only with credit approval, one test first, only where physics fails (steam, pours) and always from a real photo/footage start frame > TubeAlfred + Meta Ad Library (public) for reference ads (hook, pacing, CTA).
Research basis: production-house teaser guides (open on the strongest shot, rising energy, one benefit line, one CTA), Meta Ads Guide (safe zones, specs), TikTok Creative Codes (CTA cards).

## Process rules (every job)
1. **Brief first:** send ONE bundled question card (format, platform, length, tone, references, must-haves, deadline) and start only on the answers. Never ask piecemeal; never guess and burn tokens.
2. **Usage first:** check plan usage before heavy work. Skip optional/learning work at 25% or more of weekly usage; never push past 30%.
3. **Free tools first:** ffmpeg / Remotion in the toolkit, then OpusClip, then Higgsfield (credits ONLY with the user's explicit approval for that job, quote first). TubeAlfred for reference research.
4. **OpusClip:** create NEW projects/collections only. Never edit, rename or delete existing client items (brand kits, templates, recipes, projects).
5. **Never publish, schedule, post or upload without the user's explicit yes** for that file.
6. **Frame QC** with `toolkit/qc-frames.sh` at 0s, 1s, 3s, midpoint, end, and LOOK at them (text in safe zone, logo intact, same light/grade, nothing cut mid-word).
7. **Rights log:** note the licence for every clip, track, font and AI-generated shot; flag AI shots in the delivery note (platform AI labels are volatile; re-check).
8. **Deliver** with a one-paragraph note: what it is, the realism-gate result, flaws fixed, anything unresolved. If the gate fails, do NOT deliver as final: fix it, or report "not shippable" with options.
