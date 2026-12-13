---
title: Cost estimate & collecting prices
date: 2026-12-12
description: We collected the prices of everything Kaboeko needs, from the LED wall to the stamp cards, and turned them into a first cost estimate for Boektopia.
tags: [development, design]
olr: [OLR02-I-1, OLR06-I-1]
authors: [femke]
ai: >-
  Claude (AI) helped estimate how many stamp cards to print, and partly helped set up the tables of the cost estimate: how to structure them and what should or shouldn't go in them. I collected the prices, emailed the print partners and styled the cost estimate in the Kaboeko style myself. Claude also turned my FigJam board, cost estimate PDF and Dutch notes into this English post.
draft: false
---

For the jury on **Thursday 17 December**, we want to give Boektopia a price estimate that is as correct as possible. So I collected the prices of every part of Kaboeko on one FigJam board. For each part (LED wall, controllers, docking station, voting box, stamps and stamp cards), I listed:

- what we bought for prototyping
- what we already had
- what we still need for the final version

The first list was ready on **10 December**. By **12 December** it was a lot more complete, with the prototyping material too, and only a few details still missing. From that list I made a temporary cost estimate.

You can leaf through the full cost estimate here, or [download the PDF](../../files/cost-estimate-kaboeko.pdf).

<div class="flipbook" aria-label="Our cost estimate, 10 pages">

![Page 1 of 10: cover, Kostenraming Kaboeko](./page-01.jpg)

![Page 2 of 10: the creators of Kaboeko, Naomi, Femke and Linde](./page-02.jpg)

![Page 3 of 10: table of contents](./page-03.jpg)

![Page 4 of 10: summary, €5,443.94 excl. VAT and €6,587.17 incl. VAT, with the cost per part](./page-04.jpg)

![Page 5 of 10: Aluvision, the rental of the LED wall and stand through 4U Renting, €4,258.98](./page-05.jpg)

![Page 6 of 10: controllers and docking station, €354.45](./page-06.jpg)

![Page 7 of 10: votebox, €36.51 without the cardboard](./page-07.jpg)

![Page 8 of 10: stamp cards and stamps, €299.10](./page-08.jpg)

![Page 9 of 10: prototyping material, €48.08, not counted in the estimate](./page-09.jpg)

![Page 10 of 10: back cover with the logos of Howest and Devine](./page-10.jpg)

</div>

## What did we do?

### The LED wall (Aluvision)

After our [visit to Aluvision](../2026-11-26-aluvision-visit/), we got a quote from **4U Renting** on 2 December. What we took from it:

- **24 tiles** of 2.5 mm pixel pitch make a wall of **3 × 2 m**, with **1152 × 768 pixels**. That's exactly 3:2, so our game canvas of 2160 × 1440 scales perfectly onto it.
- The hardware comes with it: a **Novastar MX20 controller** (with HDMI) and even an **ASUS laptop** to run the game.
- Frames, 3 feet, a Forex finish and **8 ballast blocks of 25 kg** keep the wall standing.
- The floor is **10 m² of carpet**. We still have to choose a colour.
- **Transport, setup and teardown** cost **€1,393.60**, including setting up the wall.
- Insurance is not through 4U Renting.

The total quote is **€4,246.63** excl. VAT. That fits within the client's original budget of **€5,000**.

We still had two questions: is setup and teardown counted twice, and what's the best way to get our game onto their laptop?

### Controllers and docking station

For prototyping, we bought MPU-6050 accelerometers, coiled cables, RJ10 connectors, USB cables, a Wii Nunchuck adapter and clay. We already had ESP32-S3 boards, breadboards, jumper wires, borrowed Wii Nunchucks and buttons from school, and access to a 3D printer.

For the final version, everything has to be soldered with proper wire instead of jumper wires. We found that wire at school. We also ordered perfboards (€13.85) and the magnets for the holders (€7.96), see [Soldering the docking station](../2026-12-10-docking-station-soldering/).

We **sent back** two Amazon orders (**€23.76**): the plates in the PCB kit were too small, and we no longer need the mini breadboards in the controllers.

### Voting box

For the [voting box](../2026-12-11-voting-box/) prototype, Linde bought 2 pairs of infrared sensors (€13.42) and 1 m of LED strip (€9.37). The box itself was a cardboard box we already had.

The final voting box will be made of **16 mm honeycomb cardboard**. Zwartopwit can print the panels for us.

<div class="carousel" aria-label="Drawings of the voting box">

![3D render and front view of the voting box: 70 × 200 cm, with a question board, two LED columns for yes and no, and two slots](votebox-render.jpg)

![Side view of the voting box: all panels in 16 mm honeycomb cardboard, a box of 100 cm high and a total depth of 52 cm](votebox-side.jpg)

</div>

### Stamps

We looked at **self-inking stamps** from Bizay. The size matters, because it affects the size of the stamp card. We also had to choose an ink colour and how much extra ink to order.

![The stamp sizes and ink colours you can choose at Bizay](stamp-options.jpg)

Bizay can't deliver in time for the jury, though. We looked into laser cutting stamps at BudaLAB, but in the end we'll **carve the stamps ourselves out of lino** for the jury prototype. Linde got the material from a former teacher. In the cost estimate for Boektopia, we kept the stamps from Bizay.

### Stamp cards

The stamp card is **90 × 134 mm** and printed on both sides. At the bottom is a strip that children tear off and put into the voting box. Four cards fit easily on one A4 sheet.

![Front and back of our stamp card, 90 × 134 mm, with a tear-off strip at the bottom](stampcard.jpg)

Boektopia already works with two print partners: **Zwartopwit** (Antwerp) and **3motion** (Zele). I emailed both and asked for advice on the paper. It had to meet these needs:

- the stamp ink must dry fast and not bleed
- a light **micro-perforation**, so children can tear off the strip easily
- sturdy, but not as thick as a postcard
- the dark area on the strip must contain enough black for the infrared sensor

Both advised **uncoated paper**, so the ink soaks in and dries well. Their prices:

| Print partner | 3,000 cards | 5,000 cards |
| --- | --- | --- |
| Zwartopwit (250 g recycled, uncoated) | €150.56 | €204.70 |
| 3motion (offset 250 g/m²) | €406.00 | €652.00 |

Both prices include the perforation and exclude VAT. Zwartopwit charges €9.90 for delivery, and 3motion's price is without transport.

**How many cards?** After [client meeting 5](../2026-12-08-client-meeting-5/), we asked the client how many flyers they print. The answer: **27,500 per location** this year. Claude made an estimate from that:

- One turn takes under 5 minutes. With about 9 opening hours, that's about 220 players a day if it's always busy.
- At about 70% occupancy, that's about 1,800 players over 12 days.
- With people who just take a card, that's about 3,600–4,500 cards.
- Claude's advice: count on **about 5,000 cards**.

My own notes on this: not every visitor will play the game, but if the cards are just lying there, more of them will be taken than games played. The card is mostly aimed at children, so parents will take fewer.

## The cost estimate

All prices are excl. VAT. Webshop prices incl. VAT were converted to excl. VAT (21%).

| Part | Excl. VAT |
| --- | --- |
| Stand & screen (4U Renting) | €4,258.98 |
| Controllers & docking station | €354.45 |
| Voting box (without cardboard) | €36.51 |
| Stamp cards & stamps | €299.10 |
| **Subtotal** | **€4,949.04** |
| Unforeseen costs (10%) | €494.90 |
| **Total excl. VAT** | **€5,443.94** |
| VAT (21%) | €1,143.23 |
| **Total incl. VAT** | **€6,587.17** |

Good to know:

- The rental of the LED wall, the PC and transport through 4U Renting is by far the biggest part (86%).
- The prototyping material (€48.08) has already been spent and doesn't count in this total. Linde and I bought most of the parts, and we split the costs in **Splitwise**.
- Two prices are still open: the honeycomb cardboard for the voting box (an estimated €340–525) and the 3 question boards (€50–100), both from Zwartopwit.
- The wooden housing of the docking station and the stack of books under it don't have a price yet either.
- Prices can still change. This estimate is based on our own knowledge, questions to suppliers and research.

## Next steps

- Work out the cost of the **wooden box** of the docking station and of the **books** under it.
- Fix the last details in the cost estimate.
- Maybe add **photos of each part** to the estimate.
- Style the **manuals** in the same style as the cost estimate, and print them.
