---
title: "Adding a calibration screen"
date: 2026-12-06
description: We added a calibration screen before the minigames, so both controllers are in the right position and kids see right away what to do.
tags: [ux, design]
olr: [OLR03-T-4, OLR05-I-3]
authors: [naomi]
ai: >-
  Claude (AI) rewrote our draft text to make it clearer and shorter.
draft: false
---

The controllers need to be calibrated so they're in the right position on the screen. We added a calibration screen that appears after the intro screen and before the minigames, and we made it as simple as possible.

## How it works

- **Show, don't tell:** a drawing of the stand and a short animation of the controller being placed in the holder, with an arrow pointing at it. Kids see immediately what to do, without reading anything.
- **Colour per player:** each player has their own colour, and we added a label for colorblind players.
- **Progress bar:** a bar around the circle shows how far the calibration is.
- **Status text:** while a player is calibrating it says "Wachten...". When that player is done, a checkmark appears with "Klaar!".

When both players are done, the game moves on to the next screen.

## From first version to final

My first version looked a bit different:

![First version of the calibration screen](calibration-screen-v1.png)

In the final version the UI is cleaner, mainly because the progress bar is more obvious:

![Final version of the calibration screen](calibration-screen-final.png)

This is what it looks like when one player is done:

![One player has finished calibrating](calibration-screen-done.png)
