# Study 01 — Music Theory for a Dark, Calm Fantasy MMO Track

> Date: 2026-12-18 · Software: REAPER v7.86 (Windows 10)
> Project: old-school medieval fantasy MMO background music (dark fantasy, melancholic, calm, peaceful in a dangerous world).
> Idea: drum & bass (90s feel) + medieval "real-life" sounds (chains, swords, footsteps) made distant, so they read as *music*, not sound effects.

---

## 0. Theory mini-glossary (just what we need)

- **Semitone (half step)** = the smallest step on a piano (one key to the very next, black or white). **Tone (whole step)** = 2 semitones.
- **Scale** = a chosen set of notes (like a palette of colors). **Key** = which note is "home" (the *root*).
- **Chord** = notes played together. Built by stacking every other note of the scale (1-3-5 = triad, 1-3-5-7 = "7th chord").
- **Interval names we care about:** minor 2nd (1 semitone, very tense), tritone (6 semitones, the "devil's interval"), perfect 5th (7, open and empty), minor 3rd (3, sad), major 3rd (4, happy).
- **Mode** = same notes as a scale, but starting from a different "home". Changes the mood without learning new notes.

---

## 1. Which scale? (the big question)

### Formulas (W = whole tone, H = half tone)
| Scale | Pattern | Notes in **A** | Mood |
|---|---|---|---|
| Major (Ionian) | W W H W W W H | A B C# D E F# G# | happy, bright (NOT our mood) |
| **Natural minor (Aeolian)** | W H W W H W W | A B C D E F G | sad, melancholic, the "safe dark" |
| **Dorian** | W H W W W H W | A B C D E **F#** G | minor but *warm/calm*, a little hopeful |
| **Phrygian** | H W W W H W W | A **Bb** C D E F G | dark, ancient, menacing (the ♭2) |
| Locrian | H W W H W W W | A Bb C D Eb F G | unstable, "broken" — hard to use |
| **Lydian** | W W W H W W H | A B C# **D#** E F# G# | floating, dreamy, magical, *liminal* |
| Harmonic minor | W H W W H (W+H) H | A B C D E F **G#** | tense, exotic, "vampire / dark castle" |
| Minor pentatonic | 5 notes: 1 ♭3 4 5 ♭7 | A C D E G | simple, bluesy, hard to sound "wrong" |
| Major pentatonic | 5 notes: 1 2 3 5 6 | A B C# E F# | simple, happy |
| Whole tone | W W W W W W | A B C# D# F G | dreamy, no home, unreal |

(Other "colour" scales exist — Phrygian dominant, melodic minor, Hungarian minor — but we don't need them now.)

### Recommendation for this project
1. **Home base: A minor (natural minor)**. All white keys on a piano, so very easy in REAPER's piano roll. A1 = 55 Hz, a nice sub-bass note.
2. **Swap in Dorian (raise the 6th: F → F#)** when you want it calmer/warmer. Jungle/DnB uses Dorian-ish sounds constantly: minor feel, but less "tragic".
3. **Sprinkle Phrygian (the ♭2 = Bb)** for "danger in the distance": one `Bb` note or a `Bb` chord now and then.
4. **For liminal moments, use a drone (just A) with a few floating notes.** Lydian (A B C# D# E F# G#) is the "dreamy" mode, but it is *major*-sounding, so only use a single D# or C# as a rare surprise colour. It is an advanced trick, not needed now.
5. Minor pentatonic is a great **melody safety net**: with A C D E G you cannot hit a "wrong" note over Am. Add B or F *rarely* for colour.

> Rule of thumb: **Same root note (A), change only 1 note to change the mood.**
> Natural minor → Dorian: F → F#. Natural minor → Phrygian: B → Bb.

### Chords that sound right (in A minor)
- `Am7`, `Am9` (A C E G B) — the "Goldie/Bukem pad" sound.
- `Fmaj7` (F A C E) — soft, melancholic (♭VI).
- `Dm7` (D F A C) — gentle (iv).
- `G` or `Gmaj7` — a bit of light (♭VII).
- `Bbmaj7` (Bb D F A) — **the Phrygian "something is watching" chord** (♭II).
- Loops to try (each chord lasts 1–2 bars, or even 4 bars = even calmer):
  - `Am7 → Fmaj7` (two chords only! perfect for a beginner)
  - `Am9 → Dm7 → Fmaj7 → Am9`
  - `Am7 → Bbmaj7` (menace) `→ Am7 → Fmaj7`
  - `Am7 → D7` (Dorian lift — the D7 contains F#)

---

## 2. What makes old-school drum & bass unsettling (and calm)?

Honest note: I'm describing the *general character* of these artists' styles. I'm **not** claiming exact keys for specific tracks — verify by ear (or with a tuner/analysis tool in a later session).

**Artists (spelling fixes: LTJ Bukem, not "LTK / WSL")**
- **LTJ Bukem** (*Logical Progression*, "Horizons", "Demon's Theme"): atmospheric/"intelligent" DnB. Jazzy minor 7th/9th chords, Rhodes-like keys, airy pads, rolling light breaks. Mostly *calm and cinematic*.
- **Goldie** (*Timeless*, "Inner City Life"; darker as Rufige Kru): long, slow, orchestral-style string/pad chord movements, deep sub, melancholy. Beautiful AND uneasy.
- **Photek** (*Modus Operandi*, "Ni-Ten-Ichi-Ryu"): minimal, tight, precisely programmed drums, sparse bass, lots of silence and tension, spy-film/Japanese-inspired colour. Unsettling because of *what's left out*.

**Recurring ingredients (the "recipe")**
1. **Fast drums vs slow harmony**: drums at ~170 BPM, but chords change every 2–4 bars. The contrast reads as calm-on-top-of-tension.
2. **Minor 7th / 9th chords** (Am7, Am9): sad but jazzy, not aggressive.
3. **Sub-bass with lots of space**: a deep note, long and sparse, not busy.
4. **Space (reverb + delay)**: the "dub" influence. Sounds echo into the distance, a cave-like feeling.
5. **Dissonant touches**: a ♭2 (Bb over A), a tritone, or a slightly detuned pad: tiny "wrong" notes that you feel more than hear.
6. **Sampled voices / textures / found sound** drifting in and out.
7. **Sparse arrangement + silence**: gaps create anxiety.
8. **Filtering**: dull, low-passed sounds feel far away and mysterious.

**Takeaway for us:** you don't need an aggressive "drum & bass". You need **atmospheric / ambient jungle**: soft breaks, deep bass, slow pads, lots of reverb.

> **Calm trick:** write at **~174 BPM** but program the drum pattern in **half-time** (snare on beat 3 of each bar) so it *feels like 87 BPM*. All the DnB DNA, none of the rush. You can also just use the 170ish tempo with very soft, sparse drums.

---

## 3. Other styles that could fit (and the vibe vs. the calm requirement)

| Style | Fits? | Why |
|---|---|---|
| **Atmospheric / ambient jungle** (Bukem, early Goldie) | ★★★★★ | Exactly your idea: 90s, calm, dark, DnB drums. |
| **Dungeon synth** | ★★★★★ | Lo-fi fantasy synth music (medieval, melancholic). *Very* old-school-game. Great for pad/melody ideas. |
| **Dark ambient / drone** | ★★★★ | Maximum "peace + danger". May need a bit of rhythm to not feel empty. |
| **Trip-hop** (Massive Attack, Portishead; mid-90s) | ★★★★ | Slow breakbeats, dusty, dark, melancholic. Same era, same moods, slower. |
| **IDM / "hauntology"** (Boards of Canada, etc.) | ★★★★ | Nostalgic, warbly, liminal, slightly creepy, gently whimsical. The "dark whimsical" you asked for. |
| **Downtempo / chillstep-dark** | ★★★ | Calm, but can get modern/glossy. |
| **Liquid DnB** | ★★ | Usually bright/emotional/uplifting — you were right. A *dark* liquid sound is fine though. |
| **Nightcore** | ★ | It's a sped-up, pitched-up *style of edit*, not a scale/genre: energy is the opposite of calm. |

**Timing:** DnB/jungle is 1992–1999, then the "techstep/neurofunk" turn around 1997–2000 — still in the early-2000s feel. The old-school-MMO era (1997–2004) also leaned on **orchestral synth + MIDI-like sounds**. So a mix of **DnB drums + dungeon-synth pads/strings** is historically spot on.

Suggested hybrid for this project: **"ambient jungle × dungeon synth, with trip-hop dustiness."**

---

## 4. What makes music feel DARK?

1. **Minor / Phrygian / harmonic-minor** notes (the ♭3, ♭2, ♭6).
2. **Low register**: deep bass and low drones.
3. **Dissonance**: minor 2nd, tritone, unresolved chords (chords that don't "land").
4. **Dark timbre**: low-passed (muffled), detuned, slightly distorted sounds; fewer high frequencies.
5. **Slow movement** + sustained notes: dread builds in the waiting.
6. **Reverb & darkness in the space**: big, cold, empty rooms.
7. **Silence & sparseness.**
8. **Avoiding the "happy resolution"** (V → I). Prefer ♭VII → i, ♭VI → i, or not resolving at all.

## 5. What makes music feel LIMINAL?

Liminal = "in-between place": familiar yet empty, like an empty corridor or a town at 4 AM.
1. **Static harmony**: one chord/drone for a long time. Nothing "happens".
2. **Ambiguous chords**: sus2/sus4 chords, power chords (root + 5th, *no 3rd*): neither happy nor sad.
3. **Lydian / whole-tone notes**: floating, no strong "home".
4. **Lo-fi / aged textures**: tape wobble, noise, dusty sound — nostalgia.
5. **Space**: lots of reverb, notes far apart, long tails.
6. **Distant sounds**: footsteps, chains, wind, far away and low in the mix. *Exactly your idea.*
7. **Loops that don't resolve**: ending where it began; no clear start/finish.
8. **Slow, simple melodies** — a few notes, repeated, almost "forgotten".

---

## 6. Keeping it simple (beginner-friendly plan)

**Scope: ONE loopable track, ~2–3 minutes, MAX 6–7 elements.**

| Layer | What | Note |
|---|---|---|
| 1. Drums | one soft breakbeat or half-time kit | loop 2 or 4 bars |
| 2. Sub-bass | root notes only (A, F, G…) | long notes |
| 3. Pad | 2–4 chords, slow | the "mood" layer |
| 4. Texture | wind / room tone / vinyl-noise | steady, quiet |
| 5. Distant sounds | chains, footsteps, swords | processed, rhythmic |
| 6. (Optional) Melody | 3–5 notes from minor pentatonic | very sparse |

Rules:
- **One key (A minor), one tempo, one loop.** Vary by muting/unmuting layers, not by writing new parts.
- **Chords change slowly** (2–4 bars). Two chords are enough.
- **Soft start, soft end**: first 16–32 bars add layers one by one (fade-in), last ones remove them.
- **Background music rules:** low dynamic range, no big drops or loud transients, no strong melody hooks in the mid frequencies (leave room for the game's sound effects).
- **For game use, loopability matters**: end the track so the last bar flows into the first (sound tails/reverb should wrap around).
- **Finish > perfect.** Make "version 1" ugly but complete.

---

## 7. Turning chain/sword/footstep sounds into music

Idea: **treat sounds as instruments**, not as effects.

1. **As percussion**: chop a single chain "clink" or footstep and place it on the grid. Chain = hi-hat/shaker; footstep = kick/soft tom; sword "shing" = cymbal swell; wood creak = rim/snare ghost note.
2. **Pitch them to the key**: a chain clink or creak has a pitch. Tune it to A/C/E so it sits *in* the music instead of clashing.
3. **As a pad**: stretch a creak/wind/chain-drag a lot (10–20×) and reverb it → an eerie drone in the key.
4. **As a bass**: pitch an impact or footstep 2 octaves down, low-pass it → a "boom" for the sub layer.
5. **As a melody**: map a single metallic hit across the keyboard (a sampler) and play minor-pentatonic notes with it (a "bell" or "chain-harp").
6. **Make them distant** (so they don't sound like game SFX): low-pass filter (cut highs), lots of reverb, a bit of delay, lower the volume, *and* keep them rhythmic and in time (musical placement is what separates music from SFX).
7. **Resample**: print the processed sound to a new audio item and process it again. Layering 2–3 very different sounds gives a "unique" texture.
8. **Keep the "iconic chain attack" as a motif**: use it rarely and at the same spot every loop, e.g. every 8 bars, as a signature.

(REAPER how-to — ReaSamplOmatic5000, ReaVerb, ReaEQ, time-stretch — is for the next session.)

---

## 8. Quick cheat sheet

- Home key: **A minor**. Warmer: **Dorian** (F#). Darker: **Phrygian** (Bb).
- Chords: **Am7, Am9, Fmaj7, Dm7, Bbmaj7, G**.
- Tempo: **~170–174 BPM** with **half-time** drums (feels like ~85–87 BPM).
- Mood = **slow chords + sparse drums + deep bass + lots of space**.
- Liminal = **drones, ambiguity, distant sounds, loops that don't resolve**.
- Make it simple: **one loop, 6 layers max, finish it.**

---

## 9. 🎯 EXERCISE (Study 01)

Do it on paper (or in a text file). Answers are at the end, no peeking! ;)

**Part A — Scales**
1. Write the notes of **A natural minor**. Then write **A Dorian** and **A Phrygian**.
2. Which single note changes between A natural minor and A Dorian? Which between natural minor and Phrygian? Say in one sentence how each *feels*.
3. Write the **minor pentatonic in A**.

**Part B — Chords**
4. Which of these chords belongs to A natural minor? `Am7 · Fmaj7 · Dm7 · E major · Bbmaj7`  (careful: one belongs to a *different* mode, and one is borrowed).
5. Build **Am9** (hint: A C E G + one more note).
6. Which chord from the list creates a "Phrygian menace" feeling? Why?

**Part C — Ideas**
7. List **3 things that make music feel dark** and **3 things that make it feel liminal**.
8. Why is "calm" possible in DnB if the BPM is ~174? (Give 2 techniques.)
9. You have a chain "clink" sample. Describe **3 ways** you could use it in the track, and **how you'd make it sound distant**.

**Part D — Mini-composition (on paper)**
10. Design a **4-bar chord loop** in A minor using only 2 or 3 chords; write the chord names and say how many bars each lasts. Then name which scale you'd use for a 5-note melody over it.

**Part E — Listening homework (10 minutes)**
11. Listen to one track each: Photek – *Ni-Ten-Ichi-Ryu*, Goldie – *Inner City Life*, LTJ Bukem – *Horizons*. For each, write: (a) what the drums do, (b) what the bass does, (c) what is *not* there. Tell me what you hear and we'll compare!

<details>
<summary>✅ Answer key (open after trying)</summary>

1. A natural minor: **A B C D E F G**. Dorian: **A B C D E F# G**. Phrygian: **A Bb C D E F G**.
2. Natural minor→Dorian: **F → F#** (6th raised) → warmer, calmer, a little hopeful. Natural minor→Phrygian: **B → Bb** (2nd lowered) → darker, ancient, menacing.
3. **A C D E G**.
4. In A natural minor: **Am7, Fmaj7, Dm7**. `E major` is borrowed from harmonic minor (has G#). `Bbmaj7` is Phrygian (♭II), not in natural minor.
5. **A C E G B** (adds the 9th = B).
6. **Bbmaj7** — the ♭II chord, a semitone above the root, creates a "something watching you" tension.
7. Dark (any 3): minor/Phrygian notes, low register, dissonance, dark/muffled timbre, slow/sustained, reverb/space, no resolution. Liminal (any 3): static harmony/drone, ambiguous (sus / no 3rd) chords, lo-fi/old textures, lots of space, distant sounds, unresolved loops, sparse simple melody.
8. Half-time drums (feels like ~87 BPM); slow chord changes (every 2–4 bars); sparse drums/few hits; soft, filtered sounds; lots of space.
9. e.g. hi-hat/shaker rhythm from chopped clinks; tuned to A/C/E as a "bell" melody; stretched into a pad. Distance = low-pass filter, reverb (long tail), delay, lower volume, keep it rhythmic.
10. Example: `Am7` (2 bars) → `Fmaj7` (2 bars). Melody: A minor pentatonic (A C D E G). Any sensible 2–3 chord loop is fine as long as chords are in A minor (or intentionally borrowed ♭II/D7).
11. No wrong answer — we'll discuss! (Typical: sparse but sharp drums, deep rolling bass, pads/strings/Rhodes, lots of space and unfilled gaps.)

</details>

---

## 10. Next steps (for later sessions)

- [ ] Decide project specifics: key, BPM, length, loop structure.
- [ ] REAPER basics: project setup, tracks, MIDI/piano roll, audio items, FX chain.
- [ ] Free instruments/plugins & building our own sounds (sampler + recorded/library sounds).
- [ ] Sound design: chains, swords, footsteps → musical instruments; "distance" FX chain.
- [ ] Mixing basics for background music + exporting a seamless loop.

*Folders:* `01-studies` (notes) · `02-projects/mmo-dark-fantasy-dnb` (REAPER project) · `03-samples-and-sfx` (sounds).
