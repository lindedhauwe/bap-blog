---
title: The final voting box and its wifi page
date: 2026-12-15
description: The final design of our voting box, and a wifi page on the ESP32 itself, so Boektopia can see the votes on their phone, without a laptop and without internet.
tags: [development, design]
olr: [OLR04-I-2, OLR02-I-1, OLR03-I-1]
authors: [linde]
cover: ./final-box.jpg
coverAlt: The final voting box in light blue with bookshelves, the question of the day on a brown sign, two LED strips for no and yes, and two slots
ai: >-
  Claude (AI) wrote the code for the wifi page and turned our designs and feedback into a working page on the ESP32. The choice for the wifi page, the design in Figma, the box, the testing and the feedback came from us. Claude also turned my notes into this English post.
---

## What did we do?

This is the **final design** of our voting box: the [new box](../2026-12-11-voting-box/) in the style of our installation, with the **LEDs now attached to the box**. On top is the question of the day, below it a **no** and a **yes** LED strip, and at the bottom the two slots for the strip of your stamp card.

<div class="carousel" aria-label="The final voting box">

![The final voting box in light blue with bookshelves, the question "Heb jij ooit een boek twee keer gelezen?" (Have you ever read a book twice?) on a brown sign, two LED strips for no and yes, and two slots with the instructions below](final-box.jpg)

</div>

<video controls muted playsinline preload="metadata" src="../../videos/voting-boxfinal.mp4" aria-label="The voting box in action: a vote goes into a slot and the LED strip lights up"></video>

But there was still one problem: **Boektopia couldn't see the votes**.

## The problem

The voting box counts the votes and stores them in the memory of the ESP32. But the numbers could only be read in the **Serial Monitor**, with a laptop and the Arduino IDE.

For the client, it had to:

- work **without a laptop** or technical knowledge;
- work **without internet**, because the wifi at a fair is unreliable;
- **save the numbers per day**, because there's a different question every day;
- make the data **useful for their report and their social media**.

## Research: four options compared

| Option | How it works | Pros | Cons |
| --- | --- | --- | --- |
| **Laptop + Serial Monitor** | A staff member connects a laptop over USB | Already worked, no extra work | Needs a laptop and the Arduino IDE, not user-friendly |
| **A small screen in the box** (OLED, about €5–15) | The numbers are always on a small screen | Always visible | Extra part and wiring, no history, no export |
| **Its own wifi network with a web page** | The ESP32 makes a wifi network, and you open a page on your phone | No extra hardware, works on any phone, history and export possible, no internet needed | More code, phones don't like wifi without internet |
| **Straight to Google Sheets** | The box sends every vote to an online spreadsheet | Data online right away | Only works with stable internet, and that's not certain at a fair |

**Our choice: its own wifi network.** It's the only option that works **without internet, without extra hardware and without technical knowledge** at the same time. The ESP32-S3 has wifi built in, so it costs nothing extra.

## How it works

### The setup

- The ESP32 makes **its own wifi network**, "Stembus-Boektopia", with a password. It works as a small, independent access point, without a router and without internet.
- A small **web server** runs on the ESP32. It rebuilds the page every time with the latest numbers.
- A **DNS server** on the ESP32 answers every name a phone asks for with the address of the voting box. Because of that:
  - an easy address like **boektopia.stembus** works, instead of 192.168.4.1;
  - the phone sees the network as a wifi with a login page (a **captive portal**, like in a hotel). So it stays connected and often opens the page by itself.
- Extra: **stembus.local** also works (via mDNS), and **192.168.4.1** always works as a fallback.

### What's on the page

<div class="carousel" aria-label="The wifi page">

![The wifi page on a phone: the question of the day on a wooden sign with arrows, 682 yes and 429 no votes on two cards, the buttons "Dag afsluiten", "Vernieuwen" and "Downloaden", and the "Beheer" menu with the question and "Teller op 0"](wifi-page.jpg)

</div>

- The **wooden sign** with the question of the day, and below it the **yes** and **no** cards with the number of votes and the percentage.
- **Arrows ← →** to browse to earlier days.
- **"Dag afsluiten"** (close the day): saves today's result in the history and sets the counter to 0 for the next question.
- **"Vernieuwen"** (refresh): gets the latest numbers.
- **"Downloaden"** (download): a CSV file with all days (day, question, yes, no) that opens straight in Excel.
- **"Beheer"** (manage), a drop-down menu to:
  - change the question of the day;
  - set the counter to 0 without saving, for example after a test.

### What is saved

The votes, the question of the day, the history of all days and the state of the LED strips are stored in the **permanent memory** of the ESP32 (Preferences). So everything is kept, even after a **power cut**.

### The page and the LEDs together

- The page always shows the **real total** of the votes.
- The LED strips show **1 light per vote**, with a line of 18 lights. When one line is full, both lines start again, but the page just keeps counting.

## The process: from first version to final result

### Version 1: does it work?

A simple page with the numbers, a question field, and the buttons "Dag afsluiten" and "Download". Then we added a **"Teller op 0"** button and **percentages** in the history.

**Problem: the phone dropped the connection right away.** The phone noticed the network had no internet and switched back to 4G or another wifi network. The fixes:

- the **captive portal**: every internet check from the phone ends up at the voting box, so the phone stays connected;
- a **lower transmit power**, so there are fewer power peaks. Because of that, the board no longer restarts when the wifi turns on.

### Version 2: our own style

First, the page got a style that fits books, with the colours and shapes in code. Then we **designed the page ourselves in Figma**, in the style of the installation: bookshelves, a wooden sign, cards on sticks and the KABOEKO logo.

### Version 3: our design on the ESP32

The voting box has no internet, so the images **can't come from a website**. That's why the **SVG files from Figma are stored in the memory of the ESP32** (in the file `assets.h`), and the web server sends them to the phone itself. The code puts the text, the numbers and the JA!/NEE! labels on top of the illustrations, so they can change every day.

Problems we ran into:

- **The header and footer were only half drawn.** A setting in the torn-edge filter made the browser draw only up to halfway. We changed that setting.
- **The header and footer were stretched.** Now they keep their own proportions. On a wider screen, you see more of the edge instead of a stretched edge.
- **A long question didn't fit on the sign.** The letters now get smaller automatically for a long question.

### Version 4: phone and desktop

- On a **phone**, the cards are below each other, with the sticks to the side.
- On a **computer**, the page follows our desktop design: two cards next to each other, on sticks that disappear behind the footer, with the buttons in the middle.

Changes after feedback from the team:

- the buttons in the middle are **narrower**, so the cards are better in view;
- **"Beheer" opens upwards** on desktop, so the page doesn't get longer;
- the **arrows are smaller**, further from the sign, and now use our own arrow SVGs;
- the **question field is bigger**, so you see the whole question.

**Problem: the code was too big.** Wifi together with the illustrations made the code just too big for the default setting: 1.31 MB. The ESP32 has 16 MB of memory, so we set the **Partition Scheme** in Arduino to **3 MB for the app**.

## Tested

- **The page:** in a browser, at phone size and at desktop size (1000, 1280 and 1600 pixels wide), with "Beheer" open and closed.
- **On the board:** connecting with a phone, votes that count, "Dag afsluiten" and the history.
- **The range:** with the current setting about **5 to 15 metres**, and less at a busy fair. More range is possible with a higher transmit power (with a good 5V power supply) or an external antenna.

## Limits

- **Fonts:** the design uses Andika and Oswald, but they still have to be stored as files on the ESP32. Until then, the phone uses its default font.
- **Security:** only the wifi password protects the "Dag afsluiten" and "Teller op 0" buttons. So the password should only go to Boektopia staff.
- **Range:** a staff member has to be near the voting box.

## Next steps

- Put the **fonts** (Andika and Oswald) on the ESP32.
- For more range, an **external antenna** is the best next step.
