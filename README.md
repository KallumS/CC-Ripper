# CC-Ripper

**Turn a recording of a real player into orchestral MIDI CC curves.**

Give CC-Ripper an audio clip of, say, a violin, oboe or trumpet holding a note.
It measures how the sound swells, fades and wobbles, and writes that as the
controller curves an orchestral sample library expects:

| CC   | Lane       | Taken from the recording                              |
|------|------------|-------------------------------------------------------|
| CC1  | Dynamics   | Loudness, plus brightness (playing harder sounds brighter) |
| CC11 | Expression | A smoother, narrower copy of the same loudness curve  |
| CC7  | Volume     | Held at one level. A recording can't say what a mix level should be |
| CC21 | Vibrato    | How much the pitch wobbles (solo lines only)          |

It is a companion to [AutoCC](https://github.com/KallumS/AutoCC), a REAPER
plug-in that draws these curves automatically as you play. CC-Ripper's job is to
give AutoCC curves measured from real players.

> **Status: planning. Nothing has been built yet.** This page describes the
> plan. The reasoning behind it is in
> [`docs/sessions/2026-09-29-audio-to-cc-feasibility.md`](docs/sessions/2026-09-29-audio-to-cc-feasibility.md).

---

## How it is planned to work

1. **In REAPER, select an audio clip and run the CC-Ripper script** (a
   ReaScript). It reads the whole clip at once, so it can see each note from
   start to finish before deciding on its curve. That keeps the curves smooth
   and in time.
2. **It writes a MIDI item** under the clip with CC1, CC11, CC7 and CC21 lanes,
   so you can play it through your library and compare the two by ear.
3. **It also saves an instrument profile** for AutoCC: the typical swell and
   fade of the notes it heard, in AutoCC's terms (start level, peak, rise time,
   rise and fall shapes).
4. **AutoCC loads the profile** with a new *Load Profile* button, so it can
   play "Violin, from a recording" the way it plays its built-in presets. This
   button doesn't exist in AutoCC yet.

## What to expect

- **Solo, one-note-at-a-time recordings work best.** Loudness, brightness and
  vibrato can all be measured.
- **Sections and chords:** loudness and brightness still work. Vibrato doesn't,
  because many players wobbling slightly differently blur together.
- **Dry, close recordings are best.** Reverb makes notes look as if they fade
  more slowly than they do.
- **Each library needs tuning.** How loud a recording sounds and which CC value
  sounds that loud in your library are not the same thing, so each instrument
  will need adjusting.

## Why a script and not a live plug-in

A live plug-in (JSFX) hears the audio as it plays and can't look ahead, so its
curves either jitter or lag behind the sound. A script reads the whole clip and
can shape each note knowing how long it lasts. A live version may come later.

---

## Repository

| Path | What it is |
|------|------------|
| `README.md` | This page |
| `CLAUDE.md` | Working notes for whoever works on the code next |
| `docs/sessions/` | Backups of the planning chats, one per session |
| `LICENSE` | GNU GPL v3 |

## License

GNU General Public License v3. See [LICENSE](LICENSE).
