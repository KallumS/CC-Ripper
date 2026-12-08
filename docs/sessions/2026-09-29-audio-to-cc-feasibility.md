# 2026-09-29 — Can a recording be turned into orchestral CCs?

The first CC-Ripper chat, backed up on 2026-12-08 before the chat was cleared.
Nothing was built in it. It settled whether the idea is possible and sketched a
first version; the plan now lives in `CLAUDE.md` and `README.md`.

The user's messages are quoted exactly. Claude's answer is copied as it was
given, followed by notes on what has changed since.

---

## The question

> I wonder if it's possible to create a ReaScript or JSFX that analyses an
> audio clip (for example a violin or section playing a note or chord) and
> converts the data into the midi CCs required for orchestral music? For
> example, CC1 - modulation, CC11 - expression, CC7 - volume and CC21 -
> vibrato.
>
> I have a similar repo, AutoCC, and I'm hoping to be able to extract midi CCs
> from audio recordings and import them into AutoCC for various instruments
> such as violin, oboe, or trumpets, to name a few.

## What Claude looked at

- This repo: empty apart from the licence.
- AutoCC (`KallumS/AutoCC`, read-only from here): its README, CLAUDE.md and the
  sliders in `AutoCC.jsfx`. Key fact: AutoCC does not replay recorded curves.
  It builds a fresh curve for each note from per-lane settings (floor, peak,
  sustain, rise, settle, fall, rise/fall shape) plus a drawn 33-point rise
  table and fall table per lane. It had no way to import anything; presets
  were REAPER's own `.rpl` presets.

## Claude's answer

Yes, this is possible, and your empty CC-Ripper repo is a good home for it.
Some CCs come out of a recording much more reliably than others, and AutoCC
would need a small addition to accept the results.

### What each CC would be based on

| CC | What in the recording drives it | How reliable |
|---|---|---|
| **CC1 (dynamics)** | How loud the note is, plus how bright it sounds. A violin playing harder gets louder and also brighter, which is what CC1 blends between. | Good |
| **CC11 (expression)** | The same loudness curve made smoother and narrower, following the rule AutoCC already uses: about half of CC1's movement, with the quiet end raised. | Good |
| **CC7 (volume)** | Almost nothing. CC7 is a mixing level, and a recording can't tell you what it should be. The honest approach is a near-fixed value, like AutoCC's ~87–95% band. | Mostly fixed |
| **CC21 (vibrato)** | Tracking the pitch and measuring how much it wobbles. A wider wobble gives a higher CC21. | Good on solo lines, poor on sections and chords |

### What will and won't work well

- **Solo, one-note-at-a-time recordings** (violin, oboe, trumpet) are the best
  case. Loudness, brightness and vibrato can all be measured.
- **Sections and chords:** loudness and brightness still work. Vibrato mostly
  doesn't, because a section of players all wobbling slightly differently
  blurs into a wash that pitch tracking can't follow.
- **Reverb** will make the end of each note look longer than it really is.
  Dry, close recordings give the cleanest results.
- **Every sample library responds differently**, so each instrument will need
  some tuning of how "loud in the recording" translates into a CC value.

### ReaScript or JSFX?

I'd recommend a **ReaScript**:

- **ReaScript (recommended):** you select an audio clip in REAPER, run the
  script, and it analyses the whole clip at once. Because it can see the
  entire note before deciding, the curves come out smooth and correctly
  timed. It then writes a MIDI item with CC1/11/7/21 lanes, lined up under the
  audio, so you can check it by ear straight away.
- **JSFX:** listens to the audio live while it plays and outputs CCs as it
  goes. It can't look ahead, so it has to choose between jittery curves and
  curves that lag behind the sound. It's better suited to a later "live
  follower" tool.

### Getting it into AutoCC

AutoCC doesn't replay a recorded CC curve. It builds a fresh curve for every
note from its settings: floor, peak, sustain, rise, settle and fall times,
plus the drawn rise and fall shapes. So "importing" would work like this:

1. CC-Ripper analyses several notes from, say, a violin recording. It
   averages how they swell and how they fade, and measures the timings.
2. It saves that as an **instrument profile file** (e.g. "Violin – from
   recording").
3. AutoCC gets a new **Load Profile** button that fills in its lanes from that
   file. The result behaves like a new preset, alongside Strings, Brass and
   Woodwinds, but based on a real player.

AutoCC has no import feature yet, so step 3 would be a small addition to that
repo. JSFX plugins can read files from disk, so it's doable.

### Suggested first version

1. A CC-Ripper script that turns a selected audio clip into a MIDI item with
   CC1, CC11, CC7 and CC21 lanes.
2. The same script also saves an AutoCC profile file.
3. A **Load Profile** button added to AutoCC.

One caveat, the same as for AutoCC: I can't run REAPER in this cloud
workspace. I'd test the analysis on sample recordings, the way AutoCC's
envelope maths was checked, but you'd be the first to try it inside REAPER.

Would you like me to start on step 1? If you have a short dry recording of a
solo violin, oboe or trumpet to test with, add it to the repo; otherwise I'll
generate test sounds.

## What happened next

No reply to "start on step 1?" before the backup. The next message was:

> Please backup the chat to the repo and update all the docs as I'm about to
> clear the chat
>
> Try again

The first attempt at the backup left nothing in the repo, so it was redone.
Between the two messages the cloud workspace was replaced. Everything that
mattered was already on GitHub, so nothing was lost.

## Since the answer — AutoCC has moved on (checked 2026-12-08)

The answer quoted AutoCC as it was on 2026-09-29. By 2026-12-08 AutoCC was at
**1.3** (commit `5108ff7`), and a few things it relied on are no longer true:

- **CC7 and CC21 are now held levels, not curves.** Every preset holds CC7 at
  94 and CC21 at 92. In Lorne Balfe's mock-ups, which AutoCC now treats as its
  reference, 85% of notes have no CC7 movement and 78% have no CC21 movement.
  The answer's "CC21 peaks at 20%" and "CC7 breathes in an 87–95% band" are
  out of date.
- **CC11 follows CC1 at about 0.84 of its swell,** not half. The "half of CC1"
  rule in the answer is out of date.
- **Notes start at the dynamic, not at zero.** CC1 starts at 85 for strings,
  102 for brass and 46 for woodwinds, then swells by +7 to +31. A **Dynamic**
  control in the Global strip moves that starting level.
- **AutoCC now ships its own analysis tools** (`tools/ccstudy.py`,
  `tools/ccreport.py`), which measure CC curves from MIDI mock-ups. CC-Ripper
  would do the same job from audio instead of MIDI. Its results could be
  checked against the tables in AutoCC's `docs/research/per-note-analysis.md`.
- AutoCC's research notes that how long a rise takes grows with the note's
  length, which a live plug-in can't know in advance. An offline script can,
  which is another point in favour of a ReaScript for CC-Ripper.
- AutoCC still has no profile import. Both repos are now licensed GPL v3.
