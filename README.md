# 装甲都市 参号  /  ARMORED CITY No.3

A single-file, real-time 3D city tour: an invented fortress metropolis that
breathes, folds itself into the ground, gives birth to a colossus and comes back
up — one continuous take, 5 min 17 s, cut to the whole of the supplied track.

* `final.html` — the work. Open it in LibreWolf.
* `draft.html` — the first cut that was sent out for review.
* `feedback.md` — the review, unedited.

---

## Running it

1. Open `final.html` **from this folder** (the folder that contains the
   soundtrack) in LibreWolf — `file://` is fine, no server is used or needed.
2. **Click once anywhere.** Browsers will not start audio without a gesture;
   the tour begins on that click.
3. Watch it to the end. It runs 5:17, exactly as long as the music.

| key | |
|---|---|
| click | begin |
| `H` | hide / show the overlay |
| `P` | performance readout (fps, frame time, render resolution, faces) |
| `F` | fullscreen |
| `Space` | pause / resume |
| `R` | restart |

Designed for a 1920 × 1080 frame; it adapts to any window shape.

---

## External resources — full disclosure

**One required local resource:**

* **`Beautiful World (2021 Remastered).flac`** — 宇多田ヒカル, *Beautiful World
  (2021 Remastered)*, 96 kHz / 24-bit stereo, 317.4 s. Loaded by exactly this
  relative filename via `<audio src="…">`, decoded and played by LibreWolf
  itself. It is **not embedded** in the HTML in any form, and it is **excluded
  from Git** (see `.gitignore`).

**Nothing else is fetched, from anywhere.** `final.html` contains:

* no JavaScript libraries or frameworks — all rendering, geometry, camera work
  and scheduling is written in the file;
* no WebGL, no canvas 3D context, no shaders (this build of LibreWolf has no
  working WebGL, so the entire picture is produced by a hand-written software
  rasteriser);
* no web fonts — typography uses fonts already installed on the system
  (Helvetica/Arial/Segoe UI plus a Japanese face from the "Yu Gothic" /
  "Hiragino Kaku Gothic ProN" / "MS Gothic" stack, with the browser fallback);
* no images, textures or sound effects — every pixel is generated at run time;
* no network requests of any kind (no CDNs, no telemetry, no fonts, no audio
  streams). The only `url(...)` in the file is a `data:` URL the page builds for
  its own film-grain texture.

**One derived asset is embedded, and it is not audio.** To keep the picture
locked to the music even if the analyser is unavailable, the file carries a
compact *feature score*: loudness and three band energies sampled from the track
at 20 Hz, quantised to 8 bits and base64-encoded (~34 KB of text). It is a
curve describing the music's dynamics — roughly what a waveform overview looks
like — and contains no audio samples; the soundtrack itself is always played
from the `.flac`.

---

## How it is made (short version)

* **Renderer** — a scanline software rasteriser: convex polygon fill with a
  reciprocal-depth z-buffer, near-plane clipping in view space, Liang–Barsky line
  clipping, flat shading with a single directional light and exponential
  distance fog, a deferred additive glow buffer at 320 × 180 with a separable
  box blur, composited by the browser's own compositor via a second canvas with
  `mix-blend-mode: plus-lighter`.
* **Resolution** — the frame is rasterised **at native size, up to 1920 × 1080**,
  and handed to the compositor 1:1. If a machine cannot hold the frame budget,
  a fallback scaler may reduce the internal resolution — but it is only allowed
  to act **on a shot cut**, never mid-shot, so the image never changes sharpness
  while the camera is moving. The `P` readout always reports the true numbers.
* **Measured** on the review machine's class of hardware: 5–17 ms per frame at
  1920 × 1080 (≈ 60–200 fps of headroom), the costliest moments being the
  street-level canyons.
* **World** — ~800 procedurally generated towers with setbacks and rooftop
  plant, eight radial avenues, three ring roads, a 48-segment armour wall with
  gate towers, an elevated monorail with six trains, a pylon ring, skybridges, a
  700 m geofront shaft with lit rings, a pyramid HQ and a 430 m colossus.
* **Direction** — 16 shots with keyframed or procedural cameras, authored
  against an automated collision checker (the camera is verified clear of every
  building and of the wall for the whole take).

## What this revision changed, in response to `feedback.md`

1. The mouse cursor is hidden for the whole tour and comes back at the end.
2. The picture is now rasterised at **native 1920 × 1080** instead of being
   upscaled 3–6× — the single largest change. Sharpness, aliasing and window
   texture all follow from it.
3. Text: captions are roughly twice the size on a soft scrim; corner readouts
   are larger, brighter and given a real shadow; the title card is shorter.
4. The ending: no cut at 5:15 — the pale shot now holds and fades with the
   music, which is followed by a quiet end card and the return of the cursor.
5. The resolution scaler can no longer change mid-shot (and is now rarely
   needed at all).
6. Shot grammar: the corridor has been broken up — an overhead descent, a low
   pass over the water, a three-centimetre-high shot looking up, an off-axis
   street dolly with the light behind the camera, an ascent out of the shaft
   *while the city folds down around it*, and a held pale closing shot.
7. The sector readout is now a legible ascending route that changes seven times
   in five minutes instead of on every cut.
8. Building variety (setbacks, crowns, rooftop plant) and more skybridges, so the
   aerials stop looking like the same block four times.

## Files

| file | |
|---|---|
| `final.html` | the work, single file, no dependencies |
| `README.md` | this file |
| `feedback.md` | the independent review, unedited |
| `draft.html` | the reviewed first cut (kept in history) |
| `Beautiful World (2021 Remastered).flac` | the soundtrack — **not tracked by Git** |
