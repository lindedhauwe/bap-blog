---
title: User test at school
date: 2026-12-04
description: We tested our game at school.
tags: [ux, design, development, feedback]
olr: [OLR03-T-4, OLR05-I-3]
authors: [femke]
ai: >-
  Claude (AI) turned our Dutch notes into this English post.
draft: false
---

## What did we do?

On 4 December, we set up a **testing booth** at school, in the **Buda**. Three experts came by, one for each discipline, to look at our project and the **OLRs**:

| Discipline | Time | Expert |
| --- | --- | --- |
| Design | 14:30 – 14:50 | Frédéric Baert |
| Development | 16:40 – 17:00 | Kaat Clinckemaillie |
| UX | 17:00 – 17:20 | Kim Diependael |

## How we prepared

### The OLRs

Earlier that week, we got the list of **OLRs** each expert would look at. We prepared for them in FigJam, with one board per discipline, and collected what we could show for every OLR.

**Development**

- **From research to concept:** "children want to move" became a physical prop with an accelerometer, "playing together" became two controllers with their own role, and "short and robust" became wired controllers on a docking station.
- **Smooth input:** a calibration at the start, and simple actions for children, so the input doesn't have to be too precise.
- **Our choices:** Phaser 4, because it's open source, 2D (which fits our paper style), runs offline in the browser and lets us read the ESP32 via Web Serial. An **ESP32-S3 with an MPU-6050** instead of a Wii Nunchuk, which was inaccurate, confusing and too passive. And **wired** instead of Bluetooth: reliable in a busy hall, no batteries, and harder to steal.
- **Limits and future tests:** the Nunchuk doesn't measure rotation, and the coiled cord failed, so we switched to a USB cable. We still want to test the new controllers with children and look at the calibration again.

**UX**

- **Research:** desk research on reading motivation, an observation at Boektopia, 12 live interviews and an online survey with 15 answers. We turned this into **charts**, **quotes** and **insights** that each link to a part of the concept.
- **Techniques:** short interviews (under 5 minutes) that work at a busy fair, a genre board with pictures so children could point, personas based on data, and user flows to check that both players have as much to do and every game stays under 3 minutes.
- **Process:** 4 client meetings, a budget with two packages (Basic and Premium), and changes based on insights, like an LED screen instead of a projection, 2 players instead of 4, and ages 8–12 instead of 6–12.
- **Holistic perspective, empathy, impact and ethics:** insights from psychology, education, reading promotion, sociology, inclusion and technology, and choices like honeycomb cardboard, a rented LED wall and second-hand books.
- **Presenting:** we wanted to show everything **without a boring slideshow**, with a clear why, how and what.

**Design**

- **Iterations from feedback:** a stronger colour contrast after the expert desk, progress bars after the library tests, and real characters after feedback from the client.
- **Visual language:** a paper cut-out style, Andika (readable for children) and Oswald for titles, blue for player 1 and red for player 2, and a white outline on everything you can interact with.
- **Desirability, feasibility and viability:** a playful style that doesn't need complex animations, and cheap, reusable materials.
- **Presenting:** a styleboard, a live game demo, and processing feedback in our presentation.

### Our booth

We could choose our own spot in the Buda for the booth, and set everything up before the presentations.

![Setting up the booth and hanging up the posters](setting-up.jpg)

The end result: the game on a **big screen**, the **two arcade buttons** on a wooden crate next to it, and our posters on the boards behind it. Next to the screen stood our **vote box** with the **question of the day**, where visitors can vote yes or no.

<div class="carousel" aria-label="Our finished testing booth">

![Our testing booth with the game on the big screen](booth01.jpg)

![The booth with our posters on the boards](booth02.jpg)

</div>

### The posters

To show all of this without a slideshow, we made **posters** about the **OLRs**, and styled them in the look of our game to hang on the boards:

- **Visual design:** our visual language, the styleframes of every minigame, and a before vs. after of changes we made after testing and feedback.
- **Experience design:** our holistic perspective, the 5 genres, the golden circle, our target audience, the data from our research, impact and ethics, and how our insights ended up in the concept.

In the end, they turned out **a lot smaller** than we expected on those big boards, haha.

<div class="carousel" aria-label="Our posters">

![The visual design poster](poster-visual-design.jpg)

![The experience design poster](poster-experience-design.jpg)

</div>

## Our presentations

We **adapted our presentation for each expert**, so every one of them saw what mattered most for their discipline.

### Visual design

For visual design, we briefly explained what we changed **since the last consult**:

- The **background** now stands out more from the **active and interactive elements**.
- We carried our **colour palette** through all **5 games**.
- Each genre got **more personality** of its own.

After that, we quickly moved on to **playing our games**, so we could explain everything while playing.

We showed **two versions of our tutorial**. After our [second library test](../2026-12-02-user-test-library-2/), it turned out the tutorial **still wasn't clear enough**, so we made a new version. The visual design expert **understood the new tutorial** and **agreed** with the new approach.

He ended with *"I've seen everything"* (*"ik heb alles gezien"*), and we're hoping we can take that as a good sign.

### Development

For development, we **started playing the game right away**. While playing, we explained:

- How our **controllers** work, with **accelerometers**.
- All the **physical, technical parts**: the controllers, the buttons and the vote box.
- That we're going for a big **LED screen from Aluvision**.
- Why we chose **Phaser 4**.

She asked if we had **tested anything before** the accelerometers. We could show that we had already worked with **Wii Nunchuks**, and explain why they didn't work well for us (see our [controllers overview](../2026-11-29-controllers-and-technicals/)).

She also asked what the **hardest part** has been so far. Our answer: the **controllers**. And for the rest of the project, they'll **stay the hardest part**.

Her tips:

- For the jury, make sure everything is **soldered onto a board** with **proper cables**, not prototype jumper wires.
- Add a **CLAUDE.md file** for Claude, with things like the **briefing** and the **rules** we set up with it.

### UX

For UX, we had prepared **a lot more text**. It went quite smoothly, because we **split the parts** between the three of us. We could explain our **whole process** as one line, from start to finish, without getting lost in the details.

We got a few questions, like:

- What are the **needs of our target audience**?
- What is the **impact on the world**?

We could answer those quite well.

We were also asked about our **teamwork**. We don't split the work **by discipline**, but by **parts of the project**:

| Who | What |
| --- | --- |
| **Femke** | The technical side of the controllers |
| **Naomi** | Design |
| **Linde** | The technical side of the vote box |
| **All three of us** | Developing the game |

We use **Notion** to keep track of what everyone is working on.

Thanks to the **UX process** we had been building **since day one**, we could back up **every choice** in our project.

In the end, this felt like the **smoothest** of the three.

## What we observed

In between the presentations, some **students** came by to **try the game**.

Because our **calibration** isn't great yet, the game was of course **hard to play**. We already knew that. But a few **user mistakes** taught us something new, so we're **still tweaking** our project.

## Next steps

- Keep **tweaking the game**.
- Look for **sound effects**.
- **Calibrate the controllers** better.
- Buy the parts to **solder** everything onto a board, as the development expert suggested.
- Test at the **library** again, this time with our **official controllers**.
- We already got **second-hand books** from the thrift store for the **docking station**. Next, we want to **decorate them** to look like the **books from our game**.
- Work out the **price calculations**.
- Prepare the **client meeting** on **Tuesday 8 December**.
