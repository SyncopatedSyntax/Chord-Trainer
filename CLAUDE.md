# Chord Trainer — project context

A single-file React PWA guitar chord-trainer: a library of 200+ chord
voicings, SM-2 spaced-repetition daily practice, three quiz modes, a large
progressions library across genres, and a separate no-code visual editor for
maintaining the chord data. The original (1st) tool in the **Fretworks**
toolbox (sibling to DiatonicChordsTrainer, MelodicMinorTrainer, AlteredTrainer,
Circle of Fifths, Triad Trainer). Single dev + end user: Zak.

- Toolbox-wide conventions (git-dep workflow, multi-zone, single PWA,
  verify-in-prod, naming): `../CLAUDE.md`.

## Integration
- Vite `base: '/chord/'`, served as a Vercel zone (`vercel.json` rewrites
  `/chord/(.*)` → `/$1`).
- Registered in `@fretworks/design` `tools.js`: `key:"chord"`, `name:"Chord
  Trainer"`, `path:"/chord/"`, **accent gold `#ffd93d`**.
- Multi-page Vite build: the trainer (`index.html` → `src/App.jsx`) **and** a
  separate no-code editor (`editor.html`) in the same repo.
- Dev server port **5173** (`npm run dev`), preview port **4173**
  (`npm run preview`) — see `.claude/launch.json`.
- No backend, no database — everything lives in `localStorage`.

## Theory data model
`data/theory.js` holds pure helpers only (no React/DOM): `OPEN_MIDI`,
`NOTE_NAMES`, `DC` (degree → colour map, shared across the toolbox's
fretboard diagrams), `CATS` (voicing-technique labels: cowboy, triad, barre,
shell, drop2, drop3, drop24, spread, quartal, ext, altered), `DEG_HINT`
(plain-language degree descriptions).

**No chord shapes are hardcoded in JS** — every voicing lives in
`data/chords.json` (200+ voicings, `{ id, name, sym, cat, voicings: [{ str,
deg, sf }] }`). Correctness is enforced at authoring time, plus a Node
gate (`npm run verify`, `scripts/verify.mjs`) for what authoring can't see:
- `deriveDegrees(str, rootIdx)` **auto-derives** degree labels from a fret
  shape + root position, so a voicing can't be hand-labelled wrong.
- `validateVoicing(v)` / `validateChords(chords)` re-check that every labelled
  degree matches the actual pitch class — wired into the editor (see below),
  so bad data gets caught at authoring time, not at runtime.
- `npm run verify` re-derives every **progression** chord — each slot, in all
  12 keys, template and open position — from key + numeral, and measures every
  sounding string from that root. It exists because a template's labels can
  agree with each other and still be wrong: `maj7s5` was the right grip on the
  low E string, so its "R" was G, and every Cmaj7#5 in the Progs tab was a
  Gmaj7#5 (fixed 2026-10; it now sits on the A string like the rest). It also
  checks every `QTMPL` template is rooted on C (`TMPL_ROOT`), and that a
  numeral's case matches the chord played: lower-case is minor-family, and a
  **secondary dominant is written in capitals** (I–II7–V–I, Rhythm Changes'
  III7–VI7–II7–V7), as the library already did. That rule only checks the
  label agrees with the chord — *which* chord is right is a musical call, made
  against real tunes. Two entries read "ii9" over a dominant 9 (D9 in C), and
  they went different ways: "IΔ9–iiim7–ii9–V9" calls itself a diatonic cycle
  through the subdominant, so it is Dm9; "I6/9–IV6/9–II9–V13" really is the
  V of V (Take the A Train's C6–D7–Dm7–G7; Something's F–D7–G), so it stays
  D9 and is now written II9. (Dm9 there would also barely move: F6/9 and Dm9
  share four notes.)

`data/progressions.js` holds progression theory: `RN_OFFSETS` (Roman numeral
→ semitone offset), `Q_SUFFIX` (quality key → chord symbol), `QTMPL`
(C-rooted template voicings for transposition — every quality a progression
uses needs one, or that chord renders with no diagram), `FEEL_TO_CAT` /
`BROAD_CATS` (6 genre groupings: Jazz, Blues, Rock & Pop, Soul & R&B, Latin,
Classical).

## Spaced repetition
SM-2, same algorithm as Triad Trainer: `updateSRS(card, correct)` →
`{ ef, interval, reps, nextDue }`; every grade also bumps `seen`, which sync
uses to settle two devices' copies of a card. Persisted to `localStorage`: `ct_srs`
(schedule), `ct_hist` (quiz history per chord/date), `ct_deg_hist`
(scale-degree quiz results), `ct_mastered` (manually marked chords).
`getDailyChords()` surfaces ~5 chords/day (due chords sorted by `nextDue` +
fresh ones, seeded shuffle so the set is stable within a day).
`getWeakChords()` / `getWeakDegrees()` track miss rate + low ease-factor to
drive the Weak tab.

## Tabs
- **Today** 🌅 — the day's SRS chords + a seeded "Progression of the Day"
  pick from the progressions library; grade Got it to advance the interval.
- **Library** 📚 — browse all voicings by sonic family (Major, Dominant,
  Minor, Half-dim, Dim, Aug, Sus) or via the **Builder** (additive
  triad → 7th → extensions picker that generates the right chord label).
- **Progs** 🎵 — progressions by genre tab, transposable to any key, optional
  cowboy-voicing mode.
- **Quiz** 🎯 — Name→Shape, Shape→Name, mixed, plus a Scale-Degree quiz (tap
  the fretboard dot matching the requested degree).
- **Weak** 💪 — auto-tracked chords and degree+chord combos under ~70%
  accuracy; one-tap drill.
- **Guide** 📖 — in-app help + PWA update instructions.
- **Settings** ⚙️ — the toolbox's standard order: ☕ banner, the Chord and
  Progression editors, text size, progress backup, Developer tools (the debug
  panel), About (build stamp, Update). Every key choice — Progs and the chord
  transposer — is the shared `KeyPicker`.

## The editor (`/editor.html`)
A **separate, no-code visual chord-data editor** — the pattern Triad Trainer's
roadmap calls "phase 2" and hasn't built yet. Visual fretboard builder with
live degree derivation (`deriveDegrees`) and live `validateVoicing` feedback,
audio preview, reads/writes `data/chords.json` via the File System Access API
on desktop Chrome/Edge, with a download/import fallback elsewhere. This is
the correctness gate for a single voicing; `npm run verify` covers the
progressions built from the templates.

## Audio
Web Audio synthesis (no audio assets): `playVoicing(v, mode)` does
pluck/arpeggio strums via harmonic-series synthesis (`pluckNote()`, up to 6
harmonics).

**iOS silent-switch bypass (two layers):** Web Audio alone is "ambient" on
iOS and is muted by the hardware ringer switch. Layer 1 (iOS 16.4+): at
module load, `navigator.audioSession.type='playback'` declares the page as
real media — Web Audio then ignores the switch (Apple's sanctioned fix).
Layer 2 (older iOS without that API): `startSilentLoop()` keeps a **looping**
silent `<audio>` element playing for the life of the page, which promotes the
session to "playback" (unmute.js technique); it's re-checked on every play
tap because iOS pauses media on backgrounding. (A previous version played the
silent MP3 once and discarded it — the promotion didn't stick.) Trade-off:
playing may pause background music, and loudness follows the media volume
(volume buttons), not the ringer. The `AudioHintPanel` ("Unmute your
ringtone…") now shows **only on old iOS** where layer 2 is best-effort.
All five audio trainers now carry this same two-layer fix — it's the toolbox
standard (see root `CLAUDE.md → Audio`); this file is the reference
implementation.

Two related standards also apply here: `getMaster()` runs the shared bus
through a gentle `DynamicsCompressor` (limiter) so fast strums don't stack/clip,
and `bumpIdle()` suspends the context ~0.4s after the last note (resumed by
`getCtx()` on the next play) so iOS stops showing "now playing" once quiet.

## Before shipping any change
- `npm run verify` and `npm run build` must pass.
- If touching `data/chords.json` or `deriveDegrees`/`validateVoicing`, verify
  through the editor (`/editor.html`) — add or edit a voicing and confirm
  validation still flags a deliberately wrong degree label.
