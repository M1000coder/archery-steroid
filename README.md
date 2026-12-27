# 🏹 Archery Steroid

**Draw weight, arrows and scores measured.**

Built for archers and bowhunters in training: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Score log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Archery Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Arrow speed estimate: Draw weight (lb) = 45, Arrow weight (grains) = 350 → **161.00 fps**
- Kinetic energy: Arrow grains = 350, Speed (fps) = 180 → **25.19 ft-lb**
- Momentum: Arrow grains = 350, Speed (fps) = 180 → **0.28 slug-ft/s**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/archery-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Score log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Arrow speed estimate** (fps)
- **Kinetic energy** (ft-lb)
- **Momentum** (slug-ft/s)
- **Score average** (points/arrow)
- **Group size MOA** (MOA)
- **Draw length guide** (inches)
- **Arrow spine guide** (spine)
- **Practice arrows weekly** (arrows)
- **Target face cost per round** (€)
- **Wind drift** (cm)
- **Score improvement** (points)
- **Competition travel split** (€)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
