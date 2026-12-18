# 🎛️ $\textcolor{#ff2e93}{\textsf{REAPER:}}$ $\textcolor{#ff8a00}{\textsf{NATIVE}}$ $\textcolor{#f5b700}{\textsf{TOOLS}}$ $\textcolor{#2ecc40}{\textsf{AND}}$ $\textcolor{#00b8d9}{\textsf{TIPS}}$ 🎛️

[⬅️ Previous: chains and SFX](07-chains-and-sfx-as-music.md) · [🏠 Theory: scales](01-music-theory-dark-calm-dnb.md) · [🎸 Ukulele](02-ukulele-scales-and-chords.md) · [Next: instruments to install ➡️](09-instruments-and-plugins-to-install.md)

`2026-12-18` · REAPER v7.86 (the current version on reaper.fm when I checked) · Windows 10 · Not a full course: you will watch a video for the basics. This file is the **map**: which tools matter, how to use them well, and which ones *our project* needs.

> ⚠️ I wrote button names and menu paths from my knowledge of REAPER. Menus move between versions, so if something isn't where I say, use REAPER's **Actions list** (press `?` in the main window) and search for the name. Tell me what you see and I'll correct the file.

**Official links:** [REAPER website](https://www.reaper.fm/) · [Download page](https://www.reaper.fm/download.php) · [User Guide (free PDF)](https://www.reaper.fm/userguide.php) · [Docs for the built-in ReaPlugs effects](https://www.reaper.fm/reaplugs/)

---

## ✅ $\textcolor{#ff4fd8}{\textsf{1.}}$ $\textcolor{#a020f0}{\textsf{First-time}}$ $\textcolor{#3d5afe}{\textsf{setup}}$ $\textcolor{#00b8d9}{\textsf{checklist}}$ ✅

1. **Audio device:** `Options > Preferences > Audio > Device`. If you have an audio interface, pick its ASIO driver. If not, try WASAPI. Use a bigger buffer (for example 512 samples) while mixing, smaller while recording.
2. **Plug-in folder:** `Options > Preferences > Plug-ins > VST`. Add the VST3 folder (usually `C:\Program Files\Common Files\VST3`) and click **Re-scan**. (See the instruments file.)
3. **Auto-save:** in Preferences, look in the *Project* section for the auto-save options and turn them on.
4. **Project settings** (`Alt+Enter` or the Project settings button): sample rate **44100 or 48000 Hz** (ask the game team if they need one; if unknown, use 48000), WAV **24-bit** for masters.
5. **Folder habit:** save every project inside `D:\music work\02-projects\mmo-dark-fantasy-dnb`, and turn on *copy media to project folder* so sounds don't go missing.
6. **Save versions:** `File > Save project as...` with names like `chain-loop-v001`, `v002`. Save often with `Ctrl+S`.

---

## 📘 $\textcolor{#ff4fd8}{\textsf{2.}}$ $\textcolor{#a020f0}{\textsf{Five}}$ $\textcolor{#3d5afe}{\textsf{words}}$ $\textcolor{#00b8d9}{\textsf{to}}$ $\textcolor{#1de9b6}{\textsf{know}}$ 📘

| Word | Meaning |
|---|---|
| $\textcolor{#ff2e93}{\textsf{Track}}$ | a horizontal lane; holds items and effects |
| $\textcolor{#ff8a00}{\textsf{Item}}$ | a piece of audio or MIDI placed on a track |
| $\textcolor{#00b8d9}{\textsf{FX chain}}$ | plug-ins on a track, played from top to bottom |
| $\textcolor{#a020f0}{\textsf{Send / bus}}$ | a route from a track to another track (for shared reverb) |
| $\textcolor{#2ecc40}{\textsf{Render}}$ | export your project to a WAV file |

---

## 🧰 $\textcolor{#ff4fd8}{\textsf{3.}}$ $\textcolor{#a020f0}{\textsf{The}}$ $\textcolor{#3d5afe}{\textsf{tools}}$ $\textcolor{#00b8d9}{\textsf{that}}$ $\textcolor{#1de9b6}{\textsf{matter}}$ $\textcolor{#ff4fd8}{\textsf{(and}}$ $\textcolor{#a020f0}{\textsf{how}}$ $\textcolor{#3d5afe}{\textsf{to}}$ $\textcolor{#00b8d9}{\textsf{use}}$ $\textcolor{#1de9b6}{\textsf{them}}$ $\textcolor{#ff4fd8}{\textsf{well)}}$ 🧰

| Tool | What it does | Tips for a good job | Our use |
|---|---|---|---|
| $\textcolor{#ff2e93}{\textsf{MIDI item + piano roll}}$ | Write notes for synths. Insert a MIDI item on a track, double-click to open the editor. | Use the key/scale settings in the MIDI editor's Options menu to show only A minor notes. Keep notes quantized to a 1/16 grid. Use low velocity for soft sounds. | pad chords, melody, bass notes |
| $\textcolor{#ff8a00}{\textsf{Grid and snap}}$ | Makes items and notes land exactly on the beat. | Set the grid to 1/16. Precise timing is the **Photek** part of our sound. Turn snap off only for ghost-note feel. | tight drums |
| $\textcolor{#00b8d9}{\textsf{ReaSynth}}$ | Simple built-in synth. | Sine wave = clean sub-bass. Low-pass it in ReaEQ. | sub-bass |
| $\textcolor{#a020f0}{\textsf{ReaSamplOmatic5000 (RS5K)}}$ | Native **sampler**: drop an audio file on it, play it from MIDI. | Turn on pitch by note, set the note range, short release for hits. Make one track per sound (chain hit, footstep). | chain hat, footstep kick and bass |
| $\textcolor{#2ecc40}{\textsf{Media Explorer}}$ | Browse and audition samples at project tempo (open with `Ctrl+Alt+X`). | Tick the options to match tempo and pitch while auditioning. Put your sample folder in it. | finding sounds |
| $\textcolor{#f5b700}{\textsf{Item properties (F2)}}$ | Set pitch (semitones and cents), playback rate, fades. | Change pitch **by cents** to tune a chain to A minor (study 07). Add small fades on every item to avoid clicks. | tuning sounds |
| $\textcolor{#1de9b6}{\textsf{ReaEQ}}$ | Equalizer: cut or boost frequencies. | High-pass the chain below about 200 Hz, low-pass to make things distant. Cut, don't boost, when unsure. | distance, clean mix |
| $\textcolor{#3d5afe}{\textsf{ReaVerb}}$ | Reverb (can load impulse responses). | Use it on a **send track**, 100% wet, shared by everything. Long tail for far sounds. | space |
| $\textcolor{#ff1744}{\textsf{ReaDelay}}$ | Echo. | Quiet, filtered repeats. Time-sync it to the tempo (for example dotted 1/8). | distant chain echo |
| $\textcolor{#ff4fd8}{\textsf{ReaComp / ReaXcomp}}$ | Compressor (single band / multiband). | Gentle settings, small gain reduction. Keep dynamics soft. | glue, control |
| $\textcolor{#ff2e93}{\textsf{ReaPitch}}$ | Pitch shifter. | Shift a footstep down 12-24 semitones for a boom. | bass hits |
| $\textcolor{#ff8a00}{\textsf{ReaTune}}$ | Tuner / pitch detector. | Play a sound through it to read its pitch, then shift it. | tune chains |
| $\textcolor{#00b8d9}{\textsf{ReaLimit}}$ | Limiter on the master. | Protect the ceiling at about -1 dB. Do not squash the track. | final safety |
| $\textcolor{#a020f0}{\textsf{Envelopes (automation)}}$ | Draw changes over time (volume, filter...). | Slow filter opens for a gentle start, fade-outs for a soft end. | smooth intro and outro |
| $\textcolor{#2ecc40}{\textsf{Regions and render}}$ | Mark the loop and export it (`Ctrl+Alt+R` or File menu > Render). | Use the **Tail** option so reverb isn't cut off. See section 6 for loops. | export |

**Also native, worth knowing later:** ReaGate, ReaFIR (noise removal and spectrum), stretch markers (bend timing), take FX vs track FX, track templates, the JS effects (search the FX browser for *loudness meter*).

---

## 🏰 $\textcolor{#ff4fd8}{\textsf{4.}}$ $\textcolor{#a020f0}{\textsf{Our}}$ $\textcolor{#3d5afe}{\textsf{project:}}$ $\textcolor{#00b8d9}{\textsf{which}}$ $\textcolor{#1de9b6}{\textsf{native}}$ $\textcolor{#ff4fd8}{\textsf{tools}}$ $\textcolor{#a020f0}{\textsf{for}}$ $\textcolor{#3d5afe}{\textsf{which}}$ $\textcolor{#00b8d9}{\textsf{layer}}$ 🏰

| Layer | Native tool(s) | Notes |
|---|---|---|
| $\textcolor{#ff2e93}{\textsf{Drums (Photek-precise)}}$ | RS5K or Media Explorer + grid | Chopped break or own sounds; 16-step grid, few hits, ghost notes, empty bars |
| $\textcolor{#a020f0}{\textsf{Sub-bass}}$ | ReaSynth (sine) + ReaEQ | One note per bar (A, F) |
| $\textcolor{#ff8a00}{\textsf{Chain / footstep bass}}$ | RS5K + ReaPitch + ReaEQ | Footstep pitched down, layered **under or over a sine** so the note stays in tune |
| $\textcolor{#00b8d9}{\textsf{Pad (digital medieval)}}$ | (plug-in, see instruments file) + ReaEQ + ReaVerb | Low-pass for lo-fi; send to the reverb |
| $\textcolor{#f5b700}{\textsf{Melody}}$ | (plug-in) + ReaDelay | 4-6 notes, long rests |
| $\textcolor{#1de9b6}{\textsf{Texture}}$ | audio item + ReaEQ | Looped room tone or wind, very quiet |
| $\textcolor{#ff1744}{\textsf{Distant sounds}}$ | RS5K + the distance chain below | Chain clink every 8 bars |
| $\textcolor{#3d5afe}{\textsf{Master}}$ | ReaLimit + loudness meter | Peaks below about -1 dB |

### 🌫️ $\textcolor{#a020f0}{\textsf{The}}$ $\textcolor{#3d5afe}{\textsf{distance}}$ $\textcolor{#00b8d9}{\textsf{chain}}$ $\textcolor{#a020f0}{\textsf{(save}}$ $\textcolor{#3d5afe}{\textsf{it}}$ $\textcolor{#00b8d9}{\textsf{as}}$ $\textcolor{#a020f0}{\textsf{a}}$ $\textcolor{#3d5afe}{\textsf{track}}$ $\textcolor{#00b8d9}{\textsf{template)}}$ 🌫️

```text
[ sound ]  ->  ReaEQ     high-pass ~200 Hz, low-pass ~2.5-6 kHz
            ->  ReaPitch  (optional, tune to the key)
            ->  ReaDelay  quiet, filtered echoes
            ->  send to a REVERB track (ReaVerb, 100% wet, long tail)
            ->  volume: lower until you barely notice it
```

---

## 💡 $\textcolor{#ff4fd8}{\textsf{5.}}$ $\textcolor{#a020f0}{\textsf{Tips}}$ $\textcolor{#3d5afe}{\textsf{for}}$ $\textcolor{#00b8d9}{\textsf{a}}$ $\textcolor{#1de9b6}{\textsf{good}}$ $\textcolor{#ff4fd8}{\textsf{job}}$ 💡

- $\textcolor{#00b8d9}{\textsf{Name and color every track}}$: Use the same colors as our notes, for example pink for bass. You'll find things in seconds.
- $\textcolor{#00b8d9}{\textsf{One thing at a time}}$: Change one setting, listen, then continue. Don't tweak five things together.
- $\textcolor{#00b8d9}{\textsf{Reverb on a send, not on every track}}$: Less CPU and a more natural, shared space.
- $\textcolor{#00b8d9}{\textsf{Cut before you boost}}$: Remove what you don't need (low rumble, harsh highs) before adding anything.
- $\textcolor{#00b8d9}{\textsf{Mix quietly}}$: Low volume shows what really stands out. Check also on headphones and speakers.
- $\textcolor{#00b8d9}{\textsf{Leave headroom}}$: Master peaks below about -6 dB while working; limiter ceiling about -1 dB when exporting.
- $\textcolor{#00b8d9}{\textsf{Markers for sections}}$: Mark Intro, Build, Middle, Outro, so you can jump around.
- $\textcolor{#00b8d9}{\textsf{Reference track}}$: Put a track you like on a muted track and compare the *space and volume* (not the notes).
- $\textcolor{#00b8d9}{\textsf{Save templates}}$: Save the distance chain and your drum layout as track templates.
- $\textcolor{#00b8d9}{\textsf{Take breaks}}$: Fresh ears find problems faster than long sessions.

---

## 🔁 $\textcolor{#ff4fd8}{\textsf{6.}}$ $\textcolor{#a020f0}{\textsf{Making}}$ $\textcolor{#3d5afe}{\textsf{a}}$ $\textcolor{#00b8d9}{\textsf{seamless}}$ $\textcolor{#1de9b6}{\textsf{loop}}$ $\textcolor{#ff4fd8}{\textsf{(concept)}}$ 🔁

1. Set the loop region exactly on bar lines (for example bars 1-97).
2. Render with a **tail** so the last reverb rings out.
3. The trick: the end's tail should *overlap* the start. The easy way: render the loop played **three times in a row**, then cut the **middle** repeat; it already contains the tail of the previous pass.
4. Check by playing the exported WAV on repeat. Can you hear the seam? If yes, we fix it together.

(We'll practice this in the export lesson.)

---

## 🎓 $\textcolor{#ff4fd8}{\textsf{7.}}$ $\textcolor{#a020f0}{\textsf{How}}$ $\textcolor{#3d5afe}{\textsf{to}}$ $\textcolor{#00b8d9}{\textsf{learn}}$ $\textcolor{#1de9b6}{\textsf{it}}$ 🎓

- Read the first chapters of the [User Guide](https://www.reaper.fm/userguide.php): it's free and official.
- Watch a beginner series on YouTube (search "REAPER tutorial for beginners"; I know *Kenny Gioia's* REAPER 101 series is popular, but I haven't checked its current state, so pick any recent one).
- Practice with tiny labs, below.

### 🧪 $\textcolor{#a020f0}{\textsf{Mini}}$ $\textcolor{#3d5afe}{\textsf{labs}}$ $\textcolor{#00b8d9}{\textsf{(15}}$ $\textcolor{#a020f0}{\textsf{minutes}}$ $\textcolor{#3d5afe}{\textsf{each)}}$ 🧪

| Lab | Do this | You learned |
|---|---|---|
| $\textcolor{#ff2e93}{\textsf{1}}$ | New project, tempo 174. Add a track with ReaSynth. Draw an `A` note (A1-A2) per bar in a MIDI item. | tracks, MIDI, tempo |
| $\textcolor{#ff8a00}{\textsf{2}}$ | Add RS5K, drop one sound, program the half-time grid (kick on 1, snare on 3). | sampler, grid |
| $\textcolor{#00b8d9}{\textsf{3}}$ | Make a reverb send. Send the drums and the pad to it. | buses |
| $\textcolor{#a020f0}{\textsf{4}}$ | Fade-in the intro with an envelope. Render a WAV with a tail. | automation, render |

---

## 📝 $\textcolor{#ff2e93}{\textsf{8.}}$ $\textcolor{#ff8a00}{\textsf{Cheat}}$ $\textcolor{#f5b700}{\textsf{sheet}}$ 📝

- `Space` play/stop · `Ctrl+S` save · `Ctrl+Z` undo · `?` search all actions · `F2` item properties · `Ctrl+Alt+X` Media Explorer · `Ctrl+Alt+R` render.
- Sounds: ReaSynth (sub), RS5K (samples), ReaEQ, ReaVerb on a send, ReaDelay, ReaPitch/ReaTune, ReaLimit.
- Photek feel = tight grid, few hits, empty space. Digital medieval = lo-fi pads and bells (next file).

---

## 🎯 $\textcolor{#ff2e93}{\textsf{Exercise}}$ $\textcolor{#ff8a00}{\textsf{(saved}}$ $\textcolor{#f5b700}{\textsf{for}}$ $\textcolor{#2ecc40}{\textsf{the}}$ $\textcolor{#00b8d9}{\textsf{END)}}$ 🎯

1. Name 4 native tools and one job for each in our project.
2. Why use one reverb send instead of a reverb on each track?
3. How do you tune a chain clink to the key in REAPER?
4. What does the Tail option do when rendering?

<details>
<summary>✅ Answers</summary>

1. e.g. ReaSynth = sub-bass, RS5K = chain hits, ReaEQ = distance, ReaVerb = space.
2. Less CPU and everything sits in the same room.
3. Find its pitch (ReaTune), then change the item's pitch in semitones/cents (F2) or use ReaPitch.
4. It keeps the reverb/delay ring-out at the end instead of cutting it.

</details>

[⬅️ Previous: chains and SFX](07-chains-and-sfx-as-music.md) · [🏠 Theory: scales](01-music-theory-dark-calm-dnb.md) · [🎸 Ukulele](02-ukulele-scales-and-chords.md) · [Next: instruments to install ➡️](09-instruments-and-plugins-to-install.md)
