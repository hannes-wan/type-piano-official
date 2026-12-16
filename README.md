# Type Piano — Free 88-Key Virtual Piano App for Computer & MIDI Keyboards

<div align="center">

<h3>Play a sampled grand piano on your QWERTY keyboard or USB MIDI controller — 100% offline, 100% free, zero DAW, zero browser tab, zero account.</h3>

![100% Free — No Account](https://img.shields.io/badge/Cost-100%25%20Free%20%E2%80%A2%20No%20Account-10b981?style=for-the-badge)
![Native Rust — Offline Desktop](https://img.shields.io/badge/Engine-Native%20Rust%20%E2%80%A2%20Offline-8b5cf6?style=for-the-badge)
![88 Keys A0-C8 — Live Chord OLED](https://img.shields.io/badge/Range-88%20Keys%20%28A0--C8%29%20%E2%80%A2%20Live%20Chords-2563eb?style=for-the-badge)
![4 Built-In Engines — Salamander V3](https://img.shields.io/badge/Sounds-4%20Built--In%20Engines-d97706?style=for-the-badge)
![QWERTY + USB MIDI + CC64 Sustain](https://img.shields.io/badge/Input-QWERTY%20%2B%20USB%20MIDI%20%2B%20CC64-0f766e?style=for-the-badge)
![10 UI Languages — Dark / Light](https://img.shields.io/badge/UI-10%20Languages%20%E2%80%A2%20Dark%20%2F%20Light-475569?style=for-the-badge)

[![Complete App: Free](https://img.shields.io/badge/Complete_App-100%25_Free-16a34a?style=for-the-badge)](https://hannes-software.com/type-piano/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/type-piano/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/type-piano/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/type-piano/download/)

**[Download Free](https://hannes-software.com/type-piano/download/)** · [Watch demo](https://hannes-software.com/watch/type-piano/) · **[Listen to 4 Engines](https://hannes-software.com/type-piano/#media-samples)** · **[Try Online Piano](https://hannes-software.com/tools/online-piano/)**

[Why Type Piano](#why-type-piano) · [Comparison](#how-type-piano-compares) · [QWERTY Map](#visual-qwerty-piano-map-29-keys-c4e6) · [Chord Cookbook](#playable-chord--progression-cookbook) · [4 Sound Engines](#four-technically-distinct-sound-engines) · [USB MIDI Setup](#connecting-a-usb-midi-keyboard--sustain-pedal) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Type Piano showing Cmaj7 on Studio Grand. The four gold keys are C4, E4, G4 and B4, mapped to Z, C, B and M.](https://images.hannes-software.com/assets/type-piano/screenshots/keyboard-performance-map-6b323ceb7f.webp)

<sub><strong>Studio Grand</strong> in the <strong>Obsidian Studio</strong> dark console — holding <code>Z C B M</code> (C4 · E4 · G4 · B4) lights up all four keys and displays <strong>C maj7</strong> live on the OLED harmonic analyzer.</sub>

</div>

---

> [!TIP]
> **Hear your first chord in 5 seconds:** Open **Type Piano**, keep **Octave** at `4` with **Notes** and **Keys** enabled, and press <kbd>Z</kbd> + <kbd>C</kbd> + <kbd>B</kbd> together for **C major**. Add <kbd>M</kbd> for **Cmaj7**, hold <kbd>Space</kbd> to let the strings ring while you move your fingers to <kbd>X</kbd> + <kbd>V</kbd> + <kbd>N</kbd> + <kbd>Q</kbd> (**Dm7**), and press <kbd>Esc</kbd> anytime to silence ringing notes.

---

## Why Type Piano?

Most musicians looking for a **virtual piano app** or **piano software for a MIDI keyboard** run into the same three dead ends: browser pianos that steal shortcuts and drop notes behind throttled web tabs, silent desktop MIDI keyboards that produce zero sound until you wire virtual ports and hunt down SoundFonts, or multi-gigabyte DAWs that take longer to load than a ten-minute practice session.

**Type Piano** removes every barrier between your fingers and a playable instrument:

- **Built-in sound from second one — zero DAW or SoundFont setup:** Launch the desktop app and play immediately. All four sound engines — including bounded-streaming acoustic recordings from Alexander Holm’s **Salamander Grand Piano V3** (CC BY 3.0) — ship inside the installer.
- **Play piano on your computer keyboard, USB MIDI controller, or mouse:** All three input methods feed the exact same 88-key (`A0–C8`) engine with unified note ownership, velocity scaling, sustain-pedal state, and real-time polyphony tracking.
- **Live 88-key OLED harmonic visualizer & chord detector:** Press any triad, seventh, inversion, or jazz voicing and watch the chord name and exact note stack (`C4 · E4 · G4 · B4`) update in real time above the keyboard. Held keys and pedal-sustained keys highlight in distinct colors so you always see what your fingers hold vs. what the damper pedal holds.
- **100% free complete instrument — no account, no trial, no cloud:** Every sound engine, theme, language, and MIDI control is unlocked out of the box. Your audio, MIDI input, and settings stay strictly local on your machine.
- **Native Rust desktop performance (no Electron or WebView):** Built in native Rust + `egui` for responsive keyboard input, crisp HiDPI scaling (`80%–150%`), **Obsidian Studio** dark and **Porcelain Atelier** light themes, and **10 desktop interface languages**.

---

## How Type Piano Compares

Choosing between a browser piano, a silent MIDI controller app, a falling-notes trainer, and a full studio plugin depends on what you need right now. Here is how **Type Piano** compares against common alternatives:

| Tool | Offline App | Built-In Piano | QWERTY Play | USB MIDI + CC64 | Live Chords | Linux | Account |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Type Piano** | ✅ Native | ✅ 4 Engines | ✅ 29 Keys + Shift | ✅ Native | ✅ OLED | ✅ AppImage | ✅ None |
| **VirtualPiano.net** | ❌ Browser | ✅ Web Audio | ✅ Basic | ⚠️ WebMIDI | ❌ No | ⚠️ Browser | ⚠️ Optional |
| **OnlinePianist / Midiano** | ❌ Browser | ✅ Web Audio | ⚠️ Limited | ✅ WebMIDI | ⚠️ Basic | ⚠️ Browser | ⚠️ Freemium |
| **VMPK** | ✅ Native | ❌ Needs Synth | ✅ Yes | ✅ MIDI Out | ❌ No | ✅ Yes | ✅ None |
| **Synthesia / PianoBooster** | ✅ Native | ⚠️ Basic / OS | ⚠️ Secondary | ✅ Yes | ⚠️ Song View | ⚠️ Partial | ⚠️ Paid / Free |
| **Pianoteq / Paid VSTs** | ✅ Native | ✅ Studio | ❌ Rare | ✅ Yes | ⚠️ Varies | ⚠️ Varies | ❌ Commercial |

> [!NOTE]
> **Honest scope boundary:** Type Piano is a focused **standalone desktop piano instrument** for instant practice, chord exploration, ear training, and zero-DAW MIDI keyboard playing. It is **not** a VST3/AU DAW plugin, does **not** include a built-in audio/MIDI recorder, and is **not** a falling-notes lesson game. Need chord-driven keyboard accompaniment inside a DAW? See **[Key Weave](https://hannes-software.com/key-weave/)**. Need to transcribe piano recordings into sheet music and MIDI? See **[Keys Forge](https://hannes-software.com/keys-forge/)**.

---

## Visual QWERTY Piano Map (29 Keys: C4–E6)

At the default **Octave `4`** setting, Type Piano maps **29 contiguous semitones (`C4` through `E6` — over two full octaves!)** across two natural QWERTY tiers so both hands can voice full four-note seventh chords and melodies simultaneously:

```text
Lower (Octave 4: C4–B4)
  ┌──┬──┐  ┌──┬──┬──┐
  │S │D │  │G │H │J │
  │C#│D#│  │F#│G#│A#│
┌─┴┬─┴┬─┴┬─┴┬─┴┬─┴┬─┴┐
│Z │X │C │V │B │N │M │
│C4│D4│E4│F4│G4│A4│B4│
└──┴──┴──┴──┴──┴──┴──┘

Upper (Octave 5: C5–B5)
  ┌──┬──┐  ┌──┬──┬──┐
  │2 │3 │  │5 │6 │7 │
  │C#│D#│  │F#│G#│A#│
┌─┴┬─┴┬─┴┬─┴┬─┴┬─┴┬─┴┐
│Q │W │E │R │T │Y │U │
│C5│D5│E5│F5│G5│A5│B5│
└──┴──┴──┴──┴──┴──┴──┘

Top Extension (C6–E6)
  I=C6 · 9=C#6 · O=D6
  0=D#6 · P=E6
```

### Complete Performance Controls & Shortcuts

| Control / Key | Action | Practical Tip |
| --- | --- | --- |
| <kbd>Z</kbd>–<kbd>M</kbd> & <kbd>S</kbd> <kbd>D</kbd> <kbd>G</kbd> <kbd>H</kbd> <kbd>J</kbd> | Lower octave (`C4–B4` at Octave `4`) | Left-hand chords & bass roots |
| <kbd>Q</kbd>–<kbd>P</kbd> & <kbd>2</kbd> <kbd>3</kbd> <kbd>5</kbd> <kbd>6</kbd> <kbd>7</kbd> <kbd>9</kbd> <kbd>0</kbd> | Upper octave + 3 (`C5–E6` at Octave `4`) | Right-hand extensions & melodies |
| **Octave** <kbd>−</kbd> / <kbd>+</kbd> | Shift both typing rows down or up | Covers low bass octaves up to high treble |
| <kbd>Space</kbd> | Temporary sustain pedal (momentary) | Hold while switching chords; release cleanly on bar 1 |
| **Sustain** rocker switch | Latched damper pedal (`ON` / `OFF`) | Hands-free ambient drone & slow arpeggio practice |
| <kbd>Esc</kbd> or red speaker icon | **Panic** — immediate all-notes-off | Silences stuck sustain tails or dense clusters instantly |
| **Notes** & **Keys** buttons | Toggle note-name (`C4`) & key-letter (`Z`) overlays | Turn on **Notes** if using AZERTY, QWERTZ, or Colemak |
| **Volume** rotary knob | Master output gain (`0%–100%`) | Balanced independently from note timbre |
| **Velocity** rotary knob | Strike force (`1–127`) for QWERTY & mouse | Lower for soft **Felt Room**; raise for **Classic EP** bark |
| Mouse / trackpad drag | Click single keys or sweep a glissando | Reaches every key from `A0` to `C8` directly |

[Read the full computer keyboard piano & octave guide on hannes-software.com →](https://hannes-software.com/type-piano/help/overview/)

---

## Playable Chord & Progression Cookbook

Set **Octave** to `4`, turn on **Notes** and **Keys**, and test these shapes directly on your computer keyboard. Watch the OLED chord display confirm every voicing live.

### 15 Essential Chords on Your Computer Keyboard (`Octave 4`)

| Chord | Press Together | Notes Sounding | Harmonic Feel |
| --- | --- | --- | --- |
| **C major** | <kbd>Z</kbd> <kbd>C</kbd> <kbd>B</kbd> | `C4 · E4 · G4` | Bright, stable home triad |
| **C minor** | <kbd>Z</kbd> <kbd>D</kbd> <kbd>B</kbd> | `C4 · E♭4 · G4` | Swap `C` → `D` to hear major flip to minor |
| **Cmaj7** | <kbd>Z</kbd> <kbd>C</kbd> <kbd>B</kbd> <kbd>M</kbd> (`Z C B M`) | `C4 · E4 · G4 · B4` | Warm pop, lo-fi & jazz tonic |
| **C7** | <kbd>Z</kbd> <kbd>C</kbd> <kbd>B</kbd> <kbd>J</kbd> | `C4 · E4 · G4 · B♭4` | Dominant blues & turnaround tension |
| **Csus4** | <kbd>Z</kbd> <kbd>V</kbd> <kbd>B</kbd> | `C4 · F4 · G4` | Open suspended lift before resolving to `C` |
| **Cadd9** | <kbd>Z</kbd> <kbd>X</kbd> <kbd>C</kbd> <kbd>B</kbd> | `C4 · D4 · E4 · G4` | Shimmering acoustic songwriter voicing |
| **Dm** | <kbd>X</kbd> <kbd>V</kbd> <kbd>N</kbd> | `D4 · F4 · A4` | Natural minor pre-dominant |
| **Dm7** | <kbd>X</kbd> <kbd>V</kbd> <kbd>N</kbd> <kbd>Q</kbd> (`X V N Q`) | `D4 · F4 · A4 · C5` | Classic jazz `ii7` chord |
| **Em7** | <kbd>C</kbd> <kbd>B</kbd> <kbd>M</kbd> <kbd>W</kbd> | `E4 · G4 · B4 · D5` | Bittersweet cinematic `iii7` |
| **F major** | <kbd>V</kbd> <kbd>N</kbd> <kbd>Q</kbd> | `F4 · A4 · C5` | Warm subdominant `IV` |
| **Fmaj7** | <kbd>V</kbd> <kbd>N</kbd> <kbd>Q</kbd> <kbd>E</kbd> (`V N Q E`) | `F4 · A4 · C5 · E5` | Dreamy sustained major seventh |
| **G major** | <kbd>B</kbd> <kbd>M</kbd> <kbd>W</kbd> | `G4 · B4 · D5` | Strong dominant `V` |
| **G7** | <kbd>B</kbd> <kbd>M</kbd> <kbd>W</kbd> <kbd>R</kbd> | `G4 · B4 · D5 · F5` | Pulls smoothly back to `C` or `Cmaj7` |
| **Am** | <kbd>N</kbd> <kbd>Q</kbd> <kbd>E</kbd> | `A4 · C5 · E5` | Relative minor `vi` |
| **Am7** | <kbd>N</kbd> <kbd>Q</kbd> <kbd>E</kbd> <kbd>T</kbd> | `A4 · C5 · E5 · G5` | Smooth neo-soul & lo-fi minor seventh |

### 6 Complete Progressions to Try Right Now

Hold <kbd>Space</kbd> cleanly on each chord, then release and re-press <kbd>Space</kbd> right as you land on the next chord (just like a real acoustic piano damper pedal):

| Progression | Genre / Sound | Key Sequence (Play Left → Right) | Best Built-In Engine |
| --- | --- | --- | --- |
| **I – V – vi – IV** | Pop Anthem | `Z C B` (C) → `B M W` (G) → `N Q E` (Am) → `V N Q` (F) | **Studio Grand** |
| **Imaj7 – vi7 – ii7 – V7** | Lo-Fi Study Loop | `Z C B M` (Cmaj7) → `N Q E T` (Am7) → `X V N Q` (Dm7) → `B M W R` (G7) | **Felt Room** |
| **ii7 – V7 – Imaj7** | Jazz Turnaround | `X V N Q` (Dm7) → `B M W R` (G7) → `Z C B M` (Cmaj7) | **Classic EP** |
| **IVmaj7 – Imaj7 – iii7 – vi7** | Ambient Float | `V N Q E` (Fmaj7) → `Z C B M` (Cmaj7) → `C B M W` (Em7) → `N Q E T` (Am7) | **Glass Piano** (Sustain ON) |
| **I7 – IV7 – V7** | 12-Bar Blues | `Z C B J` (C7) → `V N Q 3` (F7) → `B M W R` (G7) → `Z C B J` (C7) | **Classic EP** (Vel `110`) |
| **Quality Ear Drill** | Theory Check | Hold `Z` + `B`, alternate `C` (**C**) vs `D` (**Cm**), then add `M` (**Cmaj7**) vs `J` (**C7**) | **Studio Grand** |

> [!IMPORTANT]
> **Laptop keyboard dropping the 3rd or 4th note?** Many thin laptop keyboards use 2-key or 3-key rollover (2KRO/3KRO) matrices that block specific simultaneous letter combos at the hardware level. **Built-in workaround:** hold <kbd>Space</kbd> (sustain) and tap the chord notes one by one (e.g., `Z` → `C` → `B` → `M`). Type Piano catches all four notes cleanly, builds the full acoustic resonance, and names the complete chord on the OLED display.

---

## Four Technically Distinct Sound Engines

Type Piano does not disguise one flat sample behind four EQ presets. Each voice panel runs a purpose-built sound engine with its own illustrated artwork, harmonic character, and velocity response.

**[Listen to Studio Grand, Felt Room, Classic EP & Glass Piano audio demos →](https://hannes-software.com/type-piano/#media-samples)**

| Engine | Character | Synthesis / Sample Technology | Where It Shines |
| --- | --- | --- | --- |
| **Studio Grand** | `Acoustic · Balanced` | Bounded-streaming multi-velocity acoustic samples (**Salamander Grand Piano V3**, CC BY 3.0) with damper resonance, release behavior, and pedal samples | Classical practice, pop songwriting, clean harmonic ear training |
| **Felt Room** | `Intimate · Warm` | Soft, damped intimate voicing from **Salamander Grand Piano V3** with warm midrange bloom and gentle attack | Late-night headphone practice, lo-fi chords, mellow film sketches |
| **Classic EP** | `Electric · Expressive` | Velocity-responsive **FM synthesis** electric piano — mellow bell tone at low velocity, classic electric bark when played harder | Jazz `ii–V–I` voicings, neo-soul, R&B, dynamic MIDI velocity drills |
| **Glass Piano** | `Creative · Luminous` | **Additive synthesis** crystalline keyboard voice with shimmering upper overtones and clean long-sustain decay | Ambient pads, sustained modal harmonies, interval clarity |

### Porcelain Atelier Light Theme — `Felt Room` on `Dm7`

Switch between **Obsidian Studio** (dark), **Porcelain Atelier** (light), and **System** appearance in Settings, scale the interface from `80%` to `150%`, and choose from **10 built-in desktop interface languages**.

![Felt Room in the light theme with X, V, N and Q held down. The chord display reads Dm7.](https://images.hannes-software.com/assets/type-piano/screenshots/felt-room-light-theme-360ce8edcc.webp)

### Held vs. Pedal-Sustained Keys — `Glass Piano` Holding `Fmaj7`

Notice the visual feedback below: the fingers have already lifted off `V N Q E`, yet the **Sustain** rocker switch LED is glowing green, the OLED display reads **`F maj7` · `SUSTAIN`**, and the front edge of `F4 · A4 · C5 · E5` glows cyan while the status bar reports `Sustain | 4 Active notes · 4 voices · 44.1 kHz`.

![Glass Piano holding Fmaj7 after the keys are released. The green Sustain light is on.](https://images.hannes-software.com/assets/type-piano/screenshots/sound-engine-lineup-50f3a78c91.webp)

---

## Connecting a USB MIDI Keyboard & Sustain Pedal

Looking for straightforward **piano software for a MIDI keyboard** without booting a full DAW? Type Piano uses native OS MIDI (`WinMM` / `CoreMIDI` / `ALSA`) so class-compliant USB keyboards and digital pianos work directly.

### 4-Step Zero-DAW Setup

1. **Connect your keyboard via USB** (or USB-to-MIDI interface) — works with standard class-compliant controllers and digital pianos (Yamaha, Roland, Kawai, Casio, Arturia, Akai, Novation, M-Audio, Korg, Native Instruments, and generic MIDI keyboards).
2. **Choose your controller in Type Piano:** Open the **MIDI** menu in the top-right corner of the toolbar and select your device name (replacing **Disconnected**).
3. **Choose your audio output:** Select your headphones, studio monitors, or USB audio interface in the **Output** selector immediately to the left of the MIDI menu, and set the **Volume** dial.
4. **Play with full dynamics & sustain:** Type Piano reads all 88 keys (`A0–C8`), native note-on **hardware velocity** (`1–127`), and standard **CC64 sustain pedal** messages directly.

<details>
<summary><strong>Troubleshooting Matrix — Audio, USB MIDI, Sustain & Latency (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **Keys light up on screen, but no sound plays** | Output device menu & **Volume** dial | Open the audio output selector beside **MIDI**, pick your active headphones/speakers, check OS volume, and raise the **Volume** knob. |
| **Only computer keys play; MIDI controller does nothing** | OS MIDI visibility & **MIDI** dropdown | Confirm your keyboard is powered on and visible in OS MIDI settings (macOS *Audio MIDI Setup*, Windows *Device Manager*, Linux `aconnect -l`), then reselect it in Type Piano’s **MIDI** menu. |
| **Notes keep ringing after releasing keys** | Sustain latch, <kbd>Space</kbd>, or CC64 pedal polarity | Tap <kbd>Esc</kbd> (Panic), turn off the **Sustain** switch, and check if your hardware pedal has a polarity switch (some pedals send `CC64=127` when unpressed — flip the polarity switch or power-cycle the keyboard without stepping on the pedal). |
| **Audio feels delayed or crackles under load** | Competing audio apps, Bluetooth, or buffer size | Use wired headphones or an audio interface instead of Bluetooth A2DP (which adds OS-level codec lag), close competing audio clients, and lower your audio driver buffer one step at a time until stable. |
| **3rd or 4th note drops when pressing chords on QWERTY** | Laptop keyboard matrix rollover (2KRO/3KRO) | Hold <kbd>Space</kbd> (sustain) and arpeggiate the chord notes sequentially, or connect a USB MIDI controller / NKRO keyboard. |
| **Linux AppImage won’t open on double-click** | Execute permission or missing `libfuse2` | Run `chmod +x type-piano-*-linux-x64.AppImage && ./type-piano-*-linux-x64.AppImage`. On minimal distros without FUSE 2, launch with `--appimage-extract-and-run`. |

</details>

---

<div id="downloads"></div>

## Download Type Piano 0.1.11

Type Piano is the complete application and is 100% free to download and use.

- **Linux x64 (AppImage)** [type-piano-0.1.11-linux-x64.AppImage](https://github.com/hannes-wan/type-piano-official/releases/download/v0.1.11/type-piano-0.1.11-linux-x64.AppImage) · 87.6 MiB
- **macOS universal** [type-piano-0.1.11-macos-universal.dmg](https://github.com/hannes-wan/type-piano-official/releases/download/v0.1.11/type-piano-0.1.11-macos-universal.dmg) · 101.4 MiB
- **Windows x64** [type-piano-0.1.11-windows-x64-setup.exe](https://github.com/hannes-wan/type-piano-official/releases/download/v0.1.11/type-piano-0.1.11-windows-x64-setup.exe) · 82.9 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/type-piano/download/)

<details>
<summary><strong>Platform Installation Notes & SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release ships with a complete [`SHA256SUMS`](SHA256SUMS) manifest so you can verify your installer before running it:

- **Windows (`x64` `.exe`):** Direct NSIS installer (`Windows 10` / `Windows 11`). Also available on the Microsoft Store. Verify via PowerShell:
  `Get-FileHash .\type-piano-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed, notarized, and stapled for `macOS 13.0+`. Open the DMG, drag **Type Piano** to **Applications**, and verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle for mainstream `x64` distros (`glibc 2.35+`, PipeWire / PulseAudio / ALSA). Verify and launch via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x type-piano-*.AppImage && ./type-piano-*.AppImage`

</details>

---

## Architecture, Privacy & Audio Credits

<details>
<summary><strong>Under the Hood — Native Rust Engine, Bounded Sample Streaming & Licensing (Click to Expand)</strong></summary>

<br>

- **Zero browser runtime:** Written in native Rust with a custom `egui` console — no Electron, no Chromium WebView, no web wrapper overhead.
- **Bounded sample streaming:** Acoustic voices (**Studio Grand** and **Felt Room**) stream from a verified bundled sample bank with bounded memory usage instead of spiking RAM on startup, while preserving velocity layers, damper resonance, release behavior, and pedal noise.
- **Unified performance model:** Computer keyboard, native MIDI input, and full 88-key pointer glissando share one deterministic voice-ownership and sustain engine tested for 24+ voice polyphony and clean note release.
- **100% local & privacy-first:** Zero account sign-in, zero analytics or telemetry upload, zero internet connection required after download. MIDI messages, audio playback, and UI preferences remain strictly on your device.
- **Acoustic sample credits (CC BY 3.0):** **Studio Grand** and **Felt Room** use **Salamander Grand Piano V3** recordings by **Alexander Holm** with SFZ mapping by **Markus Fiedler**, licensed under **Creative Commons Attribution 3.0 (CC BY 3.0)**. Full third-party credits and license notices are bundled inside every installer and documented in [LICENSE.md](LICENSE.md).

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. Is Type Piano really 100% free offline piano software for Windows, macOS, and Linux?</strong></summary>

<br>

Yes. **Type Piano is the complete application and is 100% free to download and use** on Windows, macOS (Apple Silicon & Intel), and Linux. All four sound engines, the 88-key live chord display, USB MIDI controller & sustain-pedal support, dark/light themes, and 10 UI languages are included with zero account requirement, zero trial limit, and zero locked features.

</details>

<details open>
<summary><strong>2. How do I play piano on my computer keyboard without a MIDI controller?</strong></summary>

<br>

Launch Type Piano with **Octave** set to `4` and toggle **Notes** and **Keys** on. Your lower white keys run across `Z X C V B N M` (`C4–B4`) with black keys on `S D G H J`; your upper white keys run across `Q W E R T Y U I O P` (`C5–E6`) with black keys on `2 3 5 6 7 9 0`. Hold `Space` for sustain, shift range with **Octave `−` / `+`**, and dial in your preferred touch hardness with the **Velocity** knob.

</details>

<details open>
<summary><strong>3. Can I use Type Piano as piano software for a USB MIDI keyboard without a DAW?</strong></summary>

<br>

Yes — that is one of Type Piano’s core workflows. Plug in any class-compliant USB MIDI controller or digital piano, select it in the top-right **MIDI** dropdown, pick your speakers or headphones in the output menu beside it, and play immediately with full 88-key range, hardware key velocity, and CC64 sustain-pedal tracking — no DAW or virtual MIDI routing required.

</details>

<details>
<summary><strong>4. Does Type Piano identify chords live as I play?</strong></summary>

<br>

Yes. The built-in OLED harmonic visualizer detects and names chords in real time (`C maj7`, `D m7`, `F maj7`, triads, seventh chords, inversions, and sustained voicings) alongside the exact note names and active voice count. If you want to look up chord shapes directly in your browser before installing, try our free **[Piano Chord Identifier](https://hannes-software.com/tools/chord-identifier/)** or **[Piano Chords Library](https://hannes-software.com/tools/piano-chords/)**.

</details>

<details>
<summary><strong>5. What is the difference between Studio Grand, Felt Room, Classic EP, and Glass Piano?</strong></summary>

<br>

They use three distinct sound technologies rather than simple EQ filters: **Studio Grand** and **Felt Room** stream two different acoustic voicings of **Salamander Grand Piano V3** (concert-balanced vs. intimate damped warmth), **Classic EP** is a velocity-sensitive **FM synthesis** electric piano, and **Glass Piano** is a crystalline **additive synthesis** instrument. [Listen to all four engines here](https://hannes-software.com/type-piano/#media-samples).

</details>

<details>
<summary><strong>6. How is Type Piano different from VirtualPiano.net or browser-based virtual pianos?</strong></summary>

<br>

Browser pianos rely on web tabs that can throttle audio, intercept keyboard shortcuts, drop sustain focus, or require an internet connection and WebMIDI prompts. Type Piano is a native offline desktop executable with direct OS audio and native MIDI drivers, full 88-key chord detection, and bundled multi-velocity grand piano samples. Want to test a quick chord in your browser right now? Open our free **[Online Piano](https://hannes-software.com/tools/online-piano/)**.

</details>

<details>
<summary><strong>7. How is Type Piano different from VMPK (Virtual MIDI Piano Keyboard)?</strong></summary>

<br>

VMPK is a MIDI event generator and monitor that produces no sound on its own until you route it to an external synthesizer or SoundFont host. Type Piano ships with four complete built-in sound engines (including sampled acoustic grand pianos) plus live OLED chord naming, so it plays immediately on launch with zero MIDI loopback wiring.

</details>

<details>
<summary><strong>8. Does Type Piano work on Linux and Apple Silicon Macs?</strong></summary>

<br>

Yes. Direct downloads include a signed and notarized **macOS Universal DMG** (native Apple Silicon & Intel, macOS 13.0+), a **Linux x64 AppImage** (Ubuntu, Fedora, Arch, Debian, and other `glibc 2.35+` distributions), and a **Windows x64 installer**. Every file is paired with a verified SHA-256 digest in [`SHA256SUMS`](SHA256SUMS).

</details>

<details>
<summary><strong>9. Can I load Type Piano as a VST3 or AU plugin inside a DAW, or record audio?</strong></summary>

<br>

No — Type Piano is strictly a **standalone native desktop instrument**. It does not ship a VST3/AU plugin format or a built-in audio/MIDI recorder. If you need to generate editable keyboard backing tracks and MIDI parts for your DAW, check out **[Key Weave](https://hannes-software.com/key-weave/)**.

</details>

<details>
<summary><strong>10. Why does my laptop keyboard miss a key when I hold 3 or 4 keys together?</strong></summary>

<br>

Standard non-gaming laptop keyboards often use 2-key or 3-key rollover (2KRO/3KRO) wiring that prevents certain simultaneous key combos from reaching the OS. Hold <kbd>Space</kbd> (sustain) and tap the notes one after another — Type Piano holds all of them together and identifies the full chord cleanly.

</details>

<details>
<summary><strong>11. Why do I hear a slight delay between pressing a key and hearing sound?</strong></summary>

<br>

Perceived latency depends on your audio output path (Bluetooth headphones add noticeable OS codec delay compared to wired headphones or a USB audio interface), driver buffer size, and background CPU load. Switch to wired output or your audio interface in the output selector and close competing audio apps; if your audio driver exposes buffer settings, lower the buffer one step at a time until audio stays clean without crackling.

</details>

<details>
<summary><strong>12. Are there free browser tools for piano chords, scales, and sight-reading practice?</strong></summary>

<br>

Yes — Hannes Software runs zero-login, ad-free web utilities right alongside Type Piano: **[Online Piano](https://hannes-software.com/tools/online-piano/)**, **[Piano Chord Identifier](https://hannes-software.com/tools/chord-identifier/)**, **[Piano Chords](https://hannes-software.com/tools/piano-chords/)**, **[Piano Scales](https://hannes-software.com/tools/piano-scales/)**, **[Piano Note Reading Trainer](https://hannes-software.com/tools/note-reading-trainer/)**, and **[Circle of Fifths](https://hannes-software.com/tools/circle-of-fifths/)**.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Type Pad** *(100% Free)* | 16-pad typing drum machine, step sequencer & DAW VST3/AU plugin | [hannes-software.com/type-pad/](https://hannes-software.com/type-pad/) |
| **Keys Forge** | Offline AI piano audio-to-sheet-music & MIDI transcription | [hannes-software.com/keys-forge/](https://hannes-software.com/keys-forge/) |
| **Key Weave** | Chord-driven keyboard accompaniment generator & DAW companion | [hannes-software.com/key-weave/](https://hannes-software.com/key-weave/) |
| **Score Craft** | Offline PDF & sheet music scanner (OMR) to MusicXML & MIDI | [hannes-software.com/score-craft/](https://hannes-software.com/score-craft/) |
| **Session Craft** | Local 6-stem audio splitter, speed/pitch slowdowner & A-B looper | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Free Browser Music Tools** | [Online Piano](https://hannes-software.com/tools/online-piano/) · [Chord Identifier](https://hannes-software.com/tools/chord-identifier/) · [Piano Chords](https://hannes-software.com/tools/piano-chords/) · [Piano Scales](https://hannes-software.com/tools/piano-scales/) · [Note Reading Trainer](https://hannes-software.com/tools/note-reading-trainer/) · [Interval Ear Trainer](https://hannes-software.com/tools/interval-ear-trainer/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Type Piano help](https://hannes-software.com/type-piano/help/) · [Report a bug](https://github.com/hannes-wan/type-piano-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Type Piano installers here. The [software license](LICENSE.md) covers use and redistribution.
