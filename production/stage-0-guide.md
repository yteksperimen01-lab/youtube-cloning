# Stage 0 — Execution Guide

Copy-paste prompts and exact specs for every asset needed before video 1.
Work through this in order. Do not skip steps — each depends on the one before it.

---

## 1. Master reference image

This is the canonical face. Every other image of Indigo is generated FROM this one.
Use an AI image generator that accepts reference images (Midjourney, Flux, Stable Diffusion
with IP-Adapter, etc.).

### Generation prompt (paste verbatim)

```
A young woman in her mid-20s, fair skin with neutral undertone, soft oval face.
Chin-length blunt bob haircut in dark navy blue, straight heavy blunt fringe
covering her forehead to just above the eyebrows, sharp horizontal cut line at the
jaw, no layers. Oval-lens eyeglasses with a thin translucent warm-grey acetate
frame and small metal hinge rivets. Green eyes, dark eyeliner with a short upper
flick, full straight dark eyebrows. Full natural-pink lips with subtle gloss,
closed-mouth half-smile. Wearing a plain cream ribbed mock-neck long-sleeve top,
no logo, no jewelry. Calm, composed, deadpan expression, looking directly at
camera. Medium close-up, chest up, centered, holding a matte black handheld
dynamic microphone at chest height angled toward her mouth. Even soft frontal key
light, clean seamless background for keying. Sharp focus, natural skin texture,
photographic, 9:16 vertical.
```

### Negative prompt (always include)

```
long hair, wavy hair, curly hair, layered hair, hair past shoulders, no fringe,
forehead visible, round glasses, rectangular glasses, thick black frames, no
glasses, sunglasses, heavy makeup, red lipstick, earrings, necklace, hoodie,
t-shirt, graphic print, open mouth wide smile, teeth showing, looking away,
extra fingers, deformed hands, watermark, text
```

### QA before locking

- [ ] Bob hits the jawline exactly — not shorter, not longer
- [ ] Fringe covers forehead completely
- [ ] Glasses are oval, translucent warm-grey
- [ ] Eyes are green
- [ ] Mock-neck cream top, no logo
- [ ] Mic in right hand
- [ ] Expression is calm/deadpan, not smiling wide
- [ ] No artifacts, no extra fingers

Save this as `assets/master-reference.png` at highest resolution available.

---

## 2. Expression set (6 images)

Generate each from the master reference. Same character, same outfit, same framing — 
only the expression changes.

| # | Slug | Prompt addition (append to master prompt) |
|---|---|---|
| 1 | `neutral` | `Expression: level chin, slight closed-mouth half-smile, calm direct gaze at camera.` |
| 2 | `flat` | `Expression: completely blank face, no smile at all, neutral mouth, flat affect, staring directly at camera.` |
| 3 | `brow` | `Expression: one eyebrow slightly raised, subtle skepticism, closed mouth, direct gaze.` |
| 4 | `sidelong` | `Expression: eyes flicked to camera-left, head still facing forward, slight knowing look, closed mouth.` |
| 5 | `lean` | `Expression: leaning slightly toward camera, engaged look, slight forward tilt, closed mouth half-smile.` |
| 6 | `unimpressed` | `Expression: slight head tilt to one side, eyelids slightly lowered, unimpressed/deadpan, closed mouth.` |

### QA per expression

- [ ] Face matches master reference side-by-side
- [ ] Hair unchanged (length, colour, fringe)
- [ ] Glasses unchanged
- [ ] Outfit unchanged
- [ ] Only the expression differs

Save as `assets/expr-neutral.png`, `assets/expr-flat.png`, etc.

---

## 3. Talking-head base plates (6 clips)

One per expression. These are the keyable clips used in every video.

**Option A — Image-to-video with lip sync:**
Use a tool like Hedra, D-ID, or SadTalker. Input: expression image + audio. Output: talking head with mouth movement.

**Option B — Static with subtle motion:**
Use image-to-video (Runway, Pika, Kling) with minimal motion prompt:
```
Subtle breathing motion, very slight head micro-movements, photorealistic,
clean seamless solid-color background for chroma key, 9:16 vertical, 5 seconds loop.
```

Save as `assets/plate-neutral.mp4`, `assets/plate-brow.mp4`, etc.

---

## 4. Avatar (800×800)

### Prompt

```
A young woman in her mid-20s, fair skin with neutral undertone, soft oval face.
Chin-length blunt bob haircut in dark navy blue, straight heavy blunt fringe
covering her forehead to just above the eyebrows, sharp horizontal cut line at the
jaw, no layers. Oval-lens eyeglasses with a thin translucent warm-grey acetate
frame and small metal hinge rivets. Green eyes, dark eyeliner with a short upper
flick, full straight dark eyebrows. Full natural-pink lips with subtle gloss,
closed-mouth half-smile. Wearing a plain cream ribbed mock-neck long-sleeve top,
no logo, no jewelry. Calm, composed, deadpan expression, looking directly at
camera. Head and shoulders, centered, straight to camera, flat solid deep navy
#1B1B3A background, even soft studio light, subtle rim light on hair to separate
the silhouette. Square framing.
```

Export at exactly **800×800 px**. Save as `assets/avatar.png`.

---

## 5. Banner (2560×1440)

A pre-built banner template is included at `assets/banner.html`. Open it in a browser
and screenshot at 2560×1440, or export to PNG using a headless browser:

```bash
npx playwright screenshot --viewport-size=2560x1440 assets/banner.html assets/banner.png
```

Design spec:
- Background: Ink Navy `#1B1B3A`
- "INDIGO" in Montserrat ExtraBold, Acid Lime `#C8FF2E`, centered
- Tagline "I tell you things you'll repeat at dinner." in Bone `#F4F1EA`, below
- Clean, no photos, no clutter

Save as `assets/banner.png`.

---

## 6. Doodle kit (~15 generic assets)

Pre-built SVG doodles are included in `assets/doodles/`. Style:

- Thick black outline (4–6px stroke)
- Flat fill: Bone `#F4F1EA` or Concrete `#8A8A99`
- Simple oval eyes, dot pupils
- No shading, no gradients
- Slightly wrong proportions (intentionally crude)

### The 15 generic doodles

| # | File | Description |
|---|---|---|
| 1 | `person-standing.svg` | Front-facing, arms at sides |
| 2 | `person-sitting.svg` | Seated on invisible chair |
| 3 | `person-pointing.svg` | Arm extended, pointing right |
| 4 | `crowd-5.svg` | Five stick-figure people in a row |
| 5 | `scientist.svg` | Lab coat, holding clipboard |
| 6 | `merchant.svg` | Apron, hands out (presenting) |
| 7 | `sailor.svg` | Sailor hat, simple |
| 8 | `soldier.svg` | Helmet, standing at attention |
| 9 | `king.svg` | Crown, robe |
| 10 | `child.svg` | Shorter, rounder head |
| 11 | `shopkeeper.svg` | Behind a counter |
| 12 | `person-shrugging.svg` | Arms up, palms out, ? above head |
| 13 | `person-running.svg` | Mid-stride, arms pumping |
| 14 | `person-eating.svg` | Holding something to mouth |
| 15 | `two-talking.svg` | Two people facing each other, speech lines |

Animate in the editor: 2–3 frame pop-in, tiny bob, hard cut out.
**No smooth easing.** The cheapness is the joke.

---

## 7. Voice lock

**Target:** Female, mid-20s read, neutral American, low-energy and dry.

**TTS options:**
- ElevenLabs: clone from a reference clip or use a stock voice matching the target
- Play.ht: same approach
- Human VO: cast once, record everything from that voice

**Direction note (paste for any VO artist or TTS prompt):**
```
Read it like you're explaining something obvious to a friend who should already
know it. Slightly bored. You are not selling this. Falling intonation at end of
sentences. No uptalk. No amazed narrator energy. Deadpan.
```

Record or generate a test line: *"You were lied to about carrots."*
If the delivery sounds amazed, excited, or salesy — wrong voice. Keep casting.

Lock the voice. Never change it.

---

## 8. Caption template (editor preset)

Already documented in `production/caption-style.md`. Summary:

| Property | Value |
|---|---|
| Font | Montserrat ExtraBold |
| Case | ALL CAPS |
| Size | 96–120px |
| Fill | `#FFFFFF` |
| Stroke | `#000000`, 10px |
| Position | Top-center, ~18% from top |
| Turn caption | Acid Lime `#C8FF2E`, 110% scale |
| Safe area | 12%–78% of frame height |

Save as a preset in your editor (CapCut, Premiere, DaVinci).

---

## 9. Subscribe bumper (1 asset)

A 1-second overlay:
- Acid Lime `#C8FF2E` text "INDIGO" with a subtle pulse
- Used at most once per video, usually over the OUT beat
- No "subscribe" text, no bell icon — the brand name IS the CTA

---

## Checklist

- [ ] Master reference locked and saved
- [ ] 6 expressions generated and QA'd
- [ ] 6 talking-head plates exported
- [ ] Avatar at 800×800
- [ ] Banner at 2560×1440
- [ ] 15 generic doodles in `assets/doodles/`
- [ ] Voice locked (one voice, final)
- [ ] Caption preset saved in editor
- [ ] Subscribe bumper created
- [ ] First **8 videos fully produced and in the bank**

When every box is checked, you're ready for Day 1.
