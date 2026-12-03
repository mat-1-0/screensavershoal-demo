# ScreensaverShoal 1.0.2

Released 2026-11-26. `ScreensaverShoal.scr` 2,097,664 bytes, sha256
`8b9c6e83656f98426dc418afb91f9c9d7ccc83410a9c3f9e400e22fe85cc45ae`, built at `a776c9d`; tag
`v1.0.2`.

An aquarium screensaver for Windows 10 and 11 (x64): a small tank of fish, shrimp, snails and
plants, drawn with Direct2D, that keeps its own life going on every monitor. Three tanks to
choose from (planted, river stones, blackwater), three art styles, one small file, no installer.

## What is new in 1.0.2

* **A third art style: painted.** The new **Painted** entry in the settings' Art style list draws
  saturated, glowing animals on near-black water: halftone dots on the bodies, dry-brush streaks
  on fins and leaves, fine grain over the background and a soft vignette. It works with the depth
  look on and off. Soft stays the default.
* **Fluid fish, in painted.** In the painted style the fish's bodies bend and flow as they swim:
  a wave runs along each body, growing toward the tail, and the tail and fins follow it. A fish
  swimming hard bends more and faster; a resting fish barely bends. Each species is tuned by
  hand (the neon and cardinal tetras calmly). Shrimp and snails keep rigid bodies.
* **Geometric: shadows and light pools from the sprite atlas.** Geometric's soft shadows and
  light pools are now drawn from cached sprites with an exact fade, which costs less to draw;
  to the eye they look as in 1.0.1 (3 of the 12 reference pictures change by under 0.01 of a
  colour level on average).
* **Soft is unchanged:** with the soft style, 1.0.2 draws every frame as 1.0.1 does.

## Install

1. Download `ScreensaverShoal.scr`. Check it against `ScreensaverShoal.scr.sha256`
   (`Get-FileHash ScreensaverShoal.scr -Algorithm SHA256`).
2. Right-click `ScreensaverShoal.scr` and choose **Install**. Windows opens its screen saver
   settings with ScreensaverShoal selected.
3. To remove it, pick another screen saver in the same dialog and delete the file.

Upgrading from 1.0.1 or 1.0.0: install the new file over the old one. Your settings are kept.

**Known: saving in an older version's dialog resets what it does not know.** 1.0.1 shows a saved
"painted" as Soft, and pressing OK in its dialog writes soft. 1.0.0 writes only tank, density
and frame rate, so pressing OK in its dialog sets the depth look and the art style back to their
defaults (on, soft). Your other choices are kept. Cancel in an older dialog changes nothing.

## Modes

| Switch | What it does |
|---|---|
| `/s` | The screensaver: full screen on every monitor; mouse movement past a small threshold, a key or a click ends it. |
| `/c` | The settings dialog. |
| `/p <hwnd>` | The live preview inside the Windows settings thumbnail. |
| `/w` or no arguments | A normal resizable window, for people who want the tank as a desktop toy. |

Drawing stops while the display is off, the session is locked or the window is fully hidden.

## Settings

Five choices, in `/c`, stored in `%APPDATA%\ScreensaverShoal\settings.toml`:

* **Tank:** planted, river stones or blackwater.
* **Density:** how many animals live in the tank.
* **Frame rate cap:** 15, 30 (default) or 60 frames per second.
* **Depth look:** on (default) or off.
* **Art style:** soft (default), geometric or painted.

A missing or broken settings file, or a missing or unknown value, falls back to the defaults.

## Resources (specification 3.1)

Hard limits are requirements; targets are the aim. Measured on the owner's machine, one
1920x1080 monitor, quiet machine.

**Default settings** (planted tank, medium, cap 30, depth look on, soft): the packaged v1.0.2
`.scr`, 2026-11-24 (warm-up 10 minutes, 60-second sample).

| Measure | Hard limit | Target | Measured, v1.0.2 | 1.0.1 | Status |
|---|---|---|---|---|---|
| Private working set (RAM) | 1 GB | under 100 MB | 81.3 MB; private bytes 144.8 MB | 80.6 MB; private bytes 143.6 MB | Reported only (D-036). |
| CPU, average over 60 s | 5 % of one core | under 2 % of one core | 3.09 % | 3.81 % | Target missed (D-019, D-041). |
| Frame rate | capped (default 30) | steady at the cap | 30.0 fps, steady | 30.0 fps | |
| Binary size | 50 MB | under 10 MB | 2048 KB | 2000 KB | |
| Start to first frame | 2 s | under 0.5 s | 171 ms | 322 ms | |

**Painted, with fluid fish** (planted, medium, cap 30, depth look on, painted; warm-up 5 minutes,
60-second sample): CPU 3.38 % of one core, 30.0 fps steady, Working Set - Private 134.1 MB,
private bytes 154.6 MB; within the hard limits.

**Cost of each style** (`--frame-cost`, 1080p, medium, seed 1, depth look on, 600 frames, lower
of two runs, mean microseconds per frame; each against soft on the same tank; the rule is under
+60 %). Every style is within the rule.

| Tank | soft | geometric | painted |
|---|---|---|---|
| planted | 238 µs | 189 µs (-21 %) | 267 µs (+12 %) |
| river stones | 173 µs | 194 µs (+12 %) | 248 µs (+43 %) |
| blackwater | 190 µs | 162 µs (-15 %) | 225 µs (+18 %) |

**Soak.** 60 minutes of the packaged `.scr` in `/w`, kept drawing throughout, private bytes at
minute 60 against minute 5, no growth beyond 5 % allowed (D-030): 143.5 MB at minute 5 and at minute 60, +0.0 %
(2026-11-25; 1.0.1: +0.35 %). All 56 one-minute samples steady at 30 fps.

**Install check (owner).** Passed (2026-11-26; owner, via Jarvis: "v1.0.2 install check
passed."): install, the dialog and its keyboard, saving painted, painted full screen with fluid
fish, geometric and soft, soft with the depth look off, v1.0.1's dialog reading the new file;
no differences reported.

**Memory: reported only (owner, 2026-11-21, D-036).** Both measures are given: Windows' "Working
Set - Private" counter and private bytes, which the gate's 1 GB check uses.

## Known

* Fluid fish are in the painted style only; geometric and soft keep rigid bodies.
* The 2 % CPU target stays missed (D-019, D-041); the hard limits are met (figures above).
* The food-scale test reads the default scales (deferred since 1.0.1, D-037).

## Accepted misses (specification 3.3, M3)

As in 1.0.1 (owner, 2026-11-21, D-036); the simulation is unchanged since. Both tests stay
`#[ignore]`d with the acceptance in their text.

* **Cherry shrimp darting away from the angelfish (planted tank): improved, accepted.** 99.2 %
  of the angelfish's entries into the shrimp's space are answered within 0.3 s (M7.1).
* **Blackwater cardinal tetra school: accepted.** The heading spread stays under 25 degrees on
  92.9 / 97.7 / 83.7 % of steps on seeds 1-3 (needs 90 %).
