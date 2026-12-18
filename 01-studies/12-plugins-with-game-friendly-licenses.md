# ⚖️ $\textcolor{#ff2e93}{\textsf{PLUG-INS}}$ $\textcolor{#ff8a00}{\textsf{WITH}}$ $\textcolor{#f5b700}{\textsf{GAME-FRIENDLY}}$ $\textcolor{#2ecc40}{\textsf{LICENSES}}$ ⚖️

[⬅️ Previous: your own sound effects](11-creating-your-own-sound-effects.md) · [🏠 Theory: scales](01-music-theory-dark-calm-dnb.md) · [🎸 Ukulele](02-ukulele-scales-and-chords.md) · [Index ➡️](00-index.md)

`2026-12-18` · Goal: only use tools whose licenses let you **sell or release a game that contains music made with them**.

> ⚠️ **I am not a lawyer.** Below I report what I **actually read** on the official pages on 2026-12-18, and I mark what I could **not** verify. Licenses change, so re-read the page before you rely on it, and ask the game team if the game will earn money.

---

## ❓ $\textcolor{#ff4fd8}{\textsf{1.}}$ $\textcolor{#a020f0}{\textsf{The}}$ $\textcolor{#3d5afe}{\textsf{5}}$ $\textcolor{#00b8d9}{\textsf{questions}}$ $\textcolor{#1de9b6}{\textsf{for}}$ $\textcolor{#ff4fd8}{\textsf{any}}$ $\textcolor{#a020f0}{\textsf{plug-in}}$ ❓

1. **Can I use the sounds it makes in a commercial product** (a game)? This is the main one.
2. **Is the free version limited to personal or non-commercial use?** (a common trap)
3. **Do I need to give credit?**
4. **Are the presets, samples or sound banks that come with it covered too**, or do they have their own license?
5. **Will I ship the plug-in itself** in the game? (You won't: only the exported audio goes in the game.)

**Good news about open-source (GPL) plug-ins:** the GPL license covers the *software*, not the music you make with it. Your exported track is yours. It would only matter if you shipped the plug-in's code in your game, and you won't.

Legend: $\textcolor{#2ecc40}{\textsf{✅ verified}}$ = I read the license · $\textcolor{#f5b700}{\textsf{🔎 check}}$ = freeware where I could **not** read the terms · $\textcolor{#ff1744}{\textsf{❌ avoid}}$ = not suitable.

---

## 🎛️ $\textcolor{#ff4fd8}{\textsf{2.}}$ $\textcolor{#a020f0}{\textsf{REAPER}}$ $\textcolor{#3d5afe}{\textsf{itself}}$ $\textcolor{#00b8d9}{\textsf{(read}}$ $\textcolor{#1de9b6}{\textsf{this}}$ $\textcolor{#ff4fd8}{\textsf{first!)}}$ 🎛️

From REAPER's [purchase page](https://www.reaper.fm/purchase.php) (read 2026-12-18):

| Fact | Details |
|---|---|
| Evaluation | 60 days free with full functionality |
| Discounted license | **$60**, for individuals or businesses using REAPER commercially **if yearly gross revenue does not exceed USD $20,000** |
| Commercial license | **$225**, otherwise |
| Built-in ReaPlugs | ReaEQ, ReaVerb, ReaSynth, RS5K and the other effects come **with REAPER**, so they fall under the same license |

**For you:** after the 60-day evaluation, buy the license that matches your situation. If a game with your music earns money, check the revenue rule on that page.

---

## ✅ $\textcolor{#ff4fd8}{\textsf{3.}}$ $\textcolor{#a020f0}{\textsf{Verified}}$ $\textcolor{#3d5afe}{\textsf{plug-ins}}$ $\textcolor{#00b8d9}{\textsf{and}}$ $\textcolor{#1de9b6}{\textsf{tools}}$ ✅

| Plug-in | Use in our project | License (what I read) | Link |
|---|---|---|---|
| $\textcolor{#ff2e93}{\textsf{Surge XT}}$ | pads, sub, textures | software: **GPL-3.0** (GitHub license field). Factory presets: I could **not** confirm their license, so make your own edits of presets | [github.com/surge-synthesizer/surge](https://github.com/surge-synthesizer/surge) |
| $\textcolor{#a020f0}{\textsf{Dexed}}$ | digital bells, flutes (FM) | software: **GPL-3.0**. The DX7 **patch banks you load** have their own owners: use banks with a clear license, or make your own patches | [github.com/asb2m10/dexed](https://github.com/asb2m10/dexed) |
| $\textcolor{#00b8d9}{\textsf{Vital}}$ | pads, bass, textures | Its EULA (vital.audio/eula) says the software can be used for **commercial or non-commercial music** without permission. You may **not redistribute** its unaltered presets, wavetables or samples | [vital.audio/eula](https://vital.audio/eula) |
| $\textcolor{#1de9b6}{\textsf{sfizz}}$ | plays SFZ instruments | **BSD-2-Clause** (permissive). The *instrument files* you load have their own licenses | [github.com/sfztools/sfizz](https://github.com/sfztools/sfizz) |
| $\textcolor{#3d5afe}{\textsf{Dragonfly Reverb}}$ | room, hall, plate | **GPL-3.0** | [github.com/michaelwillis/dragonfly-reverb](https://github.com/michaelwillis/dragonfly-reverb) |
| $\textcolor{#ff8a00}{\textsf{CHOW Tape Model}}$ | tape wobble, lo-fi age | **GPL-3.0** (Windows installer on its Releases page; last release 2023) | [github.com/jatinchowdhury18/AnalogTapeModel](https://github.com/jatinchowdhury18/AnalogTapeModel) |
| $\textcolor{#f5b700}{\textsf{Airwindows plug-ins}}$ | dozens of free effects (tape, vinyl, saturation...) | **MIT** (the GitHub license field). Very permissive | [github.com/airwindows/airwindows](https://github.com/airwindows/airwindows) and [airwindows.com](https://www.airwindows.com/) * |
| $\textcolor{#2ecc40}{\textsf{PaulXStretch}}$ | stretching sounds into pads | **GPL-3.0** with an App Store exception (its README) | [github.com/essej/paulxstretch](https://github.com/essej/paulxstretch) |
| $\textcolor{#ff4fd8}{\textsf{juicysfplugin}}$ | plays .sf2 soundfonts | **GPL-3.0**. (Older release, 2022) | [github.com/Birch-san/juicysfplugin](https://github.com/Birch-san/juicysfplugin) |

\* a few sites block automatic checks: open them in your browser.

---

## 🔎 $\textcolor{#ff4fd8}{\textsf{4.}}$ $\textcolor{#a020f0}{\textsf{Freeware:}}$ $\textcolor{#3d5afe}{\textsf{check}}$ $\textcolor{#00b8d9}{\textsf{the}}$ $\textcolor{#1de9b6}{\textsf{terms}}$ $\textcolor{#ff4fd8}{\textsf{yourself}}$ 🔎

These are free to download, but I **could not read** their license text from here. Many freeware EULAs allow commercial music, and a few don't. Open the EULA and look for the words *commercial* and *personal use*.

| Plug-in | What to check | Link |
|---|---|---|
| $\textcolor{#f5b700}{\textsf{Valhalla Supermassive}}$ | freeware reverb/delay: does the EULA allow commercial use of the audio? | [valhalladsp.com](https://valhalladsp.com/shop/reverb/valhalla-supermassive/) * |
| $\textcolor{#f5b700}{\textsf{TDR Nova}}$ | freeware EQ: the site's general terms speak of *personal non-commercial* use for the **website material**; read the plug-in's own EULA with the download | [tokyodawn.net/tdr-nova](https://www.tokyodawn.net/tdr-nova/) |
| $\textcolor{#f5b700}{\textsf{Spitfire LABS}}$ | free instruments: read the EULA in the Spitfire app | [labs.spitfireaudio.com](https://labs.spitfireaudio.com/) |
| $\textcolor{#f5b700}{\textsf{Decent Sampler (player)}}$ | the player is free; check its EULA with the installer | [decentsamples.com](https://www.decentsamples.com/product/decent-sampler-plugin/) |
| $\textcolor{#f5b700}{\textsf{Youlean Loudness Meter}}$ | a measuring tool (it doesn't touch your audio), so low risk; the site has an EULA page | [youlean.co](https://youlean.co/youlean-loudness-meter/) |
| $\textcolor{#f5b700}{\textsf{GeneralUser GS soundfont}}$ | the author's page has the license: read it before using the sounds in a game | [schristiancollins.com](https://www.schristiancollins.com/generaluser.php) |
| $\textcolor{#f5b700}{\textsf{Pianobook instruments}}$ | **each instrument has its own license** | [pianobook.co.uk](https://www.pianobook.co.uk/) |

$\textcolor{#ff1744}{\textsf{❌ Removed from my earlier list:}}$ **Sitala**. Its page says the current release now **requires a paid license** (only the old version is free), so I no longer recommend it as a free option.

---

## 🧩 $\textcolor{#ff4fd8}{\textsf{5.}}$ $\textcolor{#a020f0}{\textsf{Sounds,}}$ $\textcolor{#3d5afe}{\textsf{presets}}$ $\textcolor{#00b8d9}{\textsf{and}}$ $\textcolor{#1de9b6}{\textsf{banks}}$ $\textcolor{#ff4fd8}{\textsf{are}}$ $\textcolor{#a020f0}{\textsf{a}}$ $\textcolor{#3d5afe}{\textsf{separate}}$ $\textcolor{#00b8d9}{\textsf{license}}$ 🧩

| Thing | Rule |
|---|---|
| $\textcolor{#ff2e93}{\textsf{Plug-in presets}}$ | may belong to the plug-in or to a preset author; some forbid *redistributing* them. **Tweak them into your own patches** |
| $\textcolor{#ff8a00}{\textsf{Sample packs / loops}}$ | read the license: royalty-free is not always the same as game-ready |
| $\textcolor{#00b8d9}{\textsf{DX7 patch banks / soundfonts}}$ | own license each time |
| $\textcolor{#a020f0}{\textsf{Freesound.org sounds}}$ | each sound is CC0, CC-BY (credit needed) or non-commercial (**not allowed**) |
| $\textcolor{#2ecc40}{\textsf{Your own recordings}}$ | no problem: you own them |

---

## 🛡️ $\textcolor{#ff4fd8}{\textsf{6.}}$ $\textcolor{#a020f0}{\textsf{Safe}}$ $\textcolor{#3d5afe}{\textsf{starter}}$ $\textcolor{#00b8d9}{\textsf{kit}}$ $\textcolor{#1de9b6}{\textsf{for}}$ $\textcolor{#ff4fd8}{\textsf{a}}$ $\textcolor{#a020f0}{\textsf{game}}$ 🛡️

| # | Install / use | Why |
|---|---|---|
| 1 | $\textcolor{#00b8d9}{\textsf{REAPER + its built-in ReaPlugs (with a proper license)}}$ | no extra license to track |
| 2 | $\textcolor{#00b8d9}{\textsf{Surge XT (make your own patches)}}$ | GPL software, powerful |
| 3 | $\textcolor{#00b8d9}{\textsf{Dexed (your own patches)}}$ | GPL software; digital bells |
| 4 | $\textcolor{#00b8d9}{\textsf{sfizz + your own recorded instruments}}$ | BSD, plays what you make |
| 5 | $\textcolor{#00b8d9}{\textsf{Dragonfly Reverb, CHOW Tape Model, Airwindows}}$ | open-source effects |
| 6 | $\textcolor{#00b8d9}{\textsf{Vital (optional)}}$ | EULA allows commercial music |

**Biggest safety trick:** build the instruments from **your own recordings** (study 10 and 11). No license worries at all.

---

## 📒 $\textcolor{#ff4fd8}{\textsf{7.}}$ $\textcolor{#a020f0}{\textsf{Keep}}$ $\textcolor{#3d5afe}{\textsf{a}}$ $\textcolor{#00b8d9}{\textsf{license}}$ $\textcolor{#1de9b6}{\textsf{log}}$ 📒

Make a table and update it when you install or use anything. A template is saved here:

`D:\music work\02-projects\mmo-dark-fantasy-dnb\license-log.md`

Columns: **Name · Version · Where from · License · Commercial OK? · Credit needed? · Date checked**. Save a screenshot or a copy of the license text next to the file.

---

## 📝 $\textcolor{#ff2e93}{\textsf{8.}}$ $\textcolor{#ff8a00}{\textsf{Cheat}}$ $\textcolor{#f5b700}{\textsf{sheet}}$ 📝

- GPL = the **software** is GPL, **your music is yours**. Don't put plug-in files in the game.
- Check the license of presets, samples and banks **separately**.
- REAPER: 60-day trial, then $60 (revenue up to $20,000/year) or $225.
- Freeware is not always free for commercial use: read the EULA.
- Your own recordings = safest.
- Keep a license log.

---

## 🎯 $\textcolor{#ff2e93}{\textsf{Exercise}}$ $\textcolor{#ff8a00}{\textsf{(saved}}$ $\textcolor{#f5b700}{\textsf{for}}$ $\textcolor{#2ecc40}{\textsf{the}}$ $\textcolor{#00b8d9}{\textsf{END)}}$ 🎯

1. What are the five license questions?
2. Does the GPL license of Surge XT stop you from selling a game with music made in it?
3. Why is a preset separate from the plug-in's license?
4. Which license does REAPER require if a game with your music earns $50,000 a year?
5. Why is Sitala no longer on the free list?

<details>
<summary>✅ Answers</summary>

1. Commercial use, personal-only trap, credit, presets/samples covered, shipping the plug-in.
2. No: the GPL covers the software, not the audio you export (but check its presets).
3. Presets may be made and owned by someone else with different rules.
4. The commercial license ($225) if the yearly gross revenue of your use is above $20,000: confirm on the REAPER page.
5. Its current release requires a paid license; only the old version is free.

</details>

[⬅️ Previous: your own sound effects](11-creating-your-own-sound-effects.md) · [🏠 Theory: scales](01-music-theory-dark-calm-dnb.md) · [🎸 Ukulele](02-ukulele-scales-and-chords.md) · [Index ➡️](00-index.md)
