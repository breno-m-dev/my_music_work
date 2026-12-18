# 🪕 $\textcolor{#ff2e93}{\textsf{CREATING}}$ $\textcolor{#ff8a00}{\textsf{YOUR}}$ $\textcolor{#f5b700}{\textsf{OWN}}$ $\textcolor{#2ecc40}{\textsf{INSTRUMENTS}}$ $\textcolor{#00b8d9}{\textsf{FOR}}$ $\textcolor{#3d5afe}{\textsf{REAPER}}$ 🪕

[⬅️ Previous: instruments to install](09-instruments-and-plugins-to-install.md) · [🏠 Theory: scales](01-music-theory-dark-calm-dnb.md) · [🎸 Ukulele](02-ukulele-scales-and-chords.md) · [Next: your own sound effects ➡️](11-creating-your-own-sound-effects.md)

`2026-12-18` · REAPER v7.86 · Windows 10 · Goal: turn chains, footsteps, creaks and synth tones into **playable instruments** for our dark, calm, digital-medieval track.

> ⚠️ I describe REAPER and plug-in controls from my own knowledge and could not open them while writing. Control names may differ slightly. If something doesn't match, tell me what you see and I'll correct the file.

---

## 💡 $\textcolor{#ff4fd8}{\textsf{1.}}$ $\textcolor{#a020f0}{\textsf{What}}$ $\textcolor{#3d5afe}{\textsf{is}}$ $\textcolor{#00b8d9}{\textsf{an}}$ $\textcolor{#1de9b6}{\textsf{instrument?}}$ 💡

An instrument is something that **makes a sound when you send it a MIDI note**. There are two families:

| Family | How it works | Good for |
|---|---|---|
| $\textcolor{#ff2e93}{\textsf{Sampled}}$ | plays a **recording** at different pitches | chains, footsteps, creaks, flutes, bells |
| $\textcolor{#00b8d9}{\textsf{Synthesized}}$ | **generates** the sound with oscillators and filters | pads, sub-bass, reese bass, digital bells |

Four ways for us to make instruments, from easiest to hardest:

1. $\textcolor{#ff2e93}{\textsf{A sampler instrument in REAPER (RS5K)}}$: easiest, nothing to download.
2. $\textcolor{#ff8a00}{\textsf{A stretched or granular pad}}$ from a recording.
3. $\textcolor{#a020f0}{\textsf{A synth patch}}$ (Surge XT, Vital, Dexed).
4. $\textcolor{#00b8d9}{\textsf{A shareable sampler file}}$ (SFZ or Decent Sampler).

---

## 🎙️ $\textcolor{#ff4fd8}{\textsf{2.}}$ $\textcolor{#a020f0}{\textsf{Prepare}}$ $\textcolor{#3d5afe}{\textsf{the}}$ $\textcolor{#00b8d9}{\textsf{recording}}$ $\textcolor{#1de9b6}{\textsf{(do}}$ $\textcolor{#ff4fd8}{\textsf{this}}$ $\textcolor{#a020f0}{\textsf{first)}}$ 🎙️

1. **Pick one clean hit:** one clink, one footstep, no noise, no overlap.
2. **Trim** the start right at the hit and the end after it fades.
3. **Add tiny fades** (a few milliseconds) at both ends so there are no clicks.
4. **Check the pitch** with ReaTune or by ear on the uke (study 07, section 4).
5. **Name the file with its note:** `chain_clink_E4.wav`. Future you will thank you.
6. **Save it** in `D:\music work\03-samples-and-sfx\02-processed`.

---

## 🧩 $\textcolor{#ff4fd8}{\textsf{3.}}$ $\textcolor{#a020f0}{\textsf{Method}}$ $\textcolor{#3d5afe}{\textsf{A:}}$ $\textcolor{#00b8d9}{\textsf{instrument}}$ $\textcolor{#1de9b6}{\textsf{in}}$ $\textcolor{#ff4fd8}{\textsf{REAPER}}$ $\textcolor{#a020f0}{\textsf{with}}$ $\textcolor{#3d5afe}{\textsf{ReaSamplOmatic5000}}$ 🧩

RS5K is REAPER's built-in sampler. Steps:

1. Create a track. Open its FX and add **ReaSamplOmatic5000**.
2. Drag your audio file onto the RS5K window.
3. Set the **note range** to cover the keys you want (for example the A minor range C3 to C5).
4. Set the sample's **root note** (the note it really is, for example E4), so other keys pitch correctly. Look for *Pitch for start note* or the root-note setting.
5. For hits (chain clink): short release. For sustained sounds: longer release, and consider turning on looping.
6. Add a MIDI item, play the A minor pentatonic (A C D E G), and listen.
7. Fix problems with the **ADSR** (attack, decay, sustain, release) and a low-pass filter.

**Layering with several RS5K on one track:** add more RS5K instances with different samples. Give each a different note range or velocity range to make a drum kit, or play them together to make a thicker sound (for example footstep + sine sub).

**Layering in REAPER 7:** you can group instruments in an *FX container* to play them in parallel (check the FX window for the container option).

*Optional:* the ReaPack tool *ReaDrum Machine* builds sampler pads for you. Install [ReaPack](https://reapack.com/) first, then look for it in the package list.

---

## 🏰 $\textcolor{#ff4fd8}{\textsf{4.}}$ $\textcolor{#a020f0}{\textsf{Our}}$ $\textcolor{#3d5afe}{\textsf{instruments}}$ $\textcolor{#00b8d9}{\textsf{to}}$ $\textcolor{#1de9b6}{\textsf{build}}$ $\textcolor{#ff4fd8}{\textsf{(project}}$ $\textcolor{#a020f0}{\textsf{list)}}$ 🏰

| Instrument | Idea | How | Role |
|---|---|---|---|
| $\textcolor{#ff2e93}{\textsf{Chain Bell}}$ | A single tuned chain clink, played on the pentatonic. | Method A, root note matched; short release; reverb send | melody |
| $\textcolor{#ff8a00}{\textsf{Chain Hat}}$ | Soft chain hits on the off-beat. | RS5K with 2-3 different clinks, random-ish velocity | rhythm |
| $\textcolor{#a020f0}{\textsf{Footstep Bass}}$ | Footstep pitched way down, with a sine underneath. | RS5K + ReaPitch down 12-24 semitones + ReaSynth sine on the same note | bass |
| $\textcolor{#00b8d9}{\textsf{Creak Pad}}$ | A stretched wood or door creak. | Method B (stretched), low-pass, long attack and release | pad |
| $\textcolor{#f5b700}{\textsf{Sword Swell}}$ | A reversed sword shing as a riser. | Reverse the item, place it before the downbeat | transition |
| $\textcolor{#1de9b6}{\textsf{Wind Bed}}$ | A looped quiet wind or room tone. | Loop a clean 10-20 second piece with a crossfade | texture |

---

## 🌫️ $\textcolor{#ff4fd8}{\textsf{5.}}$ $\textcolor{#a020f0}{\textsf{Method}}$ $\textcolor{#3d5afe}{\textsf{B:}}$ $\textcolor{#00b8d9}{\textsf{stretched}}$ $\textcolor{#1de9b6}{\textsf{and}}$ $\textcolor{#ff4fd8}{\textsf{granular}}$ $\textcolor{#a020f0}{\textsf{pads}}$ 🌫️

Take any sound and stretch it **10x to 100x**. A short creak becomes a drone.

- In REAPER: item properties (`F2`), lower the **playback rate** with *Preserve pitch* on. Stretching a lot gives a grainy, ghostly sound. Both a perfect and a messy result can be beautiful.
- A free specialised plug-in: **PaulXStretch** ([github.com/essej/paulxstretch](https://github.com/essej/paulxstretch), Windows installer on its Releases page; its last release was in 2022, so it's older). It's made to stretch sounds into long evolving drones.
- Afterwards: low-pass it, add reverb, and **render the result** to a new file. Then use *that* file in RS5K as a pad instrument.
- **Tune it:** a stretched sound has a pitch too. Shift it to A (or a fifth, E).

---

## 🎛️ $\textcolor{#ff4fd8}{\textsf{6.}}$ $\textcolor{#a020f0}{\textsf{Method}}$ $\textcolor{#3d5afe}{\textsf{C:}}$ $\textcolor{#00b8d9}{\textsf{synth}}$ $\textcolor{#1de9b6}{\textsf{patches}}$ 🎛️

### 🏰 $\textcolor{#a020f0}{\textsf{Dungeon-synth}}$ $\textcolor{#3d5afe}{\textsf{pad}}$ $\textcolor{#00b8d9}{\textsf{(Surge}}$ $\textcolor{#a020f0}{\textsf{XT}}$ $\textcolor{#3d5afe}{\textsf{or}}$ $\textcolor{#00b8d9}{\textsf{Vital)}}$ 🏰

```text
Oscillators : 2 saw waves, detuned a little against each other
Filter      : low-pass, cutoff low (dull, lo-fi)
Amp envelope: slow attack (0.5-1 s), long release (2-4 s)
Effects     : gentle chorus, then reverb (or send to the reverb track)
Play       : Am7 -> Fmaj7, two bars each, soft velocity
```

### 🔔 $\textcolor{#a020f0}{\textsf{Digital}}$ $\textcolor{#3d5afe}{\textsf{bell}}$ $\textcolor{#00b8d9}{\textsf{(Dexed,}}$ $\textcolor{#a020f0}{\textsf{an}}$ $\textcolor{#3d5afe}{\textsf{FM}}$ $\textcolor{#00b8d9}{\textsf{synth)}}$ 🔔

FM synthesis uses one oscillator (the *modulator*) to bend another (the *carrier*). A common recipe for bell-like sounds is a modulator whose frequency ratio is **not** a whole number, with a fast-decaying envelope. The easy route: load a DX7 patch bank (they are small `.syx` files) and browse the "bell", "flute" and "glass" sounds, then edit the release and level.

### 🌑 $\textcolor{#a020f0}{\textsf{Sub-bass}}$ $\textcolor{#3d5afe}{\textsf{(ReaSynth}}$ $\textcolor{#00b8d9}{\textsf{or}}$ $\textcolor{#a020f0}{\textsf{Surge}}$ $\textcolor{#3d5afe}{\textsf{XT)}}$ 🌑

A single sine wave, long notes, low-pass at 150 Hz. That is the whole patch.

**Save your patches** using the plug-in's preset save, with names like `DS Pad - Am` or `Bell - Dexed`. In REAPER you can also save a whole track as a **track template**.

---

## 📦 $\textcolor{#ff4fd8}{\textsf{7.}}$ $\textcolor{#a020f0}{\textsf{Method}}$ $\textcolor{#3d5afe}{\textsf{D:}}$ $\textcolor{#00b8d9}{\textsf{sharing}}$ $\textcolor{#1de9b6}{\textsf{as}}$ $\textcolor{#ff4fd8}{\textsf{a}}$ $\textcolor{#a020f0}{\textsf{sampler}}$ $\textcolor{#3d5afe}{\textsf{instrument}}$ $\textcolor{#00b8d9}{\textsf{file}}$ 📦

Free players read small text files that point to your samples.

### 🧾 $\textcolor{#a020f0}{\textsf{SFZ}}$ $\textcolor{#3d5afe}{\textsf{(played}}$ $\textcolor{#00b8d9}{\textsf{by}}$ $\textcolor{#a020f0}{\textsf{sfizz)}}$ 🧾

```text
<region>
sample=chain_clink_E4.wav
lokey=0
hikey=127
pitch_keycenter=64
```

`pitch_keycenter=64` means the recording is the note **E4** (MIDI note 64). `lokey` and `hikey` set the key range. More about the format at [sfzformat.com](https://sfzformat.com/). Save the text as `chain.sfz` next to the WAV file and open it in sfizz.

### 🧾 $\textcolor{#a020f0}{\textsf{Decent}}$ $\textcolor{#3d5afe}{\textsf{Sampler}}$ $\textcolor{#00b8d9}{\textsf{(.dspreset)}}$ 🧾

```xml
<?xml version="1.0" encoding="UTF-8"?>
<DecentSampler minVersion="1.0.0">
  <groups>
    <group>
      <sample path="Samples/chain_clink_E4.wav" rootNote="64" loNote="0" hiNote="127" />
    </group>
  </groups>
</DecentSampler>
```

Put the WAV in a `Samples` folder next to the `.dspreset` file. I wrote this from memory of the format: check it against the [official format documentation](https://www.decentsamples.com/docs/format-documentation.html) and tell me if it fails to load.

Note: with one sample, high or low notes get **fast and chipmunk-like** or **slow and muddy**. Stay within about 12 semitones of the root, or add more recordings (next section).

---

## 🎹 $\textcolor{#ff4fd8}{\textsf{8.}}$ $\textcolor{#a020f0}{\textsf{Make}}$ $\textcolor{#3d5afe}{\textsf{it}}$ $\textcolor{#00b8d9}{\textsf{sound}}$ $\textcolor{#1de9b6}{\textsf{natural:}}$ $\textcolor{#ff4fd8}{\textsf{multi-sampling}}$ 🎹

If you can make the sound at different pitches (hit different chain lengths, drop different metal objects), record several and map each to a key zone:

```text
chain_low_A3.wav   -> keys  52-59   (root A3 = note 57)
chain_mid_D4.wav   -> keys  60-65   (root D4 = note 62)
chain_high_A4.wav  -> keys  66-80   (root A4 = note 69)
```

Also record soft and hard hits, and switch by **velocity**, for a living, less repetitive instrument. For our calm track, one or two samples are enough!

---

## 🧪 $\textcolor{#ff4fd8}{\textsf{9.}}$ $\textcolor{#a020f0}{\textsf{Test}}$ $\textcolor{#3d5afe}{\textsf{checklist}}$ 🧪

- [ ] Play A C D E G across two octaves: is it in tune with your uke?
- [ ] Play very soft and very hard notes: no clicks, no harshness?
- [ ] Hold a long note and release: does it end smoothly?
- [ ] Mute everything else: does it still feel dark and calm?
- [ ] Put it through the distance chain: does it sit far away?

---

## 📝 $\textcolor{#ff2e93}{\textsf{10.}}$ $\textcolor{#ff8a00}{\textsf{Cheat}}$ $\textcolor{#f5b700}{\textsf{sheet}}$ 📝

- Clean hit, trim, fade, tune, name with its note.
- RS5K = fastest instrument: drop sample, set range and root note, adjust the envelope.
- Stretch 10-100x for pads; render the result to a new file.
- Pads: two detuned saws, low-pass, slow attack. Bells: FM (Dexed). Sub: a sine.
- SFZ: `sample`, `lokey`, `hikey`, `pitch_keycenter`.
- Stay within about 12 semitones of the root note unless multi-sampled.

---

## 🎯 $\textcolor{#ff2e93}{\textsf{Exercise}}$ $\textcolor{#ff8a00}{\textsf{(saved}}$ $\textcolor{#f5b700}{\textsf{for}}$ $\textcolor{#2ecc40}{\textsf{the}}$ $\textcolor{#00b8d9}{\textsf{END)}}$ 🎯

1. Why is a sampled instrument's *root note* important?
2. Name the six project instruments and give each a role.
3. What does stretching a short creak 50x give you?
4. Write an SFZ region for `footstep_A2.wav` (A2 = MIDI note 45) covering all keys.

<details>
<summary>✅ Answers</summary>

1. It tells the sampler the real pitch of the recording so that other keys are shifted correctly (in tune).
2. Chain Bell (melody), Chain Hat (rhythm), Footstep Bass (bass), Creak Pad (pad), Sword Swell (transition), Wind Bed (texture).
3. A long grainy drone, usable as a pad.
4. `<region> sample=footstep_A2.wav lokey=0 hikey=127 pitch_keycenter=45`

</details>

[⬅️ Previous: instruments to install](09-instruments-and-plugins-to-install.md) · [🏠 Theory: scales](01-music-theory-dark-calm-dnb.md) · [🎸 Ukulele](02-ukulele-scales-and-chords.md) · [Next: your own sound effects ➡️](11-creating-your-own-sound-effects.md)
