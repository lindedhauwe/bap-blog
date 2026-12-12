---
title: Writing the manual for Boektopia
date: 2026-12-12
description: We made a Dutch manual, so Boektopia can set up and run Kaboeko without us and without knowing anything about code.
tags: [ux, design]
olr: [OLR05-I-3, OLR06-I-1]
authors: [naomi]
ai: >-
  Claude (AI) wrote the Dutch manual based on our code, FigJam board and price calculation, and started the styling. We styled it further, proofread everything carefully and changed it where needed. Claude also turned our notes into this post.
draft: false
---

Boektopia has to set up and run Kaboeko at the book fair without us. The people at the stand are not programmers, so they need a manual in Dutch that explains everything: from the first cable to what to do when an error shows up on the screen.

You can leaf through the full manual here, or [download the PDF](../../files/manual-kaboeko.pdf).

<div class="flipbook" aria-label="Our manual, 36 pages">

![Page 1 of 36: cover, Handleiding Kaboeko](./page-01.jpg)

![Page 2 of 36: the creators of Kaboeko, Naomi, Femke and Linde](./page-02.jpg)

![Page 3 of 36: table of contents](./page-03.jpg)

![Page 4 of 36: about this manual, and which chapters to read when](./page-04.jpg)

![Page 5 of 36: what Kaboeko is, with the five genres and minigames](./page-05.jpg)

![Page 6 of 36: how long one game takes](./page-06.jpg)

![Page 7 of 36: what our team delivers and what Boektopia orders or rents](./page-07.jpg)

![Page 8 of 36: the rest of the order list and the start of the setup checklist](./page-08.jpg)

![Page 9 of 36: checklist for the controllers, sound, voting box and stamp route](./page-09.jpg)

![Page 10 of 36: setting up, step 1, connecting everything](./page-10.jpg)

![Page 11 of 36: turning on the computer and opening the online or offline version](./page-11.jpg)

![Page 12 of 36: starting the offline version, full screen and connecting the controllers](./page-12.jpg)

![Page 13 of 36: connecting and calibrating the controllers](./page-13.jpg)

![Page 14 of 36: setting up the sound and testing](./page-14.jpg)

![Page 15 of 36: how a game goes, in six steps](./page-15.jpg)

![Page 16 of 36: the start screen and the calibration screen](./page-16.jpg)

![Page 17 of 36: the five minigames and the task of each player](./page-17.jpg)

![Page 18 of 36: good to know, and the adventure minigame](./page-18.jpg)

![Page 19 of 36: the humour and history minigames](./page-19.jpg)

![Page 20 of 36: the fantasy and detective minigames](./page-20.jpg)

![Page 21 of 36: the voting box and what to do every morning](./page-21.jpg)

![Page 22 of 36: the voting box in the evening, the results and troubleshooting](./page-22.jpg)

![Page 23 of 36: what to do with other voting box problems](./page-23.jpg)

![Page 24 of 36: daily use, in the morning, during the day and in the evening](./page-24.jpg)

![Page 25 of 36: moving the game to another place](./page-25.jpg)

![Page 26 of 36: the error screen](./page-26.jpg)

![Page 27 of 36: error codes KB-01 to KB-12](./page-27.jpg)

![Page 28 of 36: error codes KB-13 to KB-22 and problems without an error screen](./page-28.jpg)

![Page 29 of 36: more problems and restarting everything](./page-29.jpg)

![Page 30 of 36: the last step of restarting](./page-30.jpg)

![Page 31 of 36: the cheat sheet](./page-31.jpg)

![Page 32 of 36: contact](./page-32.jpg)

![Page 33 of 36: appendix for technicians, how the game is made](./page-33.jpg)

![Page 34 of 36: keys for testing and the hardware](./page-34.jpg)

![Page 35 of 36: the sensors and controller settings](./page-35.jpg)

![Page 36 of 36: back cover with the logos of Howest and Devine](./page-36.jpg)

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

## Next steps

- Add our contact email address to the manual.
- Print the manual.
- Add a manual as a README file in the directory with the code, so Boektopia can also find it there.
