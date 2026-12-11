---
name: short-video-editing-guide
description: >-
  Edit 30–45-second sales videos for TikTok Shop, Reels, and Shorts directly in a
  pre-populated CapCut PC draft via Antigravity. Use when cutting footage to a
  script image, grading S-Log3, extracting keyword overlays, tightening pacing,
  mixing audio, or reviewing TikTok Shop claims.
---

# Short Video Editing Guide

Edit a 30–45-second vertical video on a 1080 × 1920 (9:16) canvas. Keep each clip focused on one buying question. Work in the user-prepared CapCut PC draft containing raw A-roll, B-roll, audio, and a script image.

## Prepare the draft and read the script

1. Locate the target draft under one of the typical CapCut project roots.
   - Windows: `C:\Users\<User>\AppData\Local\CapCut\User Data\Projects\com.lveditor.draft\`
   - macOS: `~/Movies/CapCut/User Data/Projects/com.lveditor.draft/`
2. Remind the user to close the project in CapCut PC to prevent overwrite conflicts. Confirm the draft is closed before writing. Back up `draft_content.json` as `draft_content.json.bak` before editing. Preserve absolute media paths to avoid Media Offline errors.
3. Inventory the preloaded A-roll, B-roll, picture-in-picture (PIP) images, background music (BGM), and sound effects (SFX). Locate the script image.
4. Extract all text and notes with Vision or OCR. Identify the core buying question, voiceover, shot notes, format (Talking-Head, Demo B-roll, or Livestream clip), and product limits. Mark missing limits, claim proof, and promotional terms as `[Needs Confirmation]`. Use only supplied or verified facts.

## Match the source colors

1. Inspect each video with `ffprobe` for color-space and transfer metadata. Review representative frames for the low contrast and low saturation typical of log footage. Use camera or source information to resolve ambiguous profiles.
2. For confirmed S-Log3 footage, use an S-Log3-to-Rec.709 LUT when available. Otherwise, use CapCut Color Adjustments to match the Rec.709 A-roll and B-roll. Adjust contrast, saturation, exposure, highlights, and shadows while keeping skin tones natural.
3. For Rec.709 footage, retain the source grade or make minor exposure and white-balance adjustments to match adjoining shots.

## Cut the timeline and choose keywords

Transcribe the A-roll with timestamps, for example using Whisper and SRT. Align it to the script, remove retakes, long pauses, and filler words, and preserve natural delivery. Select high-impact keyword phrases of two to five words from the script. Sync each highlight to the corresponding spoken words.

| Time | Edit |
| --- | --- |
| 0–3 s | Open directly on the buying question, pain point, relatable situation, or visual hook. Show the hook keyword. |
| 3–10 s | Explain why the question matters. Use tight cuts and add a PIP illustration where it helps. |
| 10–15 s | Bring the product into frame or cut to B-roll with readable packaging. Highlight the product line. |
| 15–29 s | Intercut close-ups of pumping, squeezing, texture, or application. Hold each shot long enough to see the detail. Return to A-roll for benefits and limits. Highlight two or three core benefits, texture, or differentiators across the 10–29 s product segment. |
| 25–35 s | Highlight key usage limits beside the related benefit and sync text to the soft CTA. |
| 29–35 s | Restate the product name or key difference and give a soft CTA. Include prices or promos only when confirmed. |

Use the timeline as a 35-second baseline. Adjust the demo and CTA to fit 30–45 seconds and keep the clip focused on the same buying question.

## Style the video, text, and audio

- **Transitions and keyframes.** Choose from hard cuts, zoom keyframes, or any suitable CapCut transition. Cut on idea shifts or visual detail cues. Match transition intensity to the product and pacing.
- **Text animation.** Choose any suitable CapCut in, out, or loop animation that matches vocal emphasis and the clip's style.
- **Typography.** Use Inter Bold, ExtraBold, or Black for hooks, keywords, and captions. For beauty or body care, an optional script font can suit an outdoor or youthful look, and an italic serif can suit a warm indoor look. Use Inter throughout for oral, herbal, or functional products and livestream clips.
- **Color.** Sample an accent from the product packaging. Use a rounded box or thick stroke in bright scenes, or white and yellow with a soft shadow in dark or warm scenes.
- **Placement and size.** Use empty space in the 9:16 safe zone, clear of TikTok's bottom captions and cart and its right-side controls. Keep the speaker's face and the product unobstructed. If no empty space exists, allow only a tiny edge overlap that preserves the speaker's identity and expression and leaves product details readable. Keep `font_size` and scale compact and avoid simultaneous duplicate text.
- **Voice.** Start with the clip gain at 0 dB. Use noise reduction or loudness normalization as needed for clear, consistent speech. Check livestream vocal clarity and peaks before boosting gain, and keep peaks below clipping.
- **SFX.** Add subtle accents for keyword pops, product reveals, transitions, and foley such as opening a cap or pressing a pump. Keep effects below the voice.
- **BGM.** Use a light, upbeat instrumental without vocals. Set it about 20–25 dB below the voice.

## Review TikTok Shop claims

Audit speech, on-screen text, and visuals together for TikTok Shop Health & Beauty compliance.

- Show real close-up footage for texture and usage.
- Attribute post-use impressions to the person who tested the product and present them as personal impressions.
- Match improvement claims such as dandruff, hair loss, acne, or whitening to verified product documentation. Check that any before-and-after visuals show clear timeframes and use equivalent lighting and conditions.
- State usage limits next to the related benefit. Flag missing evidence or conditions as `[Needs Confirmation]`. Use ordinary spelling for claims and never mask or censor words to bypass platform rules.

## Report the edit

After writing `draft_content.json`, report the S-Log3 files identified and the corrections applied, the keywords used, the timeline summary, and any `[Needs Confirmation]` items. Remind the user to reopen the project in CapCut PC and visually verify text placement and color before exporting.
