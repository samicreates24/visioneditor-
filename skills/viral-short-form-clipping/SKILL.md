---
name: Viral short-form clipping
description: >-
  Use when turning a long video into viral short-form clips (TikTok, Reels,
  Shorts) or ad cuts with OpusClip, including captions, music, voice-over and
  review before delivery.
---
# Viral short-form clipping (OpusClip + review layer)

## Ground rules
- Never edit, rename or delete anything that already exists in the OpusClip account (brand kits, caption templates, recipes, projects, collections). Existing items may belong to clients. Create new projects and collections only.
- Never publish or schedule a post without the user's explicit yes for that clip.
- Paid OpusClip jobs (AI video generation with opusclip_create_video_job, music, speech/voice-over, dub, reference analysis, thumbnails) use credits. Quote first and ask before using them unless the user has already approved them for this batch. AI clipping with opusclip_submit_project counts against the plan's API minutes quota, so check opusclip_get_usage before big batches.
- Read each OpusClip tool's schema with GetDynamicTools before the first call.
- Load the brand's style guide first (its path comes from your memory or the request). It sets length, hook rules, caption spec, pacing, ending and CTA. If there isn't one, use the defaults below.

## Defaults if no style guide
- Organic: 15–35s. The hook line comes in the first 1–3s with no run-up. One idea per clip, ending on the payoff with a hard cut. A visual change (cut, punch-in, insert) every 1–1.5s. Captions in heavy sans ALL CAPS, 1–2 words at a time, white with one accent keyword, outlined, in the lower-middle safe zone.
- Ad: 21–34s main cut plus a 9–15s cutdown with the same opening. Ends on a 2.5–3s call-to-action end card that matches the platform button.

## Steps
1. **Get the source.** Best: a public link that opusclip_submit_project accepts directly (YouTube, Google Drive, Vimeo, Dropbox, Loom, Riverside, Zoom, public S3 mp4, etc.). For a local file on the user's computer, CopyToBox it into /workspace/uploads, then upload it with opusclip_create_upload_link. Measure duration with ffprobe when you have the file. YouTube usually blocks downloads to the box, but OpusClip can still take the YouTube URL.
2. **Clip.** Submit with opusclip_submit_project in AI clipping mode (no skip flags), with clipDurationsSec set from the style guide (e.g. [[15,35],[45,70]] for organic). Pass no client brandTemplateId. Keep the project ID.
3. **Wait and collect.** Poll opusclip_list_clips sparingly until processing finishes. Pull the transcript (opusclip_get_transcript) and clip descriptions (opusclip_describe_clip).
4. **Re-rank against the style guide.** Score each clip on: hook strength in the first 3s (bold claim, number promise, story open, question, pattern interrupt), a single clear idea, payoff present, length in range, and brand safety. Keep the top 3–5. Write a one-line reason for each.
5. **Edit each keeper.**
   - Trim so it opens on the hook line (opusclip_edit_clip_timeline).
   - Apply the house caption style to the clip itself (opusclip_edit_clip_captions / opusclip_edit_clip_elements), never by changing a shared brand kit or template.
   - Rewrite the on-screen headline as a hook.
   - For ads, duplicate the clip (opusclip_duplicate_clip) and make the ad version: cinematic mode if the style guide says so, CTA end card, 9–15s cutdown.
6. **Quality check.** Export (opusclip_export_clip), download to /workspace, and grab frames at 0s, 1s, 3s and the midpoint with ffmpeg. Check that the captions are readable and inside the safe zone, the face is in frame, the hook is on screen in the first second, and nothing is cut mid-word.
7. **Deliver.** Send the user each clip (file or OpusClip link) with its hook, length and why it should perform, plus suggested post copy (opusclip_create_social_copy_job if approved). Offer scheduling, but schedule only on a yes.
8. **Learn.** Record the user's feedback (kept, rejected, why) and update the style guide rules so the next batch improves.
