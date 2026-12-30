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

## In the headset

- **Passthrough:** on headsets that support it, you start out seeing your room. The **Passthrough** button switches to the full landscape.
- **Music bar:** shows all six instrument tracks. Point at a row and pull the trigger to pick that instrument.
- **Layout:** tempo and instruments on the left, play modes (Play, Stop, Record, Score mode) in front, landscapes on the right.

## Play along

Pick a tune from the **Landscape** menu, or from the list on your left in VR. Each has its own scenery and backing band, and the melodic pads follow its key.

**Music** sets how the tune is used:

- **Backing band:** plays behind you.
- **Saved tracks:** loads its parts into the instrument tracks, so they show in the landscape and timeline, loop with your layers and can be played in score mode.
- **Off:** only your own tracks play.

Ode to Joy, Canon in D, Mountain King, The Entertainer, When the Saints, Greensleeves, Amazing Grace, Drunken Sailor, Auld Lang Syne, Jingle Bells.

The tunes are traditional or by long-dead composers. The arrangements are written as notes in `index.html` and synthesized in the browser; no recordings are used.

## Status

Prototype. VR mode has run on a headset. Passthrough, the music bar and the score mode button have only been tested in a WebXR emulator so far.
