# Caption Style Spec

Locked editor preset. Build it once, save it, never restyle it per-video. Inconsistent
captions read as an inconsistent channel.

---

## Default caption

| Property | Value |
|---|---|
| Typeface | Montserrat ExtraBold |
| Case | ALL CAPS |
| Fill | `#FFFFFF` |
| Stroke | `#000000`, 10px at 1080×1920, outer, rounded joins |
| Shadow | `#000000`, 40% opacity, 0px x / 6px y, 8px blur |
| Tracking | +2 |
| Size | 96–120px (scale to fit width, never wrap past 2 lines) |
| Position | Top-center, 18% from top edge |
| Max width | 80% of frame width |
| Alignment | Center |

## Turn caption (once per video)

Identical to default, with:

| Property | Value |
|---|---|
| Fill | `#C8FF2E` (Acid Lime) |
| Scale | 110% of default |

**One per video. No exceptions.** If two captions are lime, neither means anything.

---

## Motion

- **In:** scale 92% → 100% over 3 frames. Hard, no easing.
- **Out:** hard cut. No fade.
- Caption swaps land **on the first stressed syllable** of its beat, not on the beat boundary.
  Landing it a few frames early is what makes the format feel snappy rather than laggy.

No typewriter effects. No word-by-word karaoke highlighting. No bouncing. Those read as
generic auto-caption tools and cheapen the frame.

---

## Content rules

1. One word. Two if the phrase is inseparable (`NOT ONCE`, `15 BILLION`).
2. Never the full VO line — captions are a metronome, not subtitles.
3. Never redundant with the plate. Shark on screen → caption is `OLDER`, not `SHARK`.
4. Numbers stay numerals: `243 DAYS`, not `TWO HUNDRED FORTY THREE DAYS`.
5. No punctuation except a necessary apostrophe. No periods, no exclamation marks.
6. The caption sequence read alone must still tell the story.

---

## Safe area

- Keep captions **out of the top 12%** — that's where the platform overlays the title and
  channel row on some surfaces.
- Keep everything meaningful **out of the bottom 22%** — description, handle, and action rail
  sit there.
- Effective safe band: **12%–78% of frame height.** Captions at 18%, host at 45%–78%.

---

## Accessibility

The one-word captions are a design device, **not** accessibility captions. Upload a real SRT
with the full VO transcript on every video. It costs two minutes, it's required for
comprehension with sound off, and the transcript feeds search indexing.
