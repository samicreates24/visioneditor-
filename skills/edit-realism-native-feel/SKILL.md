---
name: edit-realism-native-feel
description: >-
  Use FIRST on every video edit or generation job (any format, any platform) to
  apply the realism and native-feel standard and run the pass/fail ship gate
  before delivery.
---
# Edit realism and native feel (applied first, on every edit)

The owner's top complaint: videos look AI or fake. Realism beats everything else (cost, speed, polish, credit caps). This skill is the cross-cutting standard; the format skills (edit-short-form-vertical, edit-podcast-and-talking-head, edit-premium-ads-and-teasers, edit-longform-youtube-and-corporate, edit-narrative-film-tv-formats) add structure on top. For OpusClip clipping steps see the existing skill `viral-short-form-clipping`; do not duplicate it.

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

## Why edits failed (use as a defect map)
Scores for "feels real": product test v1 and v2 3/10, a production-house teaser 1/10.
1. **Optimised for the credit cap, not realism:** one 15 s gimbal-smooth AI clip, no human trace. Fix: real footage first; AI only where physics fails.
2. **Five unrelated sources mixed**, seams hidden by grain and a sine wobble. Fix: one setting, one story, max 2 alike sources; no fake wobble.
3. **Flat TTS, no real room, wrong SFX** (frying fish, extractor fan on a pizza oven). Fix: room tone plus picture-matched sounds; human VO or best natural voice or text-only.
4. **20 s of VO on a 15 s clip**, padded with a frozen end card. Fix: script to length at ~2.5 words/s.
5. **QC listed the flaws and then shipped anyway.** Fix: a listed flaw is a blocker, not a note.
6. **1.8-2.7x upscales plus a 5 px entry blur** made faces and hands read as AI; **0.55 s staccato cuts**, thriller music on food, unreadable dark low-contrast labels, a 3 s static end. Fix: native resolution, max ~1.3x, cuts >=0.6 s (avg 1-1.5 s), mood-matched music, high-contrast labels, end on motion.

## The pass/fail gate (run before every delivery; log "Realism gate: PASS, fixed: ...")
Full text with reasoning: `/workspace/editing-bot/realism/CHECKLIST.md`, `STUDY.md`, `POSTMORTEM-*.md`. Any FAIL in A, B, K = do not ship.
**A. Coherence (hard)**
- [ ] One place, one light direction, one time of day. No restaurant + studio + home mix.
- [ ] One story in causal order (prep > use > result). Nothing cooked before it goes in; nothing moves by itself.
- [ ] One footage style; max 2 sources, matched grade, sharpness, colour temperature.
- [ ] No catalogue or white-background still used as a shot (start frames only).
- [ ] Something carries across each cut (hand, direction, object) or it is a plain new angle on the same action.
**B. Uncanny (hard)**
- [ ] Watch once at phone size WITH sound as a stranger: would they believe a person filmed it? "Maybe not" = FAIL.
- [ ] Freeze 4 random frames: none looks like a render, stock ad or catalogue.
- [ ] Blind check: show another agent or person without saying how it was made; if the first word is "AI", FAIL.
**C. Camera and resolution**
- [ ] Phone-like framing, slightly off-centre; static or genuinely handheld footage. No gimbal-smooth slow push on every shot, no synthetic wobble.
- [ ] Native resolution; no crop/upscale beyond ~1.3x (1080p landscape cropped to 9:16 is 1.78x = FAIL; use a 4K source or another shot).
- [ ] No entry blur, flash or zoom-whoosh; a transition must reveal something new.
- [ ] Shots 3-5 s (product demos), never >6 s of AI footage; avg cut >=1-1.5 s; no run of cuts <0.6 s.
- [ ] Ends on motion or a real action, not a frozen frame or >1 s static card.
**D. Light and colour:** one visible source; believable mixed colour temperature; product colour matches the real listing; light consistent grain, no beauty gloss.
**E. Hands and motion:** five fingers, stable grip, one simple action per shot, no passing through objects; motion has weight (things settle).
**F. Product accuracy (hard for ads):** shape, colour, logo, ports match the listing; logo checked at start, mid, end; nothing contradicts the listing; no text over the product.
**G. Food and physics:** imperfect (crumbs, uneven toppings, stray cheese); steam appears and thins; cheese and liquids obey gravity; a little everyday mess.
**H. Sound:** room tone under everything (no digital silence); every product sound lands on its visible action; SFX at least 6 dB under voice; sounds match the object (no extractor fan on an oven).
**I. Voice and words:** varied cadence, breaths, contractions; not a recognisable default stock voice; script <= 2.5 words/s of clip length; no fake first-person claims; or text-only.
**J. Text:** hook in the first 1 s inside the safe zone; <= 5-10 words/s; high contrast with a soft scrim/stroke/shadow, no hard boxes before text; nothing over the product; required labels ("Ad", disclosures).
**K. Structure and compliance (hard):** hook by 1 s; length as briefed; AI shots flagged in the note; rights logged; nothing posted without the user's yes; music mood fits brand and content.
**Verdict rule:** >=2 FAILs outside A/B/K, or any FAIL inside them: fix and re-run. If you cannot fix it within the brief (e.g. only 1080p landscape stock is available for a 9:16 ad), report "not shippable as briefed" and offer options (different shot, 4:5 crop, ask the client for a phone clip). Never ship with "known flaws".

## Build recipes that read as real
- **Plan the world first:** one location, one light, one prop set, one camera behaviour (phone, hand-held or propped), 4-6 shots x 3-5 s for demos. Write a one-line causal story ("pour, stir, lift, taste"). If a shot does not advance it, cut it.
- **Source ladder (best to worst):** (1) the client's own phone footage; (2) real product footage you are licensed to use; (3) real stock, matched to ONE look; (4) premium AI video (Veo 3.x, Kling, Seedance) only for a physics shot you cannot get (steam, a pour, cheese pull), started from a real photo, <=5 s, approved credits. Never a single long AI clip.
- **Upscale budget:** crop factor = output height / source height of the crop window. <=1.0x ideal, <=1.3x OK. Under 1080p source, shoot/ask for 4K, switch to 4:5, or choose a wider shot.
- **Sound:** record or pick room tone (kitchen, office, street) for the whole timeline; place 1-3 hero sounds exactly on the visible action (check by scrubbing at 1/25 s); music optional, quiet, mood-matched (see format skills). Beware library SFX that name the wrong object.
- **Voice:** best option a human VO or the owner's own phone voice note. Otherwise the most natural free voice with natural pauses (write short lines with contractions, add ellipses/commas for breath); if it still sounds synthetic, go text-only with sound. Never pad: words = 2.5 x clip seconds at most.
- **Finish:** match all shots with one grade; add light grain only if sources differ; `toolkit/phone-look-finish.sh` (grain, mild sharpen, light vignette; sway is OFF by default and only subtle noise-based when a static shot needs life). Do NOT add sine-wave wobble, shake presets or blur-ins to hide seams; if seams show, the edit fails (A).
- **Captions/labels:** burn with `toolkit/burn-captions-ass.sh` (outline + shadow, `--scrim` for bright backgrounds). Check contrast on the lightest and darkest frame.
- **Ending:** cut on a motion beat (the lift, the bite, the closing door) with the CTA text overlaid; if a CTA card is needed, animate it (<=1.5 s) rather than hold a still.

## Self-QA sequence
1. Run `toolkit/qc-frames.sh out.mp4` (frames at 0, 1, 3, mid, end + contact sheet) and look at each.
2. Measure loudness (`ffmpeg -af ebur128=peak=true`) against the platform target; check the end 2 s for silence or a frozen frame (`ffmpeg -vf freezedetect`).
3. Run the gate above out loud, item by item, in the delivery note.
4. If anything FAILs: fix, re-export, re-run. Do not ship and annotate.

## Tool path
ffmpeg toolkit (`/workspace/vision-bot/toolkit/`: reframe, loudnorm, ducking, captions, phone-look, export presets, qc) > OpusClip (new projects only; see `viral-short-form-clipping`) > Higgsfield / other paid AI (credit approval each time, quote first; one test before a batch) > TubeAlfred for what real creators' videos in the niche look and sound like.

## Process rules (every job)
1. **Brief first:** send ONE bundled question card (format, platform, length, tone, references, must-haves, deadline) and start only on the answers. Never ask piecemeal; never guess and burn tokens.
2. **Usage first:** check plan usage before heavy work. Skip optional/learning work at 25% or more of weekly usage; never push past 30%.
3. **Free tools first:** ffmpeg / Remotion in the toolkit, then OpusClip, then Higgsfield (credits ONLY with the user's explicit approval for that job, quote first). TubeAlfred for reference research.
4. **OpusClip:** create NEW projects/collections only. Never edit, rename or delete existing client items (brand kits, templates, recipes, projects).
5. **Never publish, schedule, post or upload without the user's explicit yes** for that file.
6. **Frame QC** with `toolkit/qc-frames.sh` at 0s, 1s, 3s, midpoint, end, and LOOK at them (text in safe zone, logo intact, same light/grade, nothing cut mid-word).
7. **Rights log:** note the licence for every clip, track, font and AI-generated shot; flag AI shots in the delivery note (platform AI labels are volatile; re-check).
8. **Deliver** with a one-paragraph note: what it is, the realism-gate result, flaws fixed, anything unresolved. If the gate fails, do NOT deliver as final: fix it, or report "not shippable" with options.
