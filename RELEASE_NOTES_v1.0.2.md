# ScreensaverShoal 1.0.2

Released 26 Nov 2026.

A small aquarium screensaver for Windows 10 and 11: fish, shrimp, snails and plants living their lives across every monitor you have. There are three tanks (planted, river stones, blackwater) and three art styles. It's one 2 MB file with no installer.

## What's new

- **A new art style: Painted.** Saturated, glowing animals on near-black water, with halftone dots on the bodies, dry-brush streaks on the fins and leaves, a bit of grain and a soft vignette. Pick it under Art style in the settings. Soft is still the default.
- **Fish that actually bend.** In Painted, the fish's bodies flex as they swim: a wave runs down the body toward the tail and the fins follow it. A fish sprinting bends more than one resting. I tuned each species by hand (the tetras are deliberately calm). Shrimp and snails stay rigid, for obvious reasons.
- **Geometric is cheaper to draw.** Its shadows and light pools now come from cached sprites. It looks the same as before (I compared screenshots).
- Soft hasn't changed at all.

## Install

1. Download `ScreensaverShoal.scr` and, if you like, check it against `ScreensaverShoal.scr.sha256`:
   `Get-FileHash ScreensaverShoal.scr -Algorithm SHA256`
2. Right-click it and choose **Install**. Windows opens its screensaver settings with ScreensaverShoal selected.
3. To remove it, pick another screensaver and delete the file.

Upgrading? Just install over the old file. Your settings are kept.

## Settings

Run it with `/c`, or press Settings in the Windows dialog.

- **Tank:** planted, river stones or blackwater
- **Density:** how busy the tank is
- **Frame rate cap:** 15, 30 (default) or 60
- **Depth look:** on or off
- **Art style:** soft, geometric or painted

Run it with `/w` (or no arguments) to get the tank in a normal window, if you want it as a desktop toy. It stops drawing when your screen is off or locked.

## How light it is

Measured on my machine at 1080p with the default settings:

| | |
|---|---|
| CPU | about 3 % of one core |
| RAM | about 80 MB |
| Frame rate | a steady 30 fps |
| Start-up | 0.17 s to the first frame |
| File size | 2 MB |

Painted with bending fish costs a bit more (about 3.4 % of one core). A one-hour soak test showed no memory growth.

## Known issues

- Bending fish are Painted-only for now.
- I was aiming for under 2 % CPU and haven't got there yet. It's well inside the hard limit of 5 %, though.
- If you open an older version's settings dialog and press OK, it resets the options it doesn't know about (Cancel is safe).
- Two behaviour tests are accepted as "close enough": the cherry shrimp dodge the angelfish 99 % of the time rather than every time, and the blackwater tetra school is occasionally a little untidy.
