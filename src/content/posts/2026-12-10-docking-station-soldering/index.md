---
title: Soldering the docking station
date: 2026-12-10
description: We moved the electronics of our docking station from a breadboard to a soldered board with Wago connectors, designed a cover for the box, and looked into magnets for the controller holders.
tags: [development, design]
olr: [OLR04-I-2, OLR02-I-1]
authors: [femke]
ai: >-
  Claude (AI) made both soldering plans, gave advice about the magnets, and wrote a report of my soldering days that I used for this post. I did the soldering and measuring myself. Claude also turned my Dutch notes into this English post.
draft: false
---

## What did we do?

At our [test at school](../2026-12-04-user-test-school/), the development expert told us that for the jury, everything should be **soldered onto a board** with **proper cables**, not prototype jumper wires. Our coach Simon said the same in our [last coach meeting](../2026-12-07-coach-meeting-5/): everything has to sit firmly, and it's best to use connectors, so you can fix a broken part at Boektopia without soldering.

So this week, we **replaced all the jumper wires with proper wiring**, and moved the whole circuit of our docking station onto a **soldered board**.

![Spools of wire](wire-spools.jpg)

## Soldering plan, version 1

With the help of **Claude**, we made a first **soldering plan**: the **ESP32-S3**, the **two controllers** and the **two buttons** on a **10 × 10 cm perfboard**. It's the same circuit as on our breadboard, with the same code and pins.

- The **ESP32-S3** sits in **female headers**, so we can still take it out.
- The cables of the controllers and the buttons go into **blue screw terminals** at the bottom of the board.
- A table shows **which wire goes where** for each player, and the plan lists the **order of work** step by step.

![Our first soldering plan, with the ESP32-S3, the screw terminals and a table of which wire goes where](soldering-plan-v1.jpg)

### Ordering the parts

We ordered **perfboards** and **screw terminals** online. But the order was **delayed**, so we decided to get **Wago connectors** from GAMMA instead. They also gave us a solution for **replaceable controllers**: if a controller breaks, you just open the levers and take it out.

In the end, because of a mistake by the courier, we had to **order everything again**, and now we have it all **twice**, haha.

## Wednesday: soldering

By Wednesday, **more than half** was already soldered onto one board. After that, it was mostly about figuring out **how to set up the Wagos**.

<div class="carousel" aria-label="Soldering on Wednesday">

![The perfboard with the female headers for the ESP32-S3](wednesday01.jpg)

![A wire with a red spade connector](wednesday02.jpg)

![The spade connector from another angle](wednesday03.jpg)

![The back of the perfboard with the first soldered joints](wednesday04.jpg)

![The ESP32-S3 on the perfboard, with the first wires](wednesday05.jpg)

![The back of the board with the soldered power rails](wednesday06.jpg)

![The two button switches with spade connectors on the wires](wednesday07.jpg)

</div>

## Thursday: soldering plan, version 2

We made a **new soldering plan with Wagos**. But we already **deviated from it** for the buttons: we simply **attached them directly**.

![Our second soldering plan, with Wago connectors at the bottom](soldering-plan-v2.jpg)

By the end of Thursday, **everything was attached and labelled**.

<div class="carousel" aria-label="The finished board on Thursday">

![The finished board with the ESP32-S3, and labels on the cables: P1 cont., P1 knop, P2 cont., P2 knop](thursday01.jpg)

![The back of the finished board](thursday02.jpg)

</div>

### What changed

- **Breadboard → soldered perfboard.** The whole circuit (ESP32-S3, two MPU-6050 controllers, two buttons) is now on a 10 × 10 cm perfboard. The ESP sits in female headers, so it can still be taken out.
- **Power rails made by hand.** A perfboard has no built-in + and − rails. A **classmate** suggested soldering a whole row of holes together. We laid a bare wire along two rows and soldered it into every hole, with **three empty rows in between** so the rails can never touch.
- **Screw terminals → Wago connectors.** Every controller wire now leaves the board as a short "pigtail" and goes into a **Wago lever connector**. If a controller breaks, we flip the levers and take it away.
- **The buttons stay detachable at the switch.** The microswitches already have **spade connectors**, so we soldered the button wires straight to the board wires (with heat shrink) instead of using Wagos. We had also run out of them.
- **Strain relief and labels.** The wires are tied down at the edge of the board, and every bundle has a **tape label** (P1 cont., P1 knop, …).

### What went wrong (and how we fixed it)

- **Both controllers gave "status 4"** (the sensor was not found). Because both failed at once, we looked for a **shared cause** and measured step by step with a **multimeter**.
- **A bad solder joint.** Player 2's power wire looked fine, but measured only **0.86 V instead of 3.3 V**. We measured at the rail (3.3 V), before the Wago (0.86 V) and after it (0.86 V). That located the fault on the board: a **cold joint**. Re-soldering it brought back 3.3 V.
- **Forgotten wire colours.** We no longer remembered which USB cable colour went to which pin inside the controllers. That led to a mix-up: player 2's power wires were briefly **connected the wrong way round**, and the MPU and the ESP got **very hot**. We unplugged right away, checked the colours on the MPU itself, and reconnected **function to function** (VCC to VCC, GND to GND).
- **The upload failed.** The Arduino IDE had selected the **wrong port**.
- **Loose wire strands** fanned out at some joints. They were harmless as long as they only touched an empty hole, but could cause a short later, so we trimmed them.

After the mix-up with the wire colours, we **wrote down the connection** between the MPU cables and the board for each player.

<div class="carousel" aria-label="Our sketches of the wire colours per player">

![Sketch for player 1 (blue): which wire colour goes from each MPU pin to the board](wiring-p1.jpg)

![Sketch for player 2 (red): which wire colour goes from each MPU pin to the board](wiring-p2.jpg)

</div>

### What went well

- **The multimeter saved the day.** Checking the connections before powering on, and measuring the voltage along the path, turned guessing into finding.
- **Both controllers work** on the new board, with the same code and pins as on the breadboard.
- The board is **much cleaner and sturdier**, and the controllers and buttons can be **swapped without soldering**.

### Our takeaways

1. **Measure before you power on:** 3V3 to GND must never beep.
2. When something fails on **both sides**, look for what they **share**.
3. **Wire colours mean nothing until you write them down.** Always connect function to function.

## A cover for the box

We also designed a **cover** for the docking station box, in the style of our game: a **lid** with room for the two buttons, the **"Het land van Kaboeko"** logo on the front and back, and a **"Speler 1"** (player 1) and **"Speler 2"** (player 2) side, each with icons from the minigames.

<div class="carousel" aria-label="The cover of the docking station box">

![The lid of the box, with two circles for the buttons and the Kaboeko logo](cover-lid.jpg)

![The sides of the box: Speler 1, the Kaboeko logo and Speler 2](cover-sides.jpg)

</div>

You can see the cover on the box in our [third library test](../2026-12-09-user-test-library-3/).

## Magnets in the holders?

We now have **cardboard holders** as a backup, to calibrate the controllers again every time. But there's one problem: if a player puts the controller in the holder **without the top facing up**, it calibrates **very strangely**.

Our idea: put **magnets** in the side of the controller and the holder, so players just **click them in** and can't put them back the wrong way. Maybe we could make the **"Speler 1" and "Speler 2" ovals** on the box magnetic.

We asked **Claude** if that was a smart idea. Its answer:

- **Yes, good idea.** The controller can only go back one way, so the user can't do anything wrong. Magnets don't disturb the sensor either: the MPU-6050 has an accelerometer and a gyroscope, but no compass.
- **Use two magnets, not one.** With one magnet, the controller can still click in upside down. With **two magnets** a bit apart, with **opposite poles** facing out (N and S), it only clicks in the right way. The wrong way, they push each other away, so the user feels right away that it's wrong.
- **Shape helps too.** Give the holder a shape that only fits one way, for example a flat side. Shape plus magnets makes it foolproof.
- **Safety.** Neodymium magnets are small and dangerous if a child swallows them, and younger brothers and sisters will be around too. They have to be **completely enclosed**, in a slot in the 3D print with glue or something over them, so they can **never come loose**.
- **A quick fix in the code.** The strange calibration comes from the **accelerometer calibration**, which assumes the controller lies flat with the top up. Calibrating only the **gyroscope** works in any position, as long as the controller lies still. The accelerometer then uses its factory settings, which are usually good enough. If the controller calibrates well in any position after that, the magnets are mostly an extra for user-friendliness. Claude would do both.

We found **neodymium magnet discs** of 12 × 3 mm at GAMMA, 6 for **€6.99**. Their weight is good for the **clay covers** of our controllers.

![Neodymium magnet discs of 12 × 3 mm at GAMMA](magnets.jpg)

In the end, we ordered **smaller neodymium magnets** on bol.com: **20 round magnets of 8 × 2 mm** for **€7.96**. They should arrive **tomorrow, Friday 11 December**, and then we can make the controllers **click into the holders** the way we want. The magnets can be worked perfectly into the **clay covers** of our controllers.

![The magnets we ordered: 20 round neodymium magnets of 8 × 2 mm on bol.com](magnets-ordered.jpg)

## Next steps

- Build the **magnets** into the controllers and holders once they arrive, and try calibrating **only the gyroscope**.
- Finish the **docking station** and the **voting box technicals**.
