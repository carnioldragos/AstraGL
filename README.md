<div align="center">

# 🎬 AstraGL Player

**A GPU-accelerated desktop video player with real-time WebGL post-processing.**

Clean, sharp, smooth playback — every post-processing filter runs live on the GPU.

[⬇️ Download latest release](../../releases/latest) · [📋 Release notes](CHANGELOG.md)

</div>

---

> 💡 **The player is now free** — every picture, audio and playback feature, with no
> watermark and no time limit. Only **AI Interpolation (RIFE)** needs a license:
> it is fully unlocked for 3 days, then runs 5 minutes per session (afterwards the
> film continues at its original frame rate). Internet is required once to
> register the AI trial; afterward it can be used offline.
> [Get an AI Interpolation license (one-time payment)](https://carnio0.gumroad.com/l/mtmhki).

---

## Overview

AstraGL Player is an Electron + WebGL2 video player built around a real-time
shader pipeline. Instead of baking effects into a re-encoded file, every frame
is decoded, uploaded to the GPU, and processed live through a chain of
post-processing shaders — temporal anti-aliasing, sharpening, debanding, color
grading, HDR tone mapping and more — all adjustable on the fly while the movie
plays.

It combines hardware decoding (WebCodecs for modern codecs, FFmpeg for legacy
and exotic formats) with a custom GPU pipeline, giving you a single player that
handles everything from old AVI/DivX rips to 4K HDR HEVC. It also plays music,
with five visualizers that follow the notes and drums of the song.

---

## ✨ Features

### Image (spatial) filters
- **Spatial Smooth** — edge-preserving bilateral filter; cleans film noise while
  keeping fine detail.
- **Sharpen** — two modes:
  - **Thin Edges** (default) — fine-radius natural sharpening that makes soft edge
    transitions look narrower, while suppressing noise and halos.
  - **RCAS (FSR1)** — AMD FSR1-style Robust Contrast Adaptive Sharpening:
    per-channel weighting, Laplacian noise gate, and 3×3 anti-ringing clamp (zero
    halos).
- **Deband** — removes banding on gradients (skies, fades) with adaptive dither,
  protected on textured areas.
- **Deblock** — conservative 8×8 block-artifact smoothing for low-bitrate sources.
- **Film Grain** — subtle synthetic grain to mask banding and add texture.
- **Fine / Medium / Large Detail** — restore shape and texture at 1, 4 and 8 pixel
  scales with halo control; Fine Details tells real structure from grain. Negative
  values soften a scale instead.
- **Details Auto** — measures how soft the source is and sets the three detail
  controls by itself, adapting slowly over the film.
- **Edge AA** — FXAA-style edge reconstruction that smooths jagged lines and curves
  on sources below 1080p; the default follows the source resolution.
- **Source De-halo** — on 720p and lower sources, evens out the thin dark or bright
  line that pre-sharpened releases carry along strong edges (on by default).
- **Ambient Fill** — fills the black bars with a soft glow that continues the edges
  of the picture, like a light behind the screen.

### Temporal filters (motion-compensated)
- **MC-TAA (Stability)** — Temporal Anti-Aliasing driven by Lucas–Kanade optical
  flow. Reduces flicker/shimmer and stabilizes the image without ghosting,
  using motion-compensated history (the *same surface* across frames, not the
  same screen pixel).
- **Pan Shutter** — stretches a single real moment along the camera movement,
  removing 24fps pan judder without vibrating edges or double images.
- **Object Blur** — camera-style motion blur on objects moving on their own, so
  fine detail on fast action does not shimmer; pans stay sharp. Pauses itself on
  hand-drawn animation.

### Color & Tone
- **Contrast**, **Gamma**, **Saturation**, **Shadow Lift** — global grading.
- **Highlight Boost** — SDR→HDR highlight lift for HDR monitors viewing SDR
  content.
- **Micro Contrast** — restrained local tonal separation for legacy SD sources,
  without crushing blacks or clipping highlights.
- **Color Stability** — steadies the slow colour drift of old TV masters.
- **White Balance** — removes a colour cast measured across the whole film.

### HDR
- Automatic detection of **HDR10 / PQ / HLG** and **Dolby Vision**.
- **HDR → SDR tone mapping** with multiple operators, plus contrast and
  red/yellow recovery controls.
- **HDR Passthrough** — temporarily unavailable until the graphics engine can
  output HDR; HDR films use tone mapping meanwhile.

### Motion smoothness
- **AI Interpolation (RIFE)** — in-between frames created by a neural network
  (RIFE 4.6, fine-tuned for film) running on the GPU through WebGPU. It works
  whenever interpolation is on. The working resolution is selectable (Auto,
  832×352 or 640×288): Auto steps down by itself on a slower GPU, and the
  settings panel shows what is running. While the AI model loads or switches
  resolution, the film plays its own real frames.
  **RIFE Confidence** (on by default) softens uncertain foreground motion with blur, and
  **Scene Cuts** (on by default) shows the real frame on hard cuts (with AI or
  standard interpolation). Static text over pans (credits, channel logos) stays steady.
- **Interp Strength** (default 80%) — from film-like to fully fluid motion,
  kept at the same strength on fast action.
- **Display Sync** — massively improved, refresh-rate-aware frame interpolation
  that eliminates judder on any monitor (e.g. 24fps on a 144Hz screen) and picks
  its own cadence. It creates full in-between frames on pans and steady motion,
  and keeps chaotic action flowing with reduced-amplitude interpolation, so fast
  scenes stay smooth without specks or tearing.
- **Built for every kind of source** — hand-drawn animation, 25/29.97 fps TV
  conversions of 24fps films and variable frame rate videos are recognised
  automatically. Scene cuts show the real frame instead of a blend of two scenes;
  flashes and explosions are not mistaken for cuts and keep moving smoothly.
- **Frame-budget watchdog** — keeps playback smooth on lighter GPUs by easing the
  heaviest options for the current film only.

### Decoding & formats
- **WebCodecs hardware decode** for HEVC / H.265, AV1, VP9.
- **FFmpeg** transcode/stream path for legacy and incompatible codecs (AC3/DTS
  audio, MPEG-2, DivX/XviD, VC-1, etc.).
- **Direct playback** for browser-native formats.
- Containers: **MKV, MP4, AVI, MOV, WMV, TS/M2TS, WebM, MPG/MPEG, VOB, FLV** and
  more.
- **GPU Upscale** — high-quality EWA Lanczos enlargement with sharpening (as in
  mpv) for films smaller than the screen.
- **Super Upscale 8K** — available when Display Sync is off; experimental final reconstruction pass at up to
  7680×4320, preserving the source aspect ratio. Decode and the main filter
  chain stay at source resolution, so the cost is far lower than running the
  whole pipeline at 8K. Driver texture/renderbuffer limits are checked
  automatically and the option disables itself on unsupported hardware.
- **Fit Processing to Screen** — runs the filters at your screen's resolution
  instead of the source's, for more headroom on 4K films; the actual processing
  resolution is shown under the option.
- **8K films** are converted on the GPU to 4K while playing, without dropped
  frames (on AMD cards fully through AMD AMF); interlaced films and old codecs (MPEG-2, VC-1/WMV…) are converted on the
  GPU for hardware decoding, with deinterlacing decided frame by frame.
- **De-telecine (IVTC)** — removes 3:2 pulldown from NTSC DVD content.

### Audio
- **Voice Clarity** — dynamic compressor that lifts dialogue over music/effects.
- **Dialog Compressor** — evens out quiet dialogue and loud action before
  loudness normalization (on by default).
- **Headphone Surround** — 5.1/7.1 on headphones as virtual speakers around you
  (HRTF, Neumann KU100 from the SADIE II database).
- **Loudnorm (EBU R128)** — normalizes loudness to −19 LUFS, evening out quiet
  scenes vs. loud action.
- **Audio Output** — Auto / Stereo / Surround. Auto keeps multichannel output
  when the device supports it, Stereo performs a dialogue-safe downmix, and
  Surround preserves 5.1/7.1 (converting browser-incompatible formats such as
  DTS to multichannel AAC when needed).
- **3D Enhance** — Mid-Side stereo widening with automatic center-channel
  compensation, so dialogue stays forward as the soundstage widens.
- **Bass Boost** — low-frequency shelf, 0–8 dB.
- **Audio-track selection** and a **default audio-language** preference
  (auto-picks your language on open, falls back to English, then the first track).
- Volume boost beyond 100% via the Web Audio API.

### Subtitles
- Embedded and external subtitle files, including **Blu-ray (PGS)** image subtitles.
- **Auto load subtitle** in your chosen Subtitle language (or the Default Audio
  Language), from an embedded track or a file
  next to the film); drag a subtitle file onto the window to load it.
- Adjustable size, font, text colour, shadow and a background box behind each
  line; **drag-to-reposition** (Ctrl + click/drag).
- `,` / `.` shift subtitles by 0.1 s for the current film.

### Music & visualizers
- **Music playback** — MP3, FLAC, M4A, AAC, WAV, OGG, Opus, WMA, ALAC, APE, WavPack
  and MKA, with title and artist from the tags, the cover art (or a vinyl record),
  Repeat, and songs in Continue watching.
- **Five visualizers**, timed from a full analysis of the song's notes and drums:
  **Sonic Disk** (spectrum disc with neon shockwaves on bass hits),
  **Note Highway** (five lanes for kick, snare & toms, bass, melody and cymbals;
  the buttons below mute a frequency range), **Canyon Run** (a ship flies through a valley carved into
  the spectrum), **Ocean Waves** (bass swells and treble ripples at sunset) and
  **Neon City** (a sports car drives through a synthwave city whose buildings
  and windows react to the music).
- **Reverse** — plays the song backwards; the visualizers run backwards too and
  the sun turns into the moon.

### Extras
- **AstraGL Cast** — play the current film on a **Chromecast or DLNA TV** found on
  your network, or open it on any device on your LAN (Android, smart TV, another
  PC) via VLC or any player that supports "Open Network Stream."
- **Instant A/B comparison** (`A`) — cycles between the untouched original, a
  vertical split-screen, and normal playback. Both sides share identical framing
  and filters, so the visible difference is only what you're evaluating.
- **Diagnostics overlay** (`C`) — source/decoded/render resolution and active
  render path, color pipeline and bit depth, frame pacing against the display's
  VSync budget, audio route and buffer health. A second press reveals the
  internal view (decoder queues, per-stage GPU timings, audio event counters).
- **Resume playback** — a film reopens exactly where you left it. The position is
  saved every few seconds, so an unexpected shutdown costs seconds rather than the
  whole film. Films barely started are not remembered, and one watched to the end
  never resumes in the credits.
- **Continue watching** — the start screen lists your unfinished films with the
  time left; one click resumes. A moved or renamed film can be searched for on
  your drives or located by hand, keeping its position. **Close video** returns there.
- **Mini player** — a small always-on-top window with only the film, resizable
  from its edges, with play/pause, seek and volume; double-click for fullscreen.
- **Chapters** on the seek bar with preview images, **next / previous file** in
  the folder, **Auto-play next file**, **screenshots** saved next to the video,
  and the time under the mouse when hovering the seek bar.
- **New version notice** — a small check at start-up, with a link to the GitHub
  releases page; nothing about you or your files is sent.
- **Drag & drop** a film onto the window to open it; taskbar buttons and progress;
  the screen does not go to sleep during playback.
- **File associations** — register AstraGL for 17 video and 12 music formats and
  open a film or a song on double-click, with a switch in the interface to register
  or unregister. It is per-user, needs no administrator rights, and repairs itself
  if you move the portable kit to another folder.
- Frameless custom title bar, fullscreen, and a polished floating control panel.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play / Pause |
| `←` / `→` | Seek −10s / +10s |
| `Ctrl + ←` / `Ctrl + →` | Step one frame back / forward |
| `M` | Mute |
| `N` / `P` | Next / previous file in the folder |
| `PageDown` / `PageUp` | Next / previous chapter |
| `S` / `Shift + S` | Screenshot / 5-second animated clip |
| `,` / `.` | Subtitles 0.1 s earlier / later |
| `[` / `]` | Picture 0.1 s later / earlier than sound |
| `A` | A/B comparison — original, split-screen, normal |
| `C` | Diagnostics overlay — hidden, essential, full |
| `G` | GPU debug views — per-filter masks (smoothing, TAA, sharpen, deband…) |
| `Numpad 4 / 5 / 6` | Aspect ratio narrower / reset / wider |
| `R` | Aspect ratio: Auto / 4:3 / 16:9 / 2.35:1 (remembered per film) |
| Double-click | Toggle fullscreen |

---

## 💻 Requirements

- Windows 10 / 11 (64-bit)
- GPU: NVIDIA RTX 30-series / AMD RX 6000-series or newer
- The app itself is ~330 MB unpacked; FFmpeg (optional, see below) is a separate ~160 MB
  download that unpacks to ~400+ MB on disk

---

## 🚀 Download & Run

1. Download **`AstraGL Player v1.3.0`** from the [Releases](../../releases)
   page — a ready-to-play kit, no installation needed (portable).
2. Unzip it and run `AstraGL Player.exe`.
   If Windows shows **"Windows protected your PC"** (SmartScreen), click
   **More info → Run anyway**. The app is not yet signed with a paid code-signing
   certificate, so Windows does not recognize the publisher of a new version until
   enough people have run it. Softpedia has tested it as
   [100% Clean](https://www.softpedia.com/get/Multimedia/Video/Video-Players/AstraGL-Player.shtml).
3. On first launch, the app will offer a one-click **"Download FFmpeg"** button.
   FFmpeg is required for legacy and incompatible formats (AVI, DivX, MPEG-2,
   AC3/DTS audio, etc.) — used for demuxing, transcoding, and re-encoding on the
   fly so the player can handle files that WebCodecs cannot decode natively.
   Fetched directly from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) (~160 MB
   archive, ~400+ MB once unpacked, stored locally).

---

## 🔓 Full License

AstraGL Player is free to use, with no watermark and no playback limit. The license
unlocks **AI Interpolation (RIFE)** without limits. For the first 3 days AI
Interpolation is fully available; afterwards it runs 5 minutes per session (only
while a film plays with interpolation on), then switches off with a notice and the
film continues at its original frame rate.
AI trial registration sends only a pseudonymous SHA-256 identifier derived locally
from the Windows installation ID, plus the app version. The original Windows
identifier, name, email, and media information are never sent. Internet is
required only once to obtain the signed trial token.
Unlock AI Interpolation permanently with a one-time license:
**[carnio0.gumroad.com/l/mtmhki](https://carnio0.gumroad.com/l/mtmhki)**

---

## 🧱 Tech Stack

- **Electron** (Chromium runtime + Node)
- **WebGL2** — multi-pass shader pipeline (TAA, optical flow, CAS, color, HDR)
- **WebCodecs API** — hardware video decode
- **WebGPU + ONNX Runtime Web** — AI Interpolation (RIFE)
- **FFmpeg / FFprobe** — demux, transcode and probe for non-native formats
- **mp4box.js** — fragmented-MP4 parsing for the WebCodecs path

---

## 📜 License & Credits

Original application code © **Carniol Dragos** ("Sonic Vibes").
Third-party components and their licenses are listed in
[`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt) (Electron, FFmpeg,
MP4Box.js, 7-Zip, etc.). No GPL-licensed binaries are bundled with the app.

- **Developed by** — Sonic Vibes *aka* Carniol Dragos · carnioldragos@gmail.com
- **Beta testing** — Rizea Valentin
- ☕ Support us: [ko-fi.com/sonicvibes](https://ko-fi.com/sonicvibes)
