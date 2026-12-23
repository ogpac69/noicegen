# Ambient Noise Generator

A single-file, offline-ready Web Audio synthesizer for focus, sleep, masking, and acoustic experimentation. Inspired by [29a.ch/noise-generator](https://29a.ch/noise-generator/), built with zero external dependencies so it runs straight from your browser—even without an internet connection.

## Features

- **4 Noise Types:** White, Pink (1/f, Paul Kellet 7-stage filter), Velvet (dark smoothed sparse impulses), and Brownian / Red noise (leaky integrator).
- **Timed Noise Bursts:** Open-loop burst engine configurable for duration (10–2000 ms), fade-in/out ramp (1–100 ms), mean interval (0.2–20 s), interval randomness/jitter (0–60%), burst level (−36 to +6 dB), and Burst-Only vs. Layered playback. Includes a **Test Burst** trigger and a live burst counter.
- **Lowpass Filter & Dual LFO:** Log-scale cutoff (40 Hz–18 kHz), resonance (Q 0.2–18), two independent sine LFOs (Rate & Depth) modulating the cutoff frequency, and a dry/wet Mix slider (0% bypasses the filter).
- **10-Band Equalizer:** `60 Hz` `170 Hz` `310 Hz` `600 Hz` `1k` `3k` `6k` `12k` `14k` `16k` with ±20 dB gain per band and a one-click **Reset Flat** button.
- **Brain Wave Generator (Binaural Beats):** Independent left/right ear oscillators (`carrier ± beat/2`), selectable waveform (`sine`, `triangle`, `sawtooth`, `square`), carrier LFO modulation, and Mix control (0% disables). Use stereo headphones for binaural perception.
- **Live Audio Visualizer:** Toggle between real-time **Spectrum** analyzer and **Waveform** oscilloscope views rendered on HTML5 `<canvas>`, dynamically styled to match your active theme.
- **8 Built-in + Custom Presets:**
  - *Pure White*, *Pure Pink*, *Pure Brownian*, *Solar Wind*, *Under Water*, *Focus*, *Brain Massage*, and *50ms Pink Bursts*
  - Save and delete your own custom presets in `localStorage`.
- **Shareable URLs:** Encodes your entire synth configuration into a URL hash (`#cfg=...`) for instant sharing or bookmarking.
- **Sleep Timer:** Quick presets (5, 15, 30, 45, 60 min) or custom duration (1–480 min) with a gentle 10-second fade-out before stopping.
- **Offline WAV Export:** Renders your exact current DSP graph—including filter LFOs, EQ, binaural beats, and timed noise bursts—to a 44.1 kHz, 16-bit stereo `.wav` file using `OfflineAudioContext`.
- **4 Color Themes (Saved Automatically):**
  - **Ambient Dark** — cool cyan & violet dark glass (default)
  - **Night Red** — low-blue-light deep crimson & amber theme designed for dark rooms
  - **Deep Ocean** — calm abyssal navy & teal
  - **Forest Dusk** — muted dark moss & emerald
- **Click-Free Playback:** Synchronously initializes all Web Audio parameters before starting oscillators, paired with a 120 ms fade-in on Play, 60 ms fade-out on Stop, and a soft crossfade when swapping noise types.

## Quick Start

1. Download or save `noise-generator.html`.
2. Open it directly in any modern browser (Chrome, Edge, Firefox, Safari). No build step, server, or internet connection required.
3. Click **Play** (or press `Space`) to start audio.

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Stop |
| `Enter` (in Save Preset modal) | Confirm saving preset |

## Built-in Presets & Storage

Custom presets and your selected theme are stored locally in your browser:

- `ambient_noise_gen_presets_v1` — saved custom presets
- `ambient_noise_gen_theme_v1` — active color theme

## Scientific Note on Timed Noise Bursts

The default **50ms Pink Bursts** preset (50 ms pink noise duration, 5 ms fade ramp, 2.3 s mean interval, 20% randomness) is inspired by:

> Levitt, J., et al. (2026). *Closed-loop auditory stimulation in phase with slow waves during sleep enhances cerebrospinal fluid flow in humans.* Science Translational Medicine, 18(866): eaea5469. [PMID: 42715349](https://pubmed.ncbi.nlm.nih.gov/42715349/)

*Note:* The study used real-time EEG to phase-lock 50 ms pink noise bursts to slow waves during sleep (and a 2.3 s mean intertrial interval during volume calibration). Because a web browser has no EEG input, this app provides **open-loop timed bursts** for sound design and personal listening experiments rather than closed-loop sleep stimulation.

## Tech Stack

- Vanilla HTML5, CSS3 (glassmorphism & CSS custom properties), and JavaScript
- Web Audio API (`AudioBufferSourceNode`, `BiquadFilterNode`, `OscillatorNode`, `ChannelMergerNode`, `DynamicsCompressorNode`, `AnalyserNode`, `OfflineAudioContext`)
- Zero external libraries, fonts, or CDNs

## Hosting on GitHub Pages

1. Commit `noise-generator.html` as `index.html` (or keep its name and link to it) alongside this `README.md`.
2. Go to **Settings → Pages** in your GitHub repository.
3. Select the `main` branch and `/ (root)` folder, then click **Save**.
4. Your site will be live at `https://<username>.github.io/<repo>/`.

## Browser Compatibility

Works in all modern desktop and mobile browsers supporting the Web Audio API. Stereo headphones are recommended when using the Brain Wave Generator.
