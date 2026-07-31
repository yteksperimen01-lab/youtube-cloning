# INDIGO — YouTube Shorts Channel Kit

A complete, production-ready channel system: brand, character, format mechanics, 90 written
scripts, full Stage 0 asset kit, and the pipeline to ship them.

**Channel:** Indigo · `@IndigoKnows`
**Premise:** *I tell you things you'll repeat at dinner.*
**Host:** Indigo Vale — navy blunt bob, oval glasses, ribbed mock-neck, handheld mic, permanently deadpan.
**Format:** Vertical shorts, 24–58s. Talking head keyed over photographic plates, crude doodle
characters acting out the story, one bold caption word per beat.

---

## What this is (and what it isn't)

This kit **clones the format** of the reference channel — the four-layer visual stack, the
one-word caption metronome, the mic-as-credibility-cue, the realistic-host / crude-doodle
contrast, and the hook→escalation→turn→button retention skeleton. Formats aren't ownable, and
reverse-engineering why one works is the actual value here.

It does **not** copy their videos. Every script in `scripts/` is written from scratch. No
re-uploading, no re-voicing, no spinning existing videos — that's the part that triggers
reused-content demonetization and Content ID claims, and it's the only thing in this space that
would genuinely put a channel at risk.

The character is an original design derived from the supplied reference, with a different name,
different look, different palette, different voice register, and a different content wedge.

---

## Read in this order

| # | File | What it gives you |
|---|---|---|
| 1 | [`format/format-teardown.md`](format/format-teardown.md) | Why the reference format works. The four-layer stack, the caption metronome, the retention skeleton. **Start here.** |
| 2 | [`brand/brand-kit.md`](brand/brand-kit.md) | Name, colors, type, logo, voice, the signature "correction" beat |
| 3 | [`brand/character-bible.md`](brand/character-bible.md) | Indigo's locked design + the master consistency prompt |
| 4 | [`format/script-template.md`](format/script-template.md) | The template and the eight writing rules |
| 5 | [`format/hook-library.md`](format/hook-library.md) | 40 opening structures across 7 patterns |
| 6 | [`scripts/batch-01.md`](scripts/batch-01.md) | **30 scripts** (IND-001–030) — the original batch |
| 6b | [`scripts/batch-02.md`](scripts/batch-02.md) | **20 scripts** (IND-031–050) — Days 6–14 |
| 6c | [`scripts/batch-03.md`](scripts/batch-03.md) | **20 scripts** (IND-051–070) — Days 15–23 |
| 6d | [`scripts/batch-04.md`](scripts/batch-04.md) | **20 scripts** (IND-071–090) — Days 23–30 |
| 7 | [`production/pipeline.md`](production/pipeline.md) | Stage 0 asset library → publish, ~60–90 min/video |
| 8 | [`production/caption-style.md`](production/caption-style.md) | Exact caption preset |
| 9 | [`production/publishing-checklist.md`](production/publishing-checklist.md) | Pre-flight QA |
| 10 | [`production/stage-0-guide.md`](production/stage-0-guide.md) | Stage 0 execution: master prompts, expressions, avatar, banner, doodle kit |
| 11 | [`production/channel-setup.md`](production/channel-setup.md) | YouTube channel config: About text, description template, playlists, settings |
| 12 | [`production/first-10-metadata.md`](production/first-10-metadata.md) | Titles, descriptions, and sources for the first 10 publish-order videos |
| 13 | [`production/video-tracker.md`](production/video-tracker.md) | Production tracker for all 90 videos through pipeline stages |
| 14 | [`content-system/content-pillars.md`](content-system/content-pillars.md) | Six pillars, target mix, excluded topics |
| 15 | [`content-system/30-60-90-plan.md`](content-system/30-60-90-plan.md) | Launch plan, metrics, failure modes |
| 16 | [`content-system/roadmap-30day.md`](content-system/roadmap-30day.md) | 30-day schedule: 90 videos mapped to slots with IND references |

---

## The three things that actually matter

Everything else in this repo is elaboration on these.

**1. The doodle contrast is the joke.** A real, well-lit, credible-looking host standing next to
a deliberately terrible crayon drawing. Neither is funny alone — the gap is. Polishing the
doodles into nice animation kills the format without the person doing it understanding why.

**2. The turn is the video.** Write it first. If a fact has no reframe that recontextualizes
everything before it, it's a trivia bullet, not a short. Kill it at the script stage.

**3. Face consistency is survival.** Lock the master reference, generate everything from it, and
run the consistency QA every single time. Face drift is what kills AI-assisted character
channels — viewers won't articulate it, they'll just stop caring.

---

## Our wedge vs. the reference channel

| | Reference | Indigo |
|---|---|---|
| Delivery | Amazed, high-energy | **Deadpan.** Never surprised by her own facts. |
| Accent | Bright cyan | Acid Lime `#C8FF2E` on Ink Navy `#1B1B3A` |
| Content | Broad random facts | Weighted to **corrections** — "the thing you believe is wrong" |
| Cadence | ~83 videos, very high hit rate | Same discipline: 5/week, zero filler |

The correction pillar is the growth engine. A viewer who learns a new thing feels informed and
leaves. A viewer who learns they were *wrong* argues, verifies, or tags someone — and all three
are ranked engagement signals.

---

## Start here, practically

1. Do **Stage 0** in `production/pipeline.md` before producing a single video. Master reference,
   six expressions, locked voice, avatar, banner, doodle kit.
2. Produce 8 videos into a bank before publishing anything.
3. Launch on the order in the 30/60/90 plan — debunk at slot 1 and 3.
4. Hold 5/week. Don't raise cadence. Don't change the format in month 1.
