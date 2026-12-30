# LoopScapeXR

A loop station and rhythm game for the browser and WebXR. Each layer of your song grows part of a 3D landscape.

It is a single file, `index.html`, with no build step. Three.js loads from cdnjs.

## Run it

On a computer, open `index.html` in a browser.

VR needs an HTTPS address. With GitHub Pages: **Settings → Pages → Deploy from a branch → `main`, `/ (root)`**, then open `https://alanhcl.github.io/LoopScapeXR/` in the headset's browser and press **Enter VR**.

## Play

| Action | Flat screen | VR |
|---|---|---|
| Play a pad | `A S D F G H J K`, or click | Strike it from above |
| Switch instrument | `1`–`6` | Point at the panel, pull the trigger |
| Record | `R` | Panel |
| Play / stop | `Space` | Panel |
| Tap tempo | `T` | Panel |
| Undo | `U` | Panel |
| Octave down / up | `Z` / `X` | Not available |

Instruments: drums, bass guitar, chords, lead, electric guitar, acoustic guitar. Sounds are synthesized in the browser.

**Score mode** plays back the current instrument's part as notes for you to hit.

## Status

Prototype. VR mode has been tested in a WebXR emulator, not yet on a headset.
