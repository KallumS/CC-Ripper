# CLAUDE.md — CC-Ripper

Working notes for this repo. Read this first, then the latest file in
`docs/sessions/`.

---

## 1. The project

CC-Ripper turns an audio recording of a real player (violin, oboe, trumpet, a
section) into orchestral MIDI CC curves (CC1, CC11, CC7, CC21). Those results
feed [AutoCC](https://github.com/KallumS/AutoCC), the same owner's REAPER JSFX
that generates CC curves live from MIDI notes.

**State as of 2026-12-08: planning only. No code exists.** The repo holds the
licence (GPL v3), the README, this file and one session backup.

## 2. Working with the owner

- The owner is **not a programmer**. Explain in plain language, say what
  something does for them rather than how it is coded, and keep jargon out of
  replies, or explain it when it can't be avoided.
- They clear chats between sessions, so anything worth keeping goes in this
  repo: plans and decisions here, a record of each chat in `docs/sessions/`.
  When asked to "back up the chat", write a new
  `docs/sessions/YYYY-MM-DD-topic.md` (quote the owner's messages exactly) and
  bring README.md and this file up to date.
- AutoCC uses the same layout (`docs/sessions/`, `docs/decisions/`,
  `docs/research/`); follow it here as those folders become needed.

## 3. The plan (proposed, not yet approved to start)

Recommended in the 2026-09-29 session. The owner has not yet said "go".

1. **ReaScript (Lua), offline.** Run on a selected audio item. Read its samples
   with REAPER's audio accessor (`CreateTakeAudioAccessor`,
   `GetAudioAccessorSamples`), analyse in short windows, and write a new MIDI
   item with CC lanes (`MIDI_InsertCC`, then `MIDI_Sort`, all inside
   `Undo_BeginBlock` / `Undo_EndBlock2`).
2. **Same script saves an AutoCC instrument profile**: per-lane floor, peak,
   sustain, rise, settle, fall and the 33-point rise/fall tables, averaged
   over the notes it found.
3. **AutoCC gains Load Profile.** This is a change in the AutoCC repo, not
   here. JSFX can read files (`file_open` on a `slider:/path:…` file selector);
   check the JSFX reference before relying on details.

Chose a ReaScript over a JSFX because offline analysis can look ahead: smooth
curves without lag, and each note shaped knowing its length. A live JSFX
follower is a possible later tool.

### Where each CC comes from

| CC | Source | Notes |
|---|---|---|
| CC1 | Loudness (RMS, in dB) plus brightness (spectral centroid) | Mapping loudness to CC is library-specific; needs per-instrument calibration |
| CC11 | Same curve, smoother and narrower | Scale to AutoCC's ratio, ~0.84 of CC1's swell (AutoCC 1.3) |
| CC7 | Held at one level | Audio can't tell a mix level. AutoCC holds 94 |
| CC21 | Pitch wobble depth (cents) from pitch tracking | Solo, monophonic lines only. **Open question:** AutoCC 1.3 holds CC21 at 92 because Balfe rarely moves it. Decide with the owner whether CC21 should be a curve or one measured level per note or phrase |

Limits to tell the owner up front: chords and sections defeat pitch tracking
(vibrato), reverb stretches releases, and dry close recordings are best.

## 4. AutoCC facts this depends on (AutoCC 1.3, commit `5108ff7`)

- Single file `AutoCC.jsfx`. Four fixed lanes CC1, CC11, CC7, CC21 plus three
  free lanes. Each lane: floor, peak, sustain, velocity, rise, settle, fall,
  rise shape, fall shape, plus a drawn 33-point rise table and fall table.
- It generates a fresh arc per note; it does **not** replay recorded curves.
  So "import into AutoCC" means fitting those parameters, not copying a curve.
- 1.3 presets are fitted to Lorne Balfe's mock-ups: notes start at the
  dynamic (CC1 strings 85, brass 102, woodwinds 46) and swell +7 to +31; CC11
  follows CC1 at ~0.84; CC7 = 94 and CC21 = 92 held; 1 s fall.
- AutoCC's `tools/ccstudy.py` / `tools/ccreport.py` measure curves from MIDI.
  Its tables in `docs/research/per-note-analysis.md` are a ready benchmark: a
  CC-Ripper result from a real violin can be compared with Balfe's strings.
- AutoCC's `CLAUDE.md` §5 lists the ReaScript MIDI calls and notes REAPER's
  *Render/apply track FX to items (MIDI output)* as today's way to bake curves.
- No profile import exists yet. Presets are REAPER `.rpl`; don't try to write
  those by hand, because they depend on `@serialize`'s exact layout.

From a cloud session AutoCC is read-only (public clone). Pushing to it needs
`add_repo` with push access.

## 5. Testing

REAPER can't run in the cloud workspace. Plan: write the analysis maths so it
can be run in plain Python against test recordings or generated test tones
(swells, vibrato at known depth and rate, added reverb), as AutoCC did for its
envelope maths. Say clearly what has and hasn't been run inside REAPER.

## 6. Next steps

1. Get the owner's go-ahead, and ideally a short dry solo recording (violin,
   oboe or trumpet). Otherwise, generate test tones.
2. Settle the CC21 question in §3.
3. Build step 1 (audio → MIDI item), then the profile file, then the AutoCC
   button.
