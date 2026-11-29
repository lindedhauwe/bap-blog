---
title: "One world, one palette"
date: 2026-11-29
description: After visual feedback from Frédéric, we brought the colours of all five minigames closer together, so they feel like parts of the same land of Kaboeko.
tags: [design, feedback]
olr: [OLR03-I-1, OLR02-I-1]
authors: [linde, naomi]
cover: ./fantasy-after.jpg
ai: >-
  AI (Claude) only translated our text for this post into English. The feedback, the palette, the recoloured assets and all design choices are our own work.
---

## The feedback

During a consult, our teacher Frédéric looked at all five minigames side by side. He liked the colours of the fantasy and detective games and thought they worked well together: deep blues with a few bright accents. The comedy, history and adventure games stood out in a different way. All three used lighter colours that were more present on screen, so the five games didn't feel like parts of the same world yet.

His advice was to **look at the colours of all the games again and bring them closer together**. He also found the fantasy game itself a bit too busy.

That made sense to us. The minigames are all part of *Het land van Kaboeko*: the player goes from the genre menu into one game, back to the menu, and into the next one. If every game has its own palette, the jump between them feels like switching to a different app instead of visiting another part of the same land.

## What we did

### 1. Collect every colour we use

We first gathered every colour used in the game: in the backgrounds, the characters, the props, the signs and the colours set in code. Seeing them all next to each other showed the problem right away. Over time, several almost-identical tints had crept in: slightly different blues, light versions of colours that were only used once, and colours one person picked while drawing a single asset.

We removed the tints we weren't going to use any more, so we had a small, clear set left.

### 2. Give every colour a role

A palette only works if you know when to use which colour. So we decided:

- **Main colours:** the colours that carry the identity of the game and draw the eye, for example the player colours. **Blue is always player 1 and red is always player 2**, in every game.
- **Background colours:** calmer, darker tones for the large surfaces, so the characters and tools stand out against them.
- **Accent colours:** small amounts for details and highlights.

This was the most important step. The comedy, history and adventure games felt busy because light, bright colours were used for big surfaces like the background. Bright colours work best in small amounts, on the things you have to look at.

This is our final palette:

<div class="palette">
  <div class="palette-row"><strong>Player 1 blues</strong><div class="swatches"><span style="--c:#03314E">#03314E</span><span style="--c:#2B69B4">#2B69B4</span><span style="--c:#41A1C5">#41A1C5</span><span style="--c:#A7E6F1">#A7E6F1</span></div></div>
  <div class="palette-row"><strong>Player 2 reds</strong><div class="swatches"><span style="--c:#600E0E">#600E0E</span><span style="--c:#D23636">#D23636</span><span style="--c:#E95656">#E95656</span><span style="--c:#E9A1A1">#E9A1A1</span></div></div>
  <div class="palette-row"><strong>Background blues</strong><div class="swatches"><span style="--c:#253F5B">#253F5B</span><span style="--c:#3C5671">#3C5671</span><span style="--c:#629EB0">#629EB0</span><span style="--c:#5EC2E7">#5EC2E7</span></div></div>
  <div class="palette-row"><strong>Purples</strong><div class="swatches"><span style="--c:#6141A4">#6141A4</span><span style="--c:#9B84CC">#9B84CC</span></div></div>
  <div class="palette-row"><strong>Greens</strong><div class="swatches"><span style="--c:#418D68">#418D68</span><span style="--c:#7AAA5D">#7AAA5D</span></div></div>
  <div class="palette-row"><strong>Yellows</strong><div class="swatches"><span style="--c:#EAD323">#EAD323</span><span style="--c:#A1903C">#A1903C</span><span style="--c:#8E803B">#8E803B</span></div></div>
  <div class="palette-row"><strong>Browns</strong><div class="swatches"><span style="--c:#743E21">#743E21</span><span style="--c:#7A472B">#7A472B</span><span style="--c:#965E3F">#965E3F</span></div></div>
  <div class="palette-row"><strong>Sand and skin</strong><div class="swatches"><span style="--c:#E8D5CC">#E8D5CC</span><span style="--c:#F7C0A8">#F7C0A8</span></div></div>
  <div class="palette-row"><strong>Greys</strong><div class="swatches"><span style="--c:#C3CBCD">#C3CBCD</span><span style="--c:#A7B0B1">#A7B0B1</span><span style="--c:#7D8384">#7D8384</span></div></div>
</div>

### 3. Recolour the assets, scene by scene

Then we went through each game and changed the colours of its assets to the new palette: backgrounds, props, characters and decoration. After that, we swapped the new assets into the games.

Because the files kept the same names and sizes, the games picked up the new versions without code changes in most places. Where colours were set in code, for example the player badges, check marks and health bars, we used the same palette colours so everything matches.

**Comedy.** The bright red and yellow circus tent became calmer blues and purples, so the targets and balloons stand out.

![Before: the comedy game in a bright red and yellow circus tent](./comedy-before.jpg)
*Before*

![After: the same circus in calmer blue and purple, with a red and yellow podium and a red ball as accents](./comedy-after.jpg)
*After*

**History.** The finds use the palette colours too, like the pharaoh mask and the dinosaur skull.

<div class="asset-pairs">
  <figure><img src="../../images/visual-feedback/pharaoh-before.png" alt="Before: the pharaoh mask with light blue stripes"><figcaption>Pharaoh, before</figcaption></figure>
  <figure><img src="../../images/visual-feedback/pharaoh-after.png" alt="After: the pharaoh mask with deeper blue stripes from the palette"><figcaption>Pharaoh, after</figcaption></figure>
  <figure><img src="../../images/visual-feedback/dino-before.png" alt="Before: the dinosaur skull in light, pinkish brown"><figcaption>Dinosaur skull, before</figcaption></figure>
  <figure><img src="../../images/visual-feedback/dino-after.png" alt="After: the dinosaur skull in the warmer browns from the palette"><figcaption>Dinosaur skull, after</figcaption></figure>
</div>

### 4. Calmer fantasy: fewer colours, borders only where you play

For the fantasy game, Frédéric said it was a bit too busy. We changed two things:

- **Fewer different colours.** The potions on the shelves used red, blue, purple and green. Now they use only a few colours from the palette, and the shelves are blue-grey instead of brown, so they blend into the wall.
- **A white border only on interactive elements.** Our sticker style gives objects a white border. When everything has one, everything asks for attention. Now only the things you play with or against keep the border, like the witch, the umbrella and the wand. The background elements don't have one any more.

![Before: the fantasy game with colourful potions on brown shelves and a large health bar](./fantasy-before.jpg)
*Before*

![After: the fantasy game with fewer potion colours, blue-grey shelves and a smaller health bar above the witch](./fantasy-after.jpg)
*After*

We did the same in the adventure game: the palm trees, the mountain and the clouds are background, so they lost their white border. The treasure chest, the book and the players' tools keep it.

![Before: the adventure island where the palm trees, the mountain and the clouds have a white sticker border](./adventure-before.jpg)
*Before*

![After: the same island, where only the chest, the book and the tools still have a white border](./adventure-after.jpg)
*After*

## The result

The five games now look like one coherent concept. The calmer backgrounds make the characters, tools and targets stand out more. That helps with gameplay too: **what you have to interact with is the brightest thing on screen**. Going from one game to the next now feels like walking into another part of the same land.

## What we learned

- **Decide the roles, not just the colours.** A list of nice colours isn't enough. Agreeing what each colour is for is what keeps a project consistent, especially when several people draw assets.
- **Bright colours work best in small amounts.** They draw attention, so we use them for what matters: the players' tools and the things you have to hit, catch or find.
- **Look at everything side by side.** Each game looked fine on its own. The problem only showed when we put them next to each other.
