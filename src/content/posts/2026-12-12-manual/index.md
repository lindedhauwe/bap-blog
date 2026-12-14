---
title: Writing the manual for Boektopia
date: 2026-12-12
description: We made a Dutch manual, so Boektopia can set up and run Kaboeko without us and without knowing anything about code.
tags: [ux, design]
olr: [OLR05-I-3, OLR06-I-1]
authors: [naomi]
ai: >-
  Claude (AI) wrote the Dutch manual based on our code, FigJam board and price calculation, and started the styling. We styled it further, proofread everything carefully and changed it where needed. Claude also helped write the READMEs in the code, which we read through very thoroughly. Claude also turned our notes into this post.
draft: false
---

Boektopia has to set up and run Kaboeko at the book fair without us. The people at the stand are not programmers, so they need a manual in Dutch that explains everything: from the first cable to what to do when an error shows up on the screen.

You can leaf through the full manual here, or [download the PDF](../../files/manual-kaboeko.pdf).

<div class="flipbook" aria-label="Our manual, 32 pages">

![Page 1 of 32: cover, Handleiding Kaboeko](./page-01.jpg)

![Page 2 of 32: the creators of Kaboeko, Naomi, Femke and Linde](./page-02.jpg)

![Page 3 of 32: table of contents](./page-03.jpg)

![Page 4 of 32: about this manual, and which chapters to read when](./page-04.jpg)

![Page 5 of 32: what Kaboeko is, with a mockup of the stand and the five genres](./page-05.jpg)

![Page 6 of 32: two players, the controllers, the stamp card and the voting box](./page-06.jpg)

![Page 7 of 32: checklist for setup day](./page-07.jpg)

![Page 8 of 32: setting up, step 1 and 2, connecting everything](./page-08.jpg)

![Page 9 of 32: step 3, opening the online or offline version](./page-09.jpg)

![Page 10 of 32: starting the game with the start file, full screen and connecting the controllers](./page-10.jpg)

![Page 11 of 32: calibrating the controllers, sound and testing](./page-11.jpg)

![Page 12 of 32: how a game goes, in six steps](./page-12.jpg)

![Page 13 of 32: the start screen, calibration screen and genre screen](./page-13.jpg)

![Page 14 of 32: the five minigames and the task of each player](./page-14.jpg)

![Page 15 of 32: screenshots of the five minigames](./page-15.jpg)

![Page 16 of 32: the voting box, how it works](./page-16.jpg)

![Page 17 of 32: what to do with the voting box every day, and its webpage](./page-17.jpg)

![Page 18 of 32: what you see on the webpage and troubleshooting](./page-18.jpg)

![Page 19 of 32: more voting box troubleshooting](./page-19.jpg)

![Page 20 of 32: daily use, in the morning, during the day and in the evening](./page-20.jpg)

![Page 21 of 32: moving the game to another place](./page-21.jpg)

![Page 22 of 32: the error screen](./page-22.jpg)

![Page 23 of 32: error codes KB-01 to KB-13](./page-23.jpg)

![Page 24 of 32: error codes KB-21 and KB-22 and problems without an error screen](./page-24.jpg)

![Page 25 of 32: more problems and restarting everything](./page-25.jpg)

![Page 26 of 32: the last step of restarting](./page-26.jpg)

![Page 27 of 32: the cheat sheet](./page-27.jpg)

![Page 28 of 32: contact](./page-28.jpg)

![Page 29 of 32: appendix for technicians, how the game is made and installed](./page-29.jpg)

![Page 30 of 32: keys for testing and the hardware](./page-30.jpg)

![Page 31 of 32: the final version, controller settings and the voting box](./page-31.jpg)

![Page 32 of 32: back cover with the creators and the logos of Howest and Devine](./page-32.jpg)

</div>

## What did we do?

### Starting from what we had

We didn't write everything from scratch. We gave Claude the needed information about our installation. After that, Claude wrote the manual in Dutch, and started styling it. We then proofread everything carefully, styled, and changed it where needed.

### What's in it

- what Kaboeko is, and who takes care of what
- setting up, step by step
- how a game goes, and the five minigames
- the [voting box](../2026-12-11-voting-box/)
- daily use: mornings, evenings and moving the stand
- all **error codes** (KB-01 to KB-22), with what to do for each one
- a one-page **cheat sheet**
- a separate appendix for technicians

### Writing for people who aren't programmers

- Boektopia's laptop runs **Windows**, so we explain the offline version for someone who has never opened a terminal.
- We split that part into **"only the first time"** and **"every time you start the game"**, because it was confusing as one list.
- The first pages say what to read when: setting up for the first time, daily use, or an error on the screen.

### Same style as the cost estimate

We styled the manual like our [cost estimate](../2026-12-12-cost-estimate/): a cover, a table of contents, Oswald for the titles, Andika for the text, and the same tables. We took all prices out, because those are already in the cost estimate.

### Update 14 December

- Boektopia now starts the game by **double-clicking a start file**, without typing anything.
- We changed the **error messages**. Children only see what isn't working and that someone from Boektopia is coming. The code for the staff is small, at the bottom.
- The chapter on the voting box is updated: the box makes its own wifi with a webpage for the results, and each LED strip has 29 LEDs.
- The code now has a `README.md` for our teachers and a `BOEKTOPIA.md` for Boektopia.