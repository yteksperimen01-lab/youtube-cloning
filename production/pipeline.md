# Production Pipeline

End-to-end, script to publish. Target: **one short in 60–90 minutes** once the asset library
has built up. The first ten will take longer; that's the tax on building the doodle library and
the expression set.

---

## Stage 0 — Asset library (one time, before video 1)

Do all of this before producing a single short. Producing episode-by-episode without a library
is why most character channels die at video 12.

| Asset | Qty | Notes |
|---|---|---|
| Indigo master reference | 1 | The canonical face. Everything else is generated *from* this image. |
| Expression set | 6 | Per `brand/character-bible.md` — neutral, flat, brow, sidelong, lean, unimpressed |
| Talking-head base plates | 6 | One per expression, keyable background, mic in hand |
| Avatar | 1 | 800×800 |
| Banner | 1 | 2560×1440 |
| Doodle kit | ~15 | Generic reusable humans (see below) |
| Caption template | 1 | Editor preset, locked style |
| Lower-third / subscribe bumper | 1 | Acid Lime, 1s, used at most once per video |

**Generic doodle kit** — build these once, reuse forever:
standing person · sitting person · person pointing · crowd of 5 · scientist w/ clipboard ·
merchant/trader · sailor · soldier · king/authority figure · child · shopkeeper ·
person shrugging · person running · person eating · two people talking

Roughly 80% of scripts need only generic doodles. Only make a bespoke one when the script
genuinely requires it (a wombat, a specific machine).

---

## Stage 1 — Script (20 min)

1. Pick a fact. Write the **turn** first.
2. If there's no turn, kill it. Do not proceed out of sunk cost.
3. Fill the template from `format/script-template.md`.
4. Read it aloud at Indigo's pace. Time it. Over 58s → cut, don't speed up.
5. Run the kill list. Run the hook QA.
6. **Verify every factual claim against two independent sources.** One wrong video costs more
   credibility than ten right ones earn.

## Stage 2 — Voice (10 min)

1. Record or generate VO from the locked voice.
2. Direction: *dry, unhurried, falling intonation, unimpressed.*
3. Cut all breaths and dead air over 250ms. The format has no room to breathe — that's what
   makes it feel fast.
4. Do **not** compress into a monotone rush. Deadpan ≠ fast. Let the turn land with a beat of
   silence before it.
5. Export WAV. This is the timing spine — everything else cuts to the VO.

## Stage 3 — Host footage (15 min)

1. Choose one expression per beat from the approved set.
2. Generate/shoot the talking-head clip against a keyable background.
3. Key it. Check the hair edge — the blunt bob is the silhouette, a bad key destroys the most
   recognizable thing about her.
4. Position lower-center, ~35% of frame height. Never full-frame. Never centered vertically.

## Stage 4 — Plates (15 min)

1. Pull the plates listed in the script.
2. **Licensed stock or public domain only.** NASA, Wikimedia PD, and licensed stock libraries.
   No ripped clips, no other creators' footage, no Google Images.
3. Log every source in the video's source line (see checklist).
4. Ken Burns / slow push on stills — nothing static for more than 2s except the final frame.

## Stage 5 — Doodles (10 min)

1. Pull from the kit first. Only make new ones if unavoidable.
2. Style lock: thick black outline, flat fill (Bone or Concrete), simple oval eyes, no shading,
   no gradients, slightly wrong proportions.
3. Animate cheaply: 2–3 frame pop-in, tiny bob, hard cut out. **No smooth easing.** The
   cheapness is the joke — see the format teardown. Do not polish this.

## Stage 6 — Assembly (20 min)

Cut order, always:
1. Lay VO on the timeline.
2. Mark beat boundaries.
3. Drop plates against beats.
4. Layer host.
5. Layer doodles.
6. Layer captions last, one per beat.
7. Music bed at −24dB max. Barely audible. It's a floor, not a feature.
8. **Check frame 1** — plate + host + first caption must all be visible. No fade-in, no title
   card, no logo sting.

## Stage 7 — QA (10 min)

Run `production/publishing-checklist.md`. Do not skip it because you're in a hurry. The
checklist exists because every item on it has been someone's expensive mistake.

## Stage 8 — Publish

- Title = the hook line, sentence case, no brackets, no emoji
- Description = one-line restatement + sources
- Upload 9:16, ≥1080×1920, H.264
- Schedule to the slot in `content-system/30-60-90-plan.md`

---

## Tooling

The pipeline is tool-agnostic. Any stack that covers these five jobs works:

| Job | Requirement |
|---|---|
| Character stills | Consistent-character image generation, driven by the master reference |
| Lip-sync / talking head | Image-to-video with audio-driven mouth movement |
| Voice | One locked voice, TTS or human |
| Doodles | Any vector tool, or generation with a flat-outline style lock |
| Edit | Any NLE with keying, keyframes, and a caption preset |

The only hard requirement: **the character generator must accept a reference image**, not just
a text prompt. Text-only generation will drift her face within a dozen videos and the channel
loses its anchor.
