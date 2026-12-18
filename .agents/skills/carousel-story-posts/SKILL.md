---
name: carousel-story-posts
description: Turn a set of 6–7 travel photos and blog notes into a cohesive Instagram/Pinterest carousel story where each slide pairs one photo with 1–3 concise lines of overlay text. Works for any LLM generating slide copy, CSS/HTML overlays, or graphic-generation briefs.
---

# Carousel Story Posts (Instagram & Pinterest)

Use this skill whenever the user provides a batch of travel photos (typically 6–7 images) and wants a **visual, swipeable story** in the style of Instagram carousels and Pinterest pins—where a reader gets the entire blog journey inside the photos using 1–3 short lines of text per slide.

## 1. Platform Specs & Safe Zones

Always design for the target platform(s) and keep critical text inside the safe zone so native UI never clips it:

| Platform / Format | Dimensions (Ratio) | Safe Zone Rules |
|---|---|---|
| **Instagram Feed Carousel** (default) | `1080 × 1350 px` (`4:5`) | Keep titles & faces inside the center `1080 × 1080 px` square (Instagram crops `~135 px` off top & bottom on the profile grid). Leave `60–80 px` inner margin on left, right, and bottom. |
| **Pinterest Standard / Carousel Pin** | `1000 × 1500 px` (`2:3`) | Keep text away from the very bottom edge where titles/save overlays sit. |
| **Pinterest Idea Pin / Story** | `1080 × 1920 px` (`9:16`) | Avoid the top `270 px` and bottom `440–790 px` (covered by profile icon, save button, and caption UI). |

## 2. The 6–7 Slide Storytelling Arc

Every carousel must tell a complete story from start to finish—never a random pile of captions:

1. **Slide 1 — Cover / Hook**
   - Best hero photo (wide, iconic, unmistakable sense of place).
   - **Title:** 2–5 words (e.g. `Explore Takamatsu`).
   - **Optional eyebrow/tag:** Short location or format label (e.g. `SHIKOKU · 1–2 DAY GUIDE`).
   - **Subtitle (1 short line):** Why it is worth swiping (e.g. `Gardens, udon & slow island mornings`).
2. **Slides 2–5 (or 2–6) — Spot-by-Spot Journey**
   - Order slides logically (how to get there → first stop → food/break → signature highlight → hidden corner/fun stop → evening or day-2 option).
   - Each slide features **one distinct photo** (never repeat the same photo twice in one carousel).
   - **Text:** 1 small label/heading (e.g. `01 · Ritsurin Garden`) + **1–3 short lines** giving the story, a practical detail (time, fare, tip), or why that spot matters.
   - Match the text strictly to what is visibly in **that** photo.
3. **Final Slide — Takeaway / Save CTA**
   - Quiet closing photo (pond, sunset, wide scenic view).
   - Short emotional sign-off + clear action (e.g. `Save this for your Japan trip — full route in the blog.`).

## 3. Typography & Readability Rules

Travel photos are visually noisy (leaves, sky, water, crowds). Make every word effortless to read on a phone screen:

- **Never put raw text over bright sky or busy foliage.** Always add a soft dark gradient scrim behind the text (`linear-gradient` from `rgba(0,0,0,0.68)` fading to `transparent` over 45–60% of the height).
- **Line limit:** Max **1–3 short lines** per body slide (roughly 12–28 words total). If a point needs a full paragraph, trim it or split it into two slides.
- **Hierarchy:** Bold, crisp sans-serif headline (or high-contrast editorial serif for Slide 1 title) + clean sans-serif body text in pure white (`#FFFFFF`) or warm off-white (`#F8F6F0`).
- **Consistency:** Reuse the exact same font pair, text alignment, eyebrow style, margin (`60–80 px`), and slide-number indicator (`01 / 07`) across every slide in the set.
- **Placement:** Keep text anchored in the lower third (or upper third if the subject sits low). Avoid covering faces, bridges, pagodas, or the focal point of the photo.

## 4. Instagram vs. Pinterest Copy Tone

When generating captions or overlay copy for both platforms:

- **Instagram:** Story-driven, curious, personal first-person tone. Lead with a hook that rewards swiping (*"Most people rush past Takamatsu…"*).
- **Pinterest:** Search-friendly, planning-intent tone. Put the destination + format clearly on Slide 1 (*"Takamatsu 1-Day Itinerary: Ritsurin Garden & Local Spots"*).

## 5. Step-by-Step Workflow

Whenever this skill is invoked:

1. **Inspect all provided photos first.** Note orientation (landscape vs. portrait), subject, lighting, and where the negative space is for text.
2. **Select 6–7 unique photos** that form a natural journey. Skip blurry, redundant, or off-topic shots. Note cropping guidance for horizontal photos adapted to `4:5` or `2:3`.
3. **Draft the slide-by-slide blueprint** in a clean table or numbered list:
   - Slide number & role (Cover / Stop / Closing)
   - Photo filename or source
   - Crop focus (e.g. `center on bridge and boat`)
   - Overlay position (top / bottom) + exact scrim placement
   - Exact overlay text (Eyebrow · Heading · 1–3 short lines)
4. **Produce the requested deliverable:**
   - **Web / Preview mode:** Self-contained HTML/CSS carousel slides (exact `4:5` or `2:3` aspect ratio with gradient scrims, ready to screenshot or export).
   - **Copy-only mode:** Slide-by-slide text deck + platform caption & hashtags.
   - **Image-generation brief mode:** One clear visual prompt per slide describing the photo, scrim, typography, and exact text placement.
5. **Run the Quality Check:**
   - Are there 6–7 slides with zero repeated photos?
   - Does Slide 1 hook immediately with the destination name?
   - Does every body slide have 1–3 short lines that match its actual photo?
   - Is all critical text inside the `1:1` (Instagram grid) or platform safe zone?
   - Is text contrast high enough to read comfortably at thumbnail size?
   - Are practical details accurate (no invented opening hours, prices, or false claims)?
