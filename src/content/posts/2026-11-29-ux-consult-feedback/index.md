---
title: "Feedback round: learning by doing"
date: 2026-11-29
description: After our UX consult, we added a mini tutorial and a countdown to the intro of every minigame, so players learn their task by doing it once, and we built it straight into the code.
tags: [ux, development, feedback]
olr: [OLR02-I-1, OLR05-I-3]
authors: [linde]
---

## The feedback

During a consult, our teacher Kim tried the minigames and pointed out a weak spot in every intro. Before each game, two small cards explain what each player has to do, and a big wooden sign gives the goal. Those cards are short on purpose, but short text can be read in more than one way.

The detective game showed this best. The card for player 2 says "Jij vangt! Vang de verdachten" ("You catch! Catch the suspects"), with a net on it. Kim thought she would have to catch something falling from the air. In the game, you actually chase the suspects as they walk through the library and grab them with the net. The card wasn't wrong, but it didn't say **how**.

Her suggestion was to **let players do the action once before the game starts**. If you have done it once, you know it, and there is no room for miscommunication.

## What we changed (UX)

### A mini tutorial in every intro

Each game now has a short practice moment right after the explanation cards. Every player does their own task once, with the real controls, on a small practice version of the real thing:

| Game | Player 1 (blue) | Player 2 (red) |
| --- | --- | --- |
| Fantasy | Open the umbrella on the blue circle | Trace a short dotted line with the wand |
| Comedy | Throw a water balloon at the blue target | Throw a water balloon at the red target |
| History | Dig away a sand spot with the trowel | Brush the dust off a small find |
| Detective | Find a hidden clue with the magnifying glass | Catch the wolf with the net as it walks by |
| Adventure | Fill the bucket on a puddle and throw the water out | Grab the wheel and turn it left and right |

This is the intro of the history game, before and after:

![Before: the history intro with the two player cards, the trowel and the brush next to them, and a brown "Druk op een knop om te starten" button at the bottom](./history-before.jpg)
*Before: read the cards, then press a button to start.*

![After: the same intro, but the trowel and the brush are now the players' cursors, with a sand spot to dig away and a dusty find to brush clean, and the text "Probeer het eerst allebei even!" at the bottom](./history-after.jpg)
*After: each player holds their tool and practises on a sand spot and a dusty find first.*

Some choices we made:

- **Hold your tool right away.** In the intro, the hands used to be the cursor, and you only got your tool once the game started. Now the tool next to your card becomes your cursor as soon as the cards are up. You learn to move with the real tool before it counts.
- **Practise the real action, not a simplified one.** The practice objects work exactly like the game. The dotted line is traced the same way as a spell, the blue circle is the same circle the witch's attacks land on, and the clue only shows under the magnifying glass. What you learn in the tutorial is what you need in the game.
- **Clear feedback.** When you complete your task, a check mark in your own colour (blue or red) pops up. You see at once that you did it right, and you also see whether your partner is done.
- **Wait for each other.** The game only starts when both players have done their task. A text at the bottom ("Probeer het eerst allebei even!", "Try it out first, both of you!") explains why nothing is happening yet.
- **Players can't do each other's task.** In the comedy game, a balloon on the other player's target doesn't count: the target just wobbles. Each player practises their own role.
- **It also works with one player.** Without a controller, the mouse plays alone. Then the tutorial adapts: in the history game you dig first and then brush, just like the mouse does all turns in the game itself.

### A countdown instead of a start button

The brown "Druk op een knop om te starten" ("Press a button to start") button is gone. When both players are done, the cards and practice objects go away, the game world appears and a countdown starts: "Hou je klaar!" ("Get ready!"), 3, 2, 1, "Start!".

A button let one player start the game while the other wasn't ready. The countdown gives both players the same moment to get ready, and it makes the step from practice to the real game clear. The game starts as "Start!" disappears, so the screen isn't cluttered while the characters come in.

### Smaller fixes in the fantasy game

- **Monkeys only for the witch.** The flying monkeys were both one of the witch's attacks and a spell for player 2. That was confusing, so now only the witch uses them.
- **Health bar above the witch.** It is smaller and sits right above her head, so you see at a glance whose health it is.
- **New background.** The new background has the shelves, torch and cauldron drawn in. During the explanation, the room is still empty, so the cards and the tutorial stand out.
- **The book opens by itself.** At the end, the book now opens on its own, with no extra button press.

## How we built it (development)

### One pattern for every game

All tutorials are built the same way, so the games feel consistent and the code is easy to follow:

1. A `PRACTICE` object at the top of each scene, with positions, sizes and how much effort a task takes, so a designer can tweak it without reading the logic.
2. A `startTutorial()` step after the intro that turns the tools into cursors and places the practice objects.
3. A check per player, then `checkPracticeDone()`, which only starts the game when both are done.
4. A shared `countdown()` that shows the texts and starts the game.

We reused the game's own code wherever possible. The tracing in the fantasy tutorial uses the same `SpellTrace` and dot drawing as the real spells (see the [fantasy minigame](../2026-11-26-fantasy-minigame/)). The detective clue uses the same "only visible under the glass" logic as the real clues. This means the tutorial can never behave differently from the game.

### Two players at the same time

Some games, like history, are turn-based: one pointer, and the players take turns. In the tutorial, both players practise at the same time. So during the tutorial the scene works in "split" mode: the trowel follows player 1's controller and the brush follows the mouse. When the countdown ends, it switches back to the game's normal one-pointer mode.

### Testing without a controller

To test quickly, we wanted player 1 to be playable on the keyboard everywhere. Our first version had a separate solution in every scene, with WASD in one game and ZQSD in another. Now the keyboard acts as player 1's controller in the shared `InputManager`:

- ZQSD or the arrow keys move player 1, and Space or Enter is player 1's button.
- The keys are read by their position on the keyboard (`event.code`), so this works on our Belgian AZERTY keyboards as well as on QWERTY.
- Because the keyboard looks like a real controller to the scenes, every game works with it without extra code.

A teammate had built almost the same thing at the same time. When we merged, we kept one version and only added what was missing (`setKeyboardCursor`, so player 1's cursor starts at their tool instead of jumping across the screen). Two systems for the same job would only cause bugs later.

### Checking it in the browser

To check the tutorials, we ran the game in a headless browser. A small script could press keys, move and click the mouse, "scrub" over a spot (for digging and brushing) and take screenshots. That way we could play through every tutorial with only the mouse and with two players, without plugging in the controllers each time. It also caught a few mistakes, for example a font that wasn't loaded yet, and a test where the umbrella stood just outside the circle.

## What's next

The real test is with children. We want to see whether they understand their task right after the tutorial, without us explaining anything. We also want to see whether the countdown feels like a nice "get ready" moment or just a wait. The amount of digging, brushing and tracing is easy to change in `PRACTICE`, so we can tune it after those tests.
