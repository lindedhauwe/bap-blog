---
title: Controller prototyping log
date: 2026-12-02
description: Where we are with our controllers, everything we tried since 21 November, the problems we ran into, and the design of the handheld.
tags: [development, design]
olr: [OLR04-I-2, OLR02-I-1]
authors: [femke]
ai: >-
  I used Claude (AI) to model the handheld shells in Blender, for efficiency and to get the structure right. I checked its models myself, for example the cable hole and whether all the pieces were connected, because it sometimes left pieces floating. Claude also made the cable plan, the status 4 decision tree, the pull-up plan and the code for two players. I checked the cable plan with people who know more about soldering, and we built and tested everything ourselves. Claude also turned my prototyping notes into this English post.
draft: false
---

## Where we are now

One **ESP32-S3** reads **two MPU-6050 accelerometers** and **two buttons**, and sends the data of both players to the game over **USB**. With short wires everything works. Over the **coiled telephone cord**, the sensor isn't found (I2C *"status 4"*), so tomorrow we're trying **other cables**, like a **4-wire USB cable** or the **extra jumper wires** we ordered.

- **Handheld controller:** only the MPU-6050 sits inside a **3D-printed tube of Ø 40 × 100 mm**, the size the children chose in our [first library test](../2026-11-30-user-test-library-kortrijk/#the-controller-size).
- **Docking station:** the ESP32-S3 and the two arcade buttons, with **one USB cable** to the computer.
- **Pins:** player 1 uses SDA 8, SCL 9 and button 4. Player 2 uses SDA 10, SCL 11 and button 5.
- **Data:** 50 JSON lines per second per player, for example `{"p":1,"x":12.3,"y":-4.1,"z":87.0,"shake":0,"btn":0}`.
- **Backup:** a **Wii Nunchuk** on the same ESP, which already works with its own cable.

## Log

| Date | What we did | Result |
| --- | --- | --- |
| 21 Nov | First test: MPU-6050 on an ESP32-S3 breadboard, with the `MPU6050_light` library and JSON over USB | Works after fixing two wiring mistakes (pin 8 vs 18, 9 vs 46, and the button on RST) |
| 22 Nov | Tilt control in the game: rate control vs. absolute pointing. Camera tracking ruled out | The accelerometer measures tilt, not position. We chose absolute pointing to test |
| 24 Nov | Wii Nunchuk via the Adafruit 4836 adapter and a STEMMA QT cable, with our own code and no library | Works: joystick, C/Z buttons, tilt and shake |
| 26 Nov | Second board for player 2 | Works after pressing the MPU in properly and moving the button off the RST row |
| 27 Nov | Decided: only the sensor goes in the handheld, the ESP and buttons go in the docking station. One ESP for both players (two I2C buses) | Two players on one ESP work with short wires |
| 1 Dec | Handheld designed in Blender at Ø 40 × 100 mm: two shell variants, with a dummy holder for a vibration motor | The 170-point breadboard doesn't fit, so the MPU connects directly with Dupont wires |
| 2 Dec | Chose a snap-fit closing, checked the print files, and wired up the coiled telephone cord via an RJ10 jack | Shells are print-ready. The coiled cord fails (status 4) |

## Problems and fixes

| Problem | Cause | Fix |
| --- | --- | --- |
| *"MPU6050 not found, status 4"* on the first board | Wires one row off: pin 18 instead of 8, 46 instead of 9 | Counted the pin labels again |
| The ESP restarts when the button is pressed | Button wired to the RST row instead of pin 4 | Moved the wire one row down |
| Upload fails: *"port busy"* | VS Code or the game in Chrome still held the port | Close other programs, and use BOOT + RST to force upload mode |
| Upload fails: *"port doesn't exist"* | macOS renamed the port (`usbmodem101` → `usbmodem1101`) | Pick the new port under Tools → Port |
| Second board: status 4, although the LED is on | MPU lying flat, pins not fully in the breadboard | Pressed it in firmly |
| Both players not found at the same time | Shared GND strip on a split breadboard rail | Put the GND wires on the same half of the rail, and daisy-chained button 2 via button 1 |
| Coiled cord: status 4, or only `0.0` values | The flat, untwisted telephone wires (probably tinsel conductors) disturb the fast I2C signal | **Not solved yet.** Swapping SDA/SCL, a continuity check (all OK), lowering the I2C speed (100k → 50k → 10k) and extra pull-ups (5.1 kΩ, 2 kΩ) didn't help. Short wires work, so the cord is the problem |

**Why did the LED still light up?** Power only needs a steady 3.3 V. I2C data is thousands of short pulses per second, and over a long, flat cord those pulses get smeared and mixed up.

## Modelling the handheld in Blender

The handheld is a **tube of Ø 40 × 100 mm** in two printed halves. Both children in the library test preferred this size: *"not too thick and not too thin"*.

We modelled it in **Blender** with the help of **Claude**, for efficiency and to get the structure right. We're not going in a product design direction, otherwise I would have put more of my own time into the modelling.

### First version

<div class="carousel" aria-label="The first version in Blender">

![The first version in Blender, next to the 170-point breadboard that doesn't fit](blender-first-version.png)

![The other half of the shell](blender-other-half.png)

</div>

- **Inside:** only the MPU-6050, with female Dupont wires straight on its pins. There's **no buzzer** and **no mini breadboard**: a 170-point breadboard (47 × 35 × 8.5 mm) doesn't fit in the 36 mm inner space.
- After this version, we still had to check a few things:
  - How thick is the **cable**, for the hole at the bottom?
  - What kind of **strain relief** can go inside the shell?
  - How big is a **vibration motor** (diameter)?
  - Are **all the pieces connected** to each other? Claude sometimes leaves pieces floating.
- What we checked:
  - The cable is **5 mm** wide and the hole is now **7 mm**, so there's enough room.
  - **Strain relief:** the cable runs in an **S-bend around two pegs**, so a pull lands on the shell and not on the sensor.

### Adding a vibration motor

After a coaching session with **Simon**, we also talked about giving players **vibration feedback**. He can give us his **buzzers**.

This changed a few things, because we had designed the controller **without vibration** in mind:

- **Inside the shell**, we added a holder for a **Ø 10 mm coin motor**, open at the bottom for its wires. That was **no problem** to fit in.
- But the buzzer **can't be connected through the coiled cord**. The cable we ordered has **4 wires**, which are all used by the accelerometer. For an extra buzzer we would need **6 wires**.
- **6-wire coiled cables** are in a much **higher price class**.

**Conclusion:** our prototype stays **without a buzzer**. The shell has a place for it, but we **won't wire it** for now. That's **future work**.

<div class="carousel" aria-label="Adding the vibration motor">

![The shell with a holder for the vibration motor](blender-buzzer.png)

![A close-up of the vibration motor above the accelerometer](buzzer-holder.png)

![6-wire coiled cables are a lot more expensive](six-wire-cables.png)

</div>

### Two variants for the accelerometer

Our two MPU boards have their **pins in different directions**, so we made **two variants** and don't have to **re-solder** them:

- **A** holds the board upright in a slot.
- **B** holds it across the tube, with the pins pointing down to the open side.

![Variant A (left) and variant B (right)](shell-variants.png)

### Closing the shell

We compared three ways to close the two halves:

| Option | Pros | Cons |
| --- | --- | --- |
| **Screws** | | Needs extra material, and the halves don't click together on their own |
| **Snap-fit inside** | Looks nice | Harder to open again, which can cause damage |
| **Snap-fit outside** | Easy to open, OK for testing and the proof of concept | Looks less nice, and children can open it more easily |

<div class="carousel" aria-label="The three closing options">

![Closing with screws](closing-screws.png)

![The snap-fit inside](closing-snap-inside-01.png)

![The snap-fit inside, from another angle](closing-snap-inside-02.png)

![The small holes on the side for a paperclip](closing-paperclip-holes.png)

![The snap-fit outside](closing-snap-outside-01.png)

![The snap-fit outside, from another angle](closing-snap-outside-02.png)

</div>

We chose the **snap-fit inside**, and solved its downside with **four small holes on the side**: you push a **paperclip** through them to open the shell without damage. Children can't open it. This is the version we're going to **3D print**.

### Print checks

Each half is one closed solid, there's no overlap when closed, and the wall behind the snap pockets is at least 1 mm. Each half takes about **20 g of PLA** and **1–1.5 hours** to print.

## The cable plan

Next, we had to get the signal from the handheld to the ESP in the docking station. Claude made a **cable plan per player**. Player 1 and player 2 are identical, only the ESP pins are different.

![The cable plan per player](cable-plan.png)

<div class="carousel" aria-label="The parts for the cable">

![The RJ10 sockets](rj10-sockets.png)

![The coiled cord](coiled-cord.png)

![The coiled cord with its RJ10 plug](coiled-cord-hand.png)

![The MPU-6050 with Dupont wires](mpu-wires-01.png)

![The MPU-6050 with Dupont wires, from another angle](mpu-wires-02.png)

</div>

The chain looks like this:

**MPU-6050** → 4 half female wires (soldered, with heat shrink) → **coiled cord** (4 wires) → **RJ10 socket** → 4 half male wires → **breadboard** → **ESP32-S3**

The plug on the handheld side of the coiled cord is cut off. On the docking station side, the plug stays on and clicks into the RJ10 socket.

### What we need per player

- 1 RJ10 coiled cord and 1 RJ10 socket
- 2 female-female jumper wires, cut in half = 4 half female wires
- 2 male-male jumper wires, cut in half = 4 half male wires
- A soldering iron, solder, heat shrink or tape, and a wire stripper
- A multimeter, to check which colour goes to which pin

For the jury, we **don't** need a perfboard, a breadboard in the handheld, or wiring for the vibration motor. The code stays the same: `kaboeko_2spelers.ino`.

### The steps

1. **Handheld side:** cut off the RJ10 plug, strip the 4 wires, and solder each one to a half female wire with heat shrink over it. Push them onto **VCC, GND, SCL and SDA** of the MPU, and **write down which colour goes where**.
2. **Docking side:** solder a half male wire to each of the 4 legs of the RJ10 socket, and click the coiled cord into it.
3. **Breadboard:** plug the male wires into the right rows.

| Wire | Player 1 | Player 2 |
| --- | --- | --- |
| VCC | 1st 3V3 | 2nd 3V3 |
| GND | − rail | − rail |
| SCL | pin 9 | pin 11 |
| SDA | pin 8 | pin 10 |

If the green light on the MPU doesn't turn on, VCC and GND are swapped: unplug it right away. If we get *status 4*, swap SCL and SDA.

### Checking the plan

Because this plan came from Claude, I wanted to check it with people who know more about soldering:

- I asked the person on **soldering duty** whether it's possible.
- I asked **Alexander** if the setup is possible and logical. It is, but soldering wires to the **little black RJ10 sockets** will be hard, though not impossible. We still have to check if they can just be soldered with tin.

## Problems with the coiled cord

Once everything was wired up, the coiled cord **didn't work**. The Serial Monitor kept showing the same error: *"MPU speler 1 niet gevonden, status 4"*, which means the ESP gets **no answer** from the sensor over SDA and SCL.

![The Serial Monitor kept showing status 4](serial-monitor-status-4.png)

To find the cause, we followed a **decision tree** for status 4:

1. Is the **green light** on the MPU on? If not: unplug USB and measure VCC/GND on the socket again.
2. **Swap pins 8 and 9** and press RST. Data now? Then it's solved.
3. **Measure with a multimeter** (beep mode) from the MPU pin to the breadboard row: does SDA and SCL beep? If not, the problem is a loose Dupont wire, a bad solder joint or the wrong leg.
4. Are the wires in the **right row**? (8 is below 18, 9 is below 46.)
5. **Short wires:** connect the MPU without the cable. If that works, the **cable is the problem**.

![The decision tree for status 4](status-4-decision-tree.png)

Everything beeped correctly, and with short wires the sensor worked. So the problem was the **coiled cord** itself.

We also tried **pull-up resistors** across the breadboard gap, to make the signal on SDA and SCL stronger. We tested with **5.1 kΩ** and **2 kΩ**, and lowered the I2C speed down to **10 kHz**. None of it helped: still **status 4**.

![The plan for the coiled cord with pull-up resistors](pull-up-plan.png)

Our best guess is that the **flat, untwisted telephone wires** in the coiled cord disturb the fast I2C signal (see [Problems and fixes](#problems-and-fixes)).

### Backup plans

- **Backup:** cut a **normal USB cable** (4 wires), or use **long jumper wires**. We already **ordered extra jumper wires** for this.
- **Plan B, really the last option:** the **Wii Nunchuks**, which already work.

## Wiring plans, code and files

We made step-by-step wiring plans for every setup. Most of them also exist as a PDF.
| Plan | What it shows | Used on |
| --- | --- | --- |
| Controller aansluiten | The first MPU-6050 + button on the ESP32-S3 | 21 Nov |
| Nunchuk aansluiten | The Nunchuk via the adapter, on the same rows as the MPU | 24 Nov |
| Kabeltest | The sensor on a separate small breadboard with a long cable | 27 Nov |
| Twee spelers, één ESP | Two sensors and two buttons on one ESP, GND strip, daisy-chained GND | 27 Nov |
| Kabelplan per speler | The full chain handheld → coiled cord → RJ10 jack → ESP: what we need and what we don't | 1–2 Dec |
| Status 4 zoeken | A decision tree for the I2C error | 2 Dec |
| Spiraalkabel met pull-ups | Two pull-up resistors across the breadboard gap | 2 Dec |

### Code

- `kaboeko_mpu6050.ino`: one MPU-6050 + button, for one player.
- `kaboeko_nunchuk.ino`: the Wii Nunchuk, no library needed.
- `kaboeko_2spelers.ino`: two MPU-6050s and two buttons on one ESP. This is the **current version**, with I2C at 10 kHz.

### 3D files

- `controller-kaboeko.blend`: the four print-ready shells. `controller-kaboeko_backup_alle_versies.blend` has all variants.
- STL files: `controller_A_klik_achterkant`, `controller_A_klik_voorkant`, `controller_B_klik_achterkant` and `controller_B_klik_voorkant`.
- `kaboekostand.blend`: the booth at scale, with the LED wall, the book-stack docking station, and children aged 8 and 12.

## Next steps

- Tomorrow: try **other cables** instead of the coiled cord, starting with the **4-wire USB charger cable** (red VCC, black GND, yellow SCL, green SDA). The **extra jumper wires** we ordered are the next option.
- If it works: **solder it neatly** and test for 10 minutes while moving the cable.
- **Print one set of shells** (variant A or B) and check the snap-fit and the board slot.
- Connect **player 2** and test both players together in the game.
- Keep the **Nunchuk** ready as a backup for the jury demo.
