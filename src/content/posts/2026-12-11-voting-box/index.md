---
title: Building the voting box
date: 2026-12-11
description: From a first cardboard prototype to a new, sturdier voting box for the question of the day, with a slot at the front, a slide-in question, LEDs that react to every vote and a soldered ESP32.
tags: [ux, development, design]
olr: [OLR04-I-2, OLR05-I-3, OLR02-I-1]
authors: [linde]
cover: ./new-box-front.jpg
coverAlt: The new cardboard voting box on a wooden crate, with two LED strips on the front and two slots below them
ai: >-
  Claude (AI) made a soldering plan to move the circuit from the white breadboard to the solderable board, and turned my notes and photos into this English post. The prototypes, the sketches, the wiring, the soldering and the new box were all made by me.
---

## What did we do?

The voting box belongs to the **question of the day**. After a game, families tear a strip off their stamp card and drop it in the box to vote **yes or no**. LED strips on the front show live how the votes are going. The idea grew out of the [client's feedback](../2026-11-24-client-meeting-3/) on our first genre vote, and in [our last client meeting](../2026-12-08-client-meeting-5/) she chose cardboard, replaceable questions over a screen.

## Why prototype in cardboard?

Cardboard is fast and cheap. It let us test early whether everything works, and see how children deal with the box, before we spend time and money on a final version. When something doesn't work, we can simply cut a new hole or make a new box. That's how we went from the first prototype to a better one in a short time.

We also wanted **every child to be able to vote**. That's why we checked the box for accessibility: can a child reach the slot, also from a wheelchair? The answer led to the biggest change in our new sketches.

## The first prototype

The first prototype was really useful. With it, we could **test whether everything works**: the sensors that notice a strip of paper passing through the slot, and the LEDs that light up. We also discovered many small mistakes and things that could be better. That's exactly what a first prototype is for.

<div class="carousel" aria-label="The first prototype of the voting box">

![The first prototype: a cardboard box on a chair, with two LED strips on the front](prototype1-side.jpg)

![The first prototype from above, with the two slots on top of the box](prototype1-top.jpg)

</div>

## New sketches

Based on what we learned, we made new sketches of the improved idea:

- **The slot moved to the front**, so the box is more accessible for all children, for example also for a child in a wheelchair.
- **The question is on paper.** The client would like to put in a new question herself every day, so the question slides into the box.
- **The LEDs now light up one by one**, so you get feedback right away when you vote. At Boektopia itself there will be more LEDs.

<div class="carousel" aria-label="Sketches of the improved voting box">

![Hand sketch of the new box from the side, the back and the front, about 26 by 33 by 39.5 cm](sketch-hand.jpg)

![Digital sketch of the stand from the front and the side, with the question "Heb je al ooit een boek twee keer gelezen?" (Have you ever read a book twice?) and a yes and a no column](sketch-digital.jpg)

</div>

## From breadboard to soldered board

The breadboard had to go. To make everything sturdier, I **soldered the ESP32 and the wires**. Claude (AI) made a **soldering plan** for me, to move the circuit from the white breadboard to the solderable board. After soldering, I had some trouble getting everything working again. It turned out that:

- I had **forgotten to connect one wire** to the ESP32.
- Some wires sometimes **touched each other** on the soldered part.

So I protected everything with **electrical tape**.

<div class="carousel" aria-label="From breadboard to soldered board">

![The first circuit on a breadboard, with the ESP32 in the middle](breadboard.jpg)

![The soldering plan Claude made: the ESP32-S3 in female headers on the board, a 3V3 and a GND line, a 1000µF capacitor, a resistor on each LED strip data wire, and Wago connectors for the two sensors and the two LED strips](soldering-plan.png)

![The soldered board with the ESP32, taped inside the new box](soldered-in-box.jpg)

![Close-up of the soldered board and the wires](soldered-closeup.jpg)

</div>

## A whole new box

Then I designed a whole new box, with several new features that come in handy.

<div class="carousel" aria-label="The new voting box">

![The new box on a wooden crate, with two LED strips on the front](new-box-front.jpg)

![Testing the new box: the left LED strip lights up red, the right one green](leds-test.jpg)

![The box opened up: the LED strips on the inside, the soldered board, and the small door at the bottom](inside.jpg)

![The small door at the back, where the paper strips are collected](back-door.jpg)

</div>

### Improvements

- **A small door at the back** where the paper strips are collected.
- **The ESP32 is soldered**, so it's sturdy and robust. For the final version at Boektopia, there should still be **Wagos** (connectors), so the LED strips and the infrared sensors are easy to replace.
- **The paper strips no longer get stuck** in the slot or on the sensors.
- **A sign with the question of the day that slides out.**
- **All the cables are hidden much more neatly**, so the paper strips can't touch them anymore.

## Next steps

- Design and paint the **outside of the box**.
- **Stick the LEDs** to the box.
