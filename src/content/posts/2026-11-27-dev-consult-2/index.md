---
title: Development consult 2
date: 2026-11-27
description: We demonstrated our game with two working accelerometer controllers, and asked the development expert desk about our assets, online or offline, the handover to the client and what the jury looks at.
tags: [development, feedback]
olr: [OLR02-I-1, OLR04-I-2, OLR08-I-1]
authors: [femke]
ai: >-
  Claude (AI) turned our Dutch questions and notes of the consult into this English post. The demo and the questions are our own, and the feedback comes from the development expert desk.
---

## What we showed

Since our [first development consult](../2026-11-13-dev-consult/), we built and tested our controllers. I demonstrated them with the setup below: **each player had a board like this**, with an ESP32-S3, an accelerometer and a button. It already worked quite smoothly, and the lecturer thought it looked good.

![One player's board: an ESP32-S3 on a breadboard, wired to an accelerometer and a red button](./demo-board.jpg)

We also showed a 3D model of **what our installation would look like**: an LED wall of **3 m × 2 m** on a base of **0.5 m** high, with supports behind it, and the stack of books with the two buttons in front of it. The players each hold a controller with a cable and stand about **1.8 m** from the screen. The lecturer looked at it and **had no remarks**.

<div class="carousel" aria-label="3D model of our installation">

![The installation from behind the players: two players with controllers at the stack of books, an adult next to them and the LED wall of 3 by 2 metres](./installation-1.jpg)

![The installation seen from the right, with the support behind the LED wall](./installation-2.jpg)

![The installation seen from the left and above, with the distance of about 1.8 metres to the screen](./installation-3.jpg)

![The installation from the side: the base, the LED wall, the stack of books and the players](./installation-4.jpg)

</div>

## Our questions

1. Do we have to move our assets out of the `public` folder?
2. Does the game have to come online? Is that necessary for us or the client?
3. What does the jury look at for development?
4. We'll most likely continue with the **accelerometer**, buy a smaller ESP32 and put it in a **3D-printed casing**.
5. We'll hand over our project to the client as a code package with instructions on how to install it. But which **device** should we recommend?

## Feedback

### Assets in the public folder

It depends on how you import the assets. If a build tool hashes the file names, Phaser can't find them anymore, unless you import every asset manually. So for us, **keeping them in `public` is the way to go**.

### Online or offline?

- The game **doesn't have to come online**.
- Online does have an advantage: you can open the game from any computer. Offline is mainly for when you **don't want to depend on the wifi**.
- For offline, a **bash script** could start everything. Claude could build a setup script like that.
- What should we recommend to the client? Maybe it's best to **provide both**.

### Handing it over to the client

The boards and controllers need some explanation. We should **write everything out for the client**: what they have to do, step by step.

### Smaller controllers in a 3D-printed casing

We also talked about our idea to make the **handheld controllers smaller** and present them in a **3D casing that we model ourselves**. The lecturer thought this was a good idea, because I have skills in **product design** from my previous studies. So we'll definitely continue with this.

### The jury: development

- They **won't look at the code line by line**, because they don't have time for that. They want to understand the **bigger picture**.
- We have to be able to **justify our choices**: why Phaser? Why online or offline? Why is there a cable on the controllers?
- They might point to a file or a function and ask why it's there and what it does. We don't have to explain every little piece of code, but we have to **know how everything works together**.
- They may look at the **GitHub history**: if everything was suddenly changed around, what was that?
- They're **not looking for the most complex solution**. Simpler is better.
- In short: we have to **be in control** and know what's happening. It's a good idea to go through the code for this now, before the jury.

### The jury: in general

- The jury is there for **all subjects at the same time**.
- The installation doesn't have to be fully production-ready, but it **shouldn't be paper and cardboard** either.
- Maybe attach the cable with something like a pin, so you **can't just pull it out**.
- Building the whole stack of books mainly helps for a **good pitch**, but it's no dealbreaker if it isn't completely finished. They won't check whether we used exactly the right cable.

## What did we learn?

Our setup is on the right track: the assets can stay where they are and the game doesn't have to come online. For the jury, what counts most is that we **understand our own project** and can explain why we made each choice. Because we use AI a lot for our code, that's something to pay extra attention to.

## Next steps

- Find out how the controllers can work with **one ESP32 and two separate accelerometers**, and how the **buttons** are connected to it.
- **Order the new parts** we need for this.
- Think about how we **hand over our product to the client**: for example a simple script with the steps to run it locally, and which device they need.
