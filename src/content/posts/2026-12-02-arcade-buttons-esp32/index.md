---
title: Connecting the big arcade buttons to the ESP32
date: 2026-12-02
description: We connected two big arcade buttons to the ESP32-S3 in our docking station, uploaded a test sketch, and ran into a few mistakes along the way.
tags: [development]
olr: [OLR04-I-2]
authors: [linde, naomi]
ai: >-
  We had never worked with buttons, breadboards or an ESP32 before, so we asked Claude (AI) to guide us step by step. It explained how an arcade button works, which pins to use, how to wire it, and wrote the test sketch. We built the circuit ourselves and sent it photos and error messages. Some of its first tips were wrong for our board: it suggested GPIO 19, which is used for USB on an ESP32-S3, until we sent a photo that showed our board is an S3. It also couldn't see our wiring in the first photo, so we had to check the pins on the button ourselves. Claude turned our conversation into this English post.
---

## What did we do?

Our installation will have a **docking station** with a big breadboard. Wires run from this breadboard to the small breadboards in the controllers. We had already set this up with an **ESP32**. Now we had to connect **two big arcade buttons** to the big breadboard, so each player has a button to press. This was the **first time** we worked with these parts.

## How does an arcade button work?

Underneath the button there is a **switch** with metal tabs. Our buttons have **five** of them:

| Tab | What it is | Do we use it? |
| --- | --- | --- |
| **COM** (the one underneath) | The common contact | Yes, to **GND** |
| **NO** (normally open) | Only connects when you press | Yes, to a **pin** of the ESP32 |
| **NC** (normally closed) | Connects when you *don't* press | No |
| **2 tabs on the sides** | The light in the button | No, leave them alone |

The tabs for the light often run on **12 V**, and that shouldn't go straight to the ESP32. So per button we only need **two wires**.

## What we needed to know first

- **Don't overwrite the code.** If you upload a new sketch, Femke's code on the ESP32 is gone. So we tested the buttons on their own first, and we'll merge the code afterwards.
- **Our board is an ESP32-S3.** At first we assumed it was a regular ESP32. A photo of the board showed *ESP32-S3-N16R8*, and that has different pins. Claude corrected its earlier tip: **GPIO 19 and 20 are used for USB** on an S3, so we can't use them.
- **Pins to avoid on the S3:** GPIO 0, 3, 45 and 46 (important when starting up), 19 and 20 (USB), 26 to 37 (memory of this board) and 48 (sometimes the built-in RGB LED). We picked **GPIO 4 and 5**.
- **No resistor needed.** The ESP32 has an **internal pull-up**, which we switch on in the code with `INPUT_PULLUP`. The pin is `HIGH` by default and the button connects it to GND. So `LOW` means pressed.

## The wiring

We needed **five wires** in total:

1. **GND** of the ESP32 to the **blue (–) rail** of the breadboard.
2. **Button 1, COM** to the blue rail.
3. **Button 1, NO** to the row of **pin 4**.
4. **Button 2, COM** to the blue rail.
5. **Button 2, NO** to the row of **pin 5**.

<div class="carousel" aria-label="The wiring: the schema and our setup">

![Wiring schema made by Claude, with Dutch labels: both buttons have one blue wire to the GND rail and one orange wire to pin 4 or pin 5 of the ESP32-S3](./schema-esp32.png)

![Our setup from above: two arcade buttons connected with green and yellow wires to the breadboard with the ESP32-S3](./picture-setup01.png)

![Close-up of the ESP32-S3 on the breadboard, with the yellow signal wires and the blue GND wire](./picture-setup02.png)

</div>

## The test code

```cpp
const int knop1 = 4;
const int knop2 = 5;

void setup() {
  Serial.begin(115200);
  pinMode(knop1, INPUT_PULLUP);
  pinMode(knop2, INPUT_PULLUP);
}

void loop() {
  Serial.print("Knop 1: ");
  Serial.print(digitalRead(knop1) == LOW ? "INGEDRUKT" : "los");
  Serial.print("   Knop 2: ");
  Serial.println(digitalRead(knop2) == LOW ? "INGEDRUKT" : "los");
  delay(100);
}
```

Every 0.1 seconds it prints whether each button is pressed (*ingedrukt*) or released (*los*) in the Serial Monitor.

## What went wrong

### Wrong board in the Arduino IDE

The list of boards in the Arduino IDE is very long. We accidentally picked **ESP32S2 Dev Module**, the line right under the correct one. The upload failed with:

> A fatal error occurred: This chip is ESP32-S3, not ESP32-S2.

At least this told us the connection worked. The right choice is **ESP32S3 Dev Module**. After switching boards, the other settings in the Tools menu can be reset, so we checked them again:

- **USB CDC On Boot:** Enabled
- **PSRAM:** OPI PSRAM (our board is an N16R8)
- **Port:** `/dev/cu.usbmodem1101`

With these settings, the upload worked (*Hard resetting via RTS pin…*).

### The check of the wiring

We sent a photo of our wiring. Claude saw a few things to check:

- The problem was that USB CDC On Boot was disabled. We enabled it and uploaded again.

## What did we learn?

- **Read your board.** The chip name on the board (S3, S2 or a regular ESP32) decides which pins are safe and which board to choose in the IDE.
- **COM and NO are all we need** for a button. The light in the button is a separate circuit.
- **A test in isolation first.** Testing with an empty sketch protects Femke's code.
- **Settings can reset.** After switching boards in the Arduino IDE, check the Tools menu again.
- **Loose wires through the tabs aren't good enough** for the final installation. We're going to solder the wires so they don't come lose.

## Next steps

- Check which pins Femke already uses, so 4 and 5 are really free.
- Merge the button code into Femke's code.
- Replace the loose wires by **spade connectors** or soldered wires.