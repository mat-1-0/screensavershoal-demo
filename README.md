# ScreensaverShoal

**Simulation** · started 19 November 2026 · Rust · Direct2D

### A living aquarium in about 3 % of one CPU core.

A stylised aquarium screensaver with schooling fish, shrimp and predators, built to a strict CPU and memory budget.

## The problem

A screensaver runs for hours on machines people want to keep cool and quiet. It had to look alive and cost almost nothing.

## Screenshots

![A dark aquarium scene with tall green plants, a school of orange-and-white fish, a large spotted gourami, angelfish and a small blue shrimp over dark sand.](screenshots/01-planted-tank.webp)
*Planted tank*

![An aquarium of grey and tan river stones on pebbly sand, with a school of silvery striped fish, gold-and-black barbs, red shrimp and a green predator fish under shafts of light.](screenshots/02-river-stones.webp)
*River stones*

![A dark brown aquarium with fallen branches, green plants and floating leaves at the top; a spotted gourami, red-and-blue neon tetras, a cyan betta and yellow shrimp swim among them.](screenshots/03-blackwater.webp)
*Blackwater*

![A teal aquarium drawn in flat angular shapes: faceted green plants, a large spotted gourami, a school of black-headed fish, angelfish, small guppies with coloured tails and a grey rock on a brown gravel floor.](screenshots/04-geometric-planted.webp)
*The same planted tank in the geometric art style*

## What it does

- **Fish that school.** Flocking and steering behaviours, predators that hunt, and shrimp that graze the bottom.
- **A day in the tank.** The light changes through the day, and there's a feeding time.
- **Depth and styles.** A 2.5D depth look, three tanks (planted, river stones and blackwater) and three switchable art styles: soft, geometric and painted.
- **A measured budget.** Every release passes a soak test and a measured CPU check against a hard limit of 5 % of one core.

## How it works

**Simulate** (schooling and hunting) → **Light** (day cycle) → **Render** (Direct2D, 2.5D) → **Measure** (CPU and soak)

## Under the hood

A Windows screensaver in Rust and Direct2D. Fish school, shrimp graze, predators hunt, and the light changes through the day, all within a hard limit of 5 % of one CPU core.

It went from first commit to v1.0 in two days, then gained a 2.5D depth look (v1.0.1) and switchable art styles (v1.0.2). Each release passed a soak test and a measured CPU budget.

## By the numbers

| | |
|---|---|
| **2 days** | first commit to v1.0 |
| **3.09 %** | CPU of one core in v1.0.2, against a hard limit of 5 % |
| **3** | releases in a week |
| **250** | commits |

## In this repository

- **Download:** `ScreensaverShoal.scr` v1.0.2 is on the [Releases](../../releases) page. Right-click it and choose Install (Windows 10 and 11, x64).
- [RELEASE_NOTES_v1.0.2.md](RELEASE_NOTES_v1.0.2.md): what is in the release and how to install it.

## About this repository

This is a public showcase. The source code lives in a private repository; this repo shows what the project delivers: screenshots, sample outputs and release notes.

More on the project: [https://portfolio.mat2s.com/projects/screensavershoal/](https://portfolio.mat2s.com/projects/screensavershoal/)

Built by Mat ([GitHub](https://github.com/mat-1-0)). All rights reserved unless a LICENSE file says otherwise.
