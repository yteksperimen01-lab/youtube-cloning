# Character Bible — INDIGO

The purpose of this document is **consistency lock.** Every frame of every video, across
hundreds of uploads, must be recognizably the same person. Face drift is the #1 killer of
AI-assisted character channels — viewers won't articulate it, they'll just stop feeling
attached. Everything below is fixed and non-negotiable once production starts.

---

## Canon

| Field | Locked value |
|---|---|
| Name | Indigo Vale |
| Goes by | Indigo |
| Age read | Mid-20s |
| Build | Slim, average height |
| Energy | Deadpan, composed, quietly amused |
| Never shown | Full body below the waist, other characters as live-action, her home/location |

Keeping her location and full body unestablished is intentional — it means we never have to
maintain a consistent environment, and every plate can be anything.

---

## Locked physical design

**Hair** — Blunt chin-length bob. Dark navy-blue, near-black in shadow, clearly blue in light.
Straight, heavy blunt fringe covering the forehead to just above the eyebrows. Sharp horizontal
cut line at the bottom, no layers, no waves. Center part concealed under the fringe. The
silhouette is a solid rounded rectangle — this is her most recognizable shape and must never
change length.

**Glasses** — Oval lenses, medium size, translucent warm-grey acetate frame, thin. Small metal
rivets at the hinges. Sits low enough that the fringe touches the top rim. Never removed, never
swapped, never pushed up onto the head.

**Eyes** — Green, medium intensity. Defined dark eyeliner along the upper lash line with a
short flick. Full straight dark eyebrows, mostly hidden by the fringe.

**Face** — Fair skin, neutral undertone. Soft oval face, softly defined jaw. Straight nose.
Full lips, natural pink, subtle gloss. Default expression: closed-mouth half-smile, chin level,
direct eye contact with camera.

**Wardrobe (default)** — Cream/off-white ribbed mock-neck long-sleeve top. Fitted, plain, no
logo, no pattern, no jewelry.

**Wardrobe (approved rotation)** — Same silhouette only, swap color: Ink Navy, Bone, Concrete
grey, black. Ribbed mock-neck **always**. One garment shape forever = one less consistency
variable, and it becomes a signature the way the hoodie is for the reference channel.

**Prop** — Matte black handheld dynamic microphone, held in her right hand, chest height,
angled up toward her mouth. Present in ~80% of shots. This is the credibility cue from the
format teardown; do not drop it.

---

## Master consistency prompt

Paste this verbatim as the character block in every generation. Do not paraphrase it, do not
"improve" it between sessions — drift comes from small rewordings accumulating.

```
A young woman in her mid-20s, fair skin with neutral undertone, soft oval face.
Chin-length blunt bob haircut in dark navy blue, straight heavy blunt fringe
covering her forehead to just above the eyebrows, sharp horizontal cut line at the
jaw, no layers. Oval-lens eyeglasses with a thin translucent warm-grey acetate
frame and small metal hinge rivets. Green eyes, dark eyeliner with a short upper
flick, full straight dark eyebrows. Full natural-pink lips with subtle gloss,
closed-mouth half-smile. Wearing a plain cream ribbed mock-neck long-sleeve top,
no logo, no jewelry. Calm, composed, deadpan expression, looking directly at
camera.
```

**Shot suffix — talking head (default):**
```
Medium close-up, chest up, centered, holding a matte black handheld dynamic
microphone at chest height angled toward her mouth. Even soft frontal key light,
clean seamless background for keying. Sharp focus, natural skin texture,
photographic, 9:16 vertical.
```

**Shot suffix — avatar:**
```
Head and shoulders, centered, straight to camera, flat solid deep navy #1B1B3A
background, even soft studio light, subtle rim light on hair to separate the
silhouette. Square framing.
```

**Negative prompt (always):**
```
long hair, wavy hair, curly hair, layered hair, hair past shoulders, no fringe,
forehead visible, round glasses, rectangular glasses, thick black frames, no
glasses, sunglasses, heavy makeup, red lipstick, earrings, necklace, hoodie,
t-shirt, graphic print, open mouth wide smile, teeth showing, looking away,
extra fingers, deformed hands, watermark, text
```

---

## Expression set

Generate these once, keep them as reference images, reuse forever rather than re-prompting:

| Slug | Expression | Used for |
|---|---|---|
| `neutral` | Level chin, half-smile, direct gaze | Default delivery, ~70% of frames |
| `flat` | Completely blank, no smile | The deadpan button line |
| `brow` | One eyebrow slightly raised | The turn |
| `sidelong` | Eyes flicked to camera-left, head still forward | Undercutting jokes |
| `lean` | Leaning slightly toward camera | Escalation beats |
| `unimpressed` | Slight head tilt, lids slightly lowered | Corrections / debunks |

She has **no** wide-eyed shocked expression. That's the reference channel's register. Indigo
is never surprised — that's the entire joke.

---

## Voice casting

Target: female, mid-20s read, neutral American, **low-energy and dry.** Slightly slower than
conversational pace. Falling intonation at the end of sentences — never uptalk, never the
"amazed narrator" lilt.

Direction note for a VO artist or TTS prompt: *"Read it like you're explaining something
obvious to a friend who should already know it. Slightly bored. You are not selling this."*

Lock one voice and never change it. Voice is a stronger identity anchor than the face on a
platform where most viewing starts with audio already playing.

---

## Consistency QA — before any export

- [ ] Bob length unchanged, still hits the jawline
- [ ] Fringe fully covers forehead
- [ ] Glasses are oval, translucent grey, present
- [ ] Eyes green
- [ ] Mock-neck ribbed top, no logo
- [ ] Mic in right hand
- [ ] Expression is from the approved set — no wide-eyed shock
- [ ] Face matches the master reference image side-by-side
