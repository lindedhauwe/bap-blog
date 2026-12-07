---
title: Completing the docking station
date: 2026-12-03
description: We connected the two controllers, the buttons and the screen, and built everything into one box.
tags: [development]
olr: [OLR04-I-2, OLR02-I-1]
authors: [femke]
ai: >-
  Claude (AI) made the cable plan for the coiled cord, and turned our Dutch notes into this English post.
draft: false
---

## What did we do?

Until now, we had tested every part of our installation **separately**. Today we started **connecting everything together**:

- The **two controllers**
- The **two arcade buttons**
- The **screen** 

Then we built it all into **one box**: our **docking station**. Underneath will be filled with books that we will decorate ourselves too.

We were allowed to **borrow two arcade buttons** from school.

<div class="carousel" aria-label="Connecting everything">

![Connecting the controllers and the buttons to the ESP32](connecting01.jpg)

![Testing the connections](connecting02.jpg)

![The ESP32 on the breadboard](esp32-breadboard.jpg)

![The wiring under the arcade buttons](buttons-wiring.jpg)

![Both arcade buttons connected to the ESP32](buttons-esp32.jpg)

</div>

Then we put everything together: the ESP32 and the breadboard went inside the box, the two buttons on the lid, and the controllers on their cables. For now, the controllers are taped up, with **"boven"** (top) and **"onder"** (bottom) written on them so we know which way to hold them.

<div class="carousel" aria-label="Putting the buttons and controllers together">

![The ESP32 and breadboard inside the box, with the buttons wired to the lid](box-inside.jpg)

![The lid with the two buttons, seen from above](box-face.jpg)

![The closed box with the buttons and a controller next to it](box-side.jpg)

![A controller with "boven" (top) written on it](controller-top.jpg)

![The other side of the controller, with "onder" (bottom)](controller-bottom.jpg)

![The end of the controller, where the cable comes out](controller-end.jpg)

</div>

Once everything was connected, we hooked it up to the **screen**.

<div class="carousel" aria-label="The docking station with the screen">

![The start screen of our game on the big screen](screen-start.jpg)

![The docking station with the two buttons in front of the screen](docking-station-setup.jpg)

</div>

### The box

We looked for a **proper box** to hold everything, and chose a **medium cardboard box from bpost** (310 × 220 × 98 mm). It comes in a set of 5 for **€13.45**.

![The bpost box we chose](bpost-box.jpg)

## Learning to solder

This week, a **fellow student** gave us a **quick soldering course**. Thanks to that, we could **solder everything ourselves**!

## Problems along the way

### The coiled cord didn't work

For the accelerometers, we first planned to use a **coiled cord** between each controller and the docking station. With the help of **Claude**, we made a **cable plan** for each player: from the accelerometer in the controller, through the coiled cord and an RJ10 socket, to the ESP32 in the docking station.

![The cable plan per player](cable-plan.jpg)

<div class="carousel" aria-label="The parts for the coiled cord">

![The coiled cords](coiled-cord.jpg)

![A coiled cord with its RJ10 plug, next to the RJ10 sockets](coiled-cord-hand.jpg)

![The accelerometer with Dupont wires](mpu-wires-01.jpg)

![The accelerometer with Dupont wires, from another angle](mpu-wires-02.jpg)

</div>

We **soldered** the wires of the coiled cord ourselves, connected everything to the ESP32, and checked the connections with a **multimeter**.

We tried it, but found out it **didn't pass on any data**.

So we switched to **regular USB cables**, which do work.

### The 3D-printed shells

We also had **3D-printed shells** made for the controllers. They'll only arrive on the day of our test at school, but we've already heard that **a few prints failed** or turned out **more fragile than expected**. So we're going to **try printing them again**.

<div class="carousel" aria-label="3D printing the controller shells">

![The first layers of a shell on the 3D printer](3d-print01.jpg)

![Two shell halves on the printer, with a lot of stringing](3d-print02.jpg)

![Two shell halves almost finished](3d-print03.jpg)

![The inside of two printed halves](3d-print04.jpg)

![The outside of two printed halves](3d-print05.jpg)

![An end piece with its support structures](3d-print06.jpg)

![Printing the end pieces](3d-print07.jpg)

![The inside of a newer print](3d-print08.jpg)

![The side of a shell half, with the snap-fit hooks](3d-print09.jpg)

![A printed shell half in the hand](3d-print10.jpg)

![The inside of a shell half, up close](3d-print11.jpg)

</div>

## What we added

### Holders for the controllers

We're now also adding **two holders** for the controllers on the docking station. Players put the controllers back in them between games, and that helps us **calibrate the controllers** in between: they're always in the same position, so the game knows where "still" is.

## Next steps

- Get everything ready for the [test at school](../2026-12-04-user-test-school/) tomorrow.
- Update the game as well as we can with the points we noticed during our [last library test](../2026-12-02-user-test-library-2/).
- Go through the **OLRs** for each discipline and see what we still need to prepare.
