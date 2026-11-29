---
title: Controllers and technicals so far
date: 2026-11-29
description: An overview of where we are with our controllers and the technical side of our installation, what we tested and decided, and what we still have to find out.
tags: [development]
olr: [OLR04-I-2, OLR02-I-1]
authors: [femke]
ai: >-
  Claude (AI) helped me enormously in figuring out these technicals and how everything works. It made the step-by-step wiring plans for both tests and wrote the Arduino code for two players on one ESP32. For the next steps, it explained why regular breadboard wires aren't suitable, suggested the RJ10 spiral cords and sockets, made a shopping list, and worked out the setup with diagrams, a building plan and a way to test it. Without that help, finding all of this out would have taken me much longer. I didn't just copy its answers: we built and tested the setups ourselves, I compared the parts and shops, looked into the buttons and chose what to order. Its last plan also wasn't completely right for us, because it used the pins of a different ESP32, so we still have to adapt and test it. Claude also put together this overview from our earlier posts and my notes, and wrote it in English.
---

## The story so far

| Date | What happened |
| --- | --- |
| [13 November](../2026-11-13-dev-consult/) | The development expert desk suggested two options: a Wii Nunchuk or a separate accelerometer |
| [15 November](../2026-11-15-technical-research/) | We compared both options and ordered a small test kit |
| [22 November](../2026-11-22-accelerometer-controller-test-1/) | First test with the accelerometer (MPU-6050) |
| [24 November](../2026-11-24-nunchuck-controller-test-1/) | First test with the Nunchuk |
| [26 November](../2026-11-26-aluvision-visit/) | We visited Aluvision to see the LED walls, and added support for two controllers to our game |
| [27 November](../2026-11-27-dev-consult-2/) | We demonstrated the game with two accelerometer boards at our second consult |

## The controllers

After testing both, we'll most likely continue with the **accelerometer**:

| | Accelerometer (MPU-6050) | Wii Nunchuk |
| --- | --- | --- |
| **Pointing** | Works, because it also measures turning | Not possible without a gyroscope |
| **Steering by tilting** | Felt natural once we corrected the directions | Imprecise and awkward |
| **Movements** | Fits the big movements we want | The joystick works well, but only uses your thumb |
| **Casing** | We have to make it ourselves | Ready-made |

For the casing, we want to make the controllers **smaller** and model our own **3D-printed casing**.

## The setup we started from

At the consult, each player had their own **ESP32-S3 board** with an accelerometer and a button. The ESP32 sends the sensor data over USB to the laptop, and our **Phaser** game reads it in the browser with Web Serial. With two of these boards, two players could play at the same time, and it already worked quite smoothly.

## First brainstorm: how will the controllers and buttons work?

Our first idea for the setup:

- **Two separate mini ESP32s**, one in each handheld controller.
- **One central ESP32** for the buttons, inside the docking station.

One question we still have: **how can we make the calibration automatic?**

## Test 1: the accelerometer apart from the ESP32

For this test we put the **accelerometer on a separate breadboard**, away from the ESP32. The board with the ESP32 and the button plays the part of the **docking station**, and the loose board with only the sensor plays the **handheld controller**. This is the board we started from, with everything together:

![The board we started from: the ESP32-S3, the accelerometer and the button on one breadboard](./board-before.jpg)

### A plan made with AI

Claude (AI) made a step-by-step plan for this test. The sensor keeps the **same four connections** (power, ground and the two data wires), only with longer wires, so the code doesn't have to change. The plan suggests a cable of about **1.5 metres**. If it falters, we can lower the speed of the connection, twist the data wires around a ground wire, use a shorter cable, or add an I2C extender.

<div class="flipbook" aria-label="Claude's plan for the cable test, 7 pages, in Dutch">

![Cable test plan, what you need: the working board, a small extra breadboard, the MPU-6050 and four long wires](./cable-plan-01.jpg)

![Cable test plan, step 1 of 6: take the sensor and its four wires off the big board](./cable-plan-02.jpg)

![Cable test plan, step 2 of 6: put the sensor upright on the small breadboard](./cable-plan-03.jpg)

![Cable test plan, step 3 of 6: make the long cable from four wires of the same length](./cable-plan-04.jpg)

![Cable test plan, step 4 of 6: connect VCC to 3V3, GND to GND, SCL to pin 9 and SDA to pin 8](./cable-plan-05.jpg)

![Cable test plan, step 5 of 6: testing, with a table for the results per cable length](./cable-plan-06.jpg)

![Cable test plan, step 6 of 6: what to try if it falters](./cable-plan-07.jpg)

</div>

### The result

<video class="small" controls playsinline preload="metadata" src="../../videos/cable-test.mp4" aria-label="Moving the loose breadboard with the accelerometer steers a hand on the Kaboeko start screen, while the ESP32 and the button stay on the other breadboard"></video>

**It works the way we want.** The accelerometer hangs loose from the ESP32, on two separate boards, and we can still steer the hand on the screen by moving only the board with the sensor.

## Test 2: two players, one ESP32

Next, we wanted to connect **two accelerometers to one ESP32**, each on its own breadboard, so the two players can play **individually**. Each player holds a controller with one accelerometer, and the ESP32 sits in the middle on a **third breadboard**. The only things still on the ESP32's board are the **buttons**; we'll deal with those later.

### A plan and code made with AI

Claude (AI) made the step-by-step plan again, and the Arduino code that goes with it. Each sensor gets its **own pair of data pins** on the ESP32: pins 8 and 9 for player 1, pins 10 and 11 for player 2. The ESP32 then sends two lines of data, one per player. If one sensor isn't found, the other player can simply keep playing.

<div class="flipbook" aria-label="Claude's plan for two players on one ESP32, 7 pages, in Dutch">

![Two players plan, what you need: one ESP32-S3, two small breadboards, two sensors, eight long wires and two buttons](./two-plan-01.jpg)

![Two players plan, step 1 of 6: make a ground strip on the blue rail](./two-plan-02.jpg)

![Two players plan, step 2 of 6: connect player 1's handheld, SCL to pin 9 and SDA to pin 8](./two-plan-03.jpg)

![Two players plan, step 3 of 6: connect player 2's handheld, SCL to pin 11 and SDA to pin 10](./two-plan-04.jpg)

![Two players plan, step 4 of 6: connect the two buttons to pin 4 and pin 5](./two-plan-05.jpg)

![Two players plan, step 5 of 6: upload the code with Arduino](./two-plan-06.jpg)

![Two players plan, step 6 of 6: test both handhelds and buttons in the Serial Monitor](./two-plan-07.jpg)

</div>

<details>
<summary>Show the full Arduino code</summary>

```cpp
// Kaboeko – one ESP32-S3 for two players, each with an MPU-6050 and a button
//
// Player 1 (first I2C bus, "Wire"):
//   MPU VCC -> 3V3, GND -> GND, SDA -> GPIO 8,  SCL -> GPIO 9
//   Button player 1: GPIO 4 and GND
// Player 2 (second I2C bus, "Wire1"):
//   MPU VCC -> 3V3, GND -> GND, SDA -> GPIO 10, SCL -> GPIO 11
//   Button player 2: GPIO 5 and GND
// Both sensors may share the same 3V3 and GND.
//
// Library: "MPU6050_light" by rfetick
//
// Sends two lines of JSON 50 times per second, one per player:
//   {"p":1,"x":12.3,"y":-4.1,"z":87.0,"shake":0,"btn":0}
//   {"p":2,"x":-3.0,"y":8.2,"z":10.5,"shake":0,"btn":1}
// If a sensor isn't found, the ESP sends an error message for that player
// and the other player simply keeps working.

#include <Wire.h>
#include <MPU6050_light.h>

const int SDA1 = 8,  SCL1 = 9,  BTN1 = 4;
const int SDA2 = 10, SCL2 = 11, BTN2 = 5;

// Long cables? Set this lower (e.g. 50000) if the data falters.
const uint32_t I2C_SPEED = 100000;
const float SHAKE_THRESHOLD = 1.8;

MPU6050 mpu1(Wire);
MPU6050 mpu2(Wire1);
bool ok1 = false, ok2 = false;
unsigned long lastSend = 0, lastRetry = 0;

bool startSensor(MPU6050 &mpu, int player) {
  byte status = mpu.begin();
  if (status != 0) {
    Serial.print("{\"error\":\"MPU player "); Serial.print(player);
    Serial.print(" not found, status "); Serial.print(status); Serial.println("\"}");
    return false;
  }
  return true;
}

void sendPlayer(MPU6050 &mpu, int player, int btnPin) {
  float ax = mpu.getAccX(), ay = mpu.getAccY(), az = mpu.getAccZ();
  int shake = sqrt(ax * ax + ay * ay + az * az) > SHAKE_THRESHOLD ? 1 : 0;
  int btn = digitalRead(btnPin) == LOW ? 1 : 0;
  Serial.print("{\"p\":");     Serial.print(player);
  Serial.print(",\"x\":");     Serial.print(mpu.getAngleX(), 1);
  Serial.print(",\"y\":");     Serial.print(mpu.getAngleY(), 1);
  Serial.print(",\"z\":");     Serial.print(mpu.getAngleZ(), 1);
  Serial.print(",\"shake\":"); Serial.print(shake);
  Serial.print(",\"btn\":");   Serial.print(btn);
  Serial.println("}");
}

void setup() {
  Serial.begin(115200);
  delay(500);
  pinMode(BTN1, INPUT_PULLUP);
  pinMode(BTN2, INPUT_PULLUP);

  Wire.begin(SDA1, SCL1);  Wire.setClock(I2C_SPEED);
  Wire1.begin(SDA2, SCL2); Wire1.setClock(I2C_SPEED);

  ok1 = startSensor(mpu1, 1);
  ok2 = startSensor(mpu2, 2);

  // Put both sensors down STILL and FLAT.
  Serial.println("{\"info\":\"calibrating, keep the sensors still\"}");
  delay(1000);
  if (ok1) mpu1.calcOffsets();
  if (ok2) mpu2.calcOffsets();
  Serial.println("{\"info\":\"ready\"}");
}

void loop() {
  if (ok1) mpu1.update();
  if (ok2) mpu2.update();

  // Missing sensor? Try again every 2 seconds.
  if ((!ok1 || !ok2) && millis() - lastRetry > 2000) {
    lastRetry = millis();
    if (!ok1 && (ok1 = startSensor(mpu1, 1))) mpu1.calcOffsets();
    if (!ok2 && (ok2 = startSensor(mpu2, 2))) mpu2.calcOffsets();
  }

  if (millis() - lastSend < 20) return;  // 50 times per second
  lastSend = millis();
  if (ok1) sendPlayer(mpu1, 1, BTN1);
  if (ok2) sendPlayer(mpu2, 2, BTN2);
}
```

</details>

### The result

<div class="carousel" aria-label="Photos of two players testing with one ESP32">

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 1 of 9)](./two-players-1.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 2 of 9)](./two-players-2.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 3 of 9)](./two-players-3.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 4 of 9)](./two-players-4.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 5 of 9)](./two-players-5.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 6 of 9)](./two-players-6.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 7 of 9)](./two-players-7.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 8 of 9)](./two-players-8.jpg)

![Two players playing together, each holding a breadboard with an accelerometer, with the ESP32 on a third breadboard between them (photo 9 of 9)](./two-players-9.jpg)

</div>

<video class="small" controls playsinline preload="metadata" src="../../videos/two-players-test.mp4" aria-label="Two players choose a game and play the comedy minigame together, each with their own accelerometer connected to one ESP32"></video>

- **It works the way we want:** two players can play at the same time, each with their own accelerometer, on one ESP32.
- The **cables are still much too short**, which makes it hard to play.

## Looking into the buttons

The buttons are the part we still have to work out, so I already did some first research.

### An example at school

There's an installation with **large arcade buttons** at our school. I looked inside to see how the **wiring** is done: how the wires are attached to the buttons, and how they come together on a breadboard and a Makey Makey board.

<div class="carousel" aria-label="Photos of the installation with buttons at school, outside and inside">

![The installation at school with four large arcade buttons on top](./school-buttons-1.jpg)

![The inside: the bottoms of the buttons with their wires attached](./school-buttons-2.jpg)

![The inside: a breadboard and a Makey Makey board, with the wires of the buttons](./school-buttons-3.jpg)

![The inside: the wires hanging down from the breadboard and the board](./school-buttons-4.jpg)

![Close-up of the Makey Makey board with its USB cable](./school-buttons-5.jpg)

</div>

### Which buttons fit our installation?

Our client specifically asked us **not to use buttons that are only meant for smashing**. If we use buttons, they need a **better purpose**, and they should also **break less easily**.

Large buttons, like the ones at school or the 60 mm button on the left below, may give a bit too much of a **"smash button" vibe**. So I'd rather look at **smaller buttons**, like the 30 mm ones on the right.

<div class="carousel" aria-label="A large and a small arcade button">

![A large yellow arcade button of 60 mm](./button-60mm.jpg)

![A set of ten small white arcade buttons of 30 mm](./button-30mm.jpg)

</div>

| | Large button | Small button |
| --- | --- | --- |
| **Size** | 60 mm | 30 mm |
| **Price** | €7.19 each | €19.94 for a set of 10 |
| **Voltage of the light** | 12 V | 5 V |
| **Feeling** | Invites you to smash it | Calmer, fits our client's request better |

## What else do our accelerometer controllers need?

Test 2 showed that our cables are too short, so I looked further into what we need to turn the breadboards into real controllers.

### Searching for parts

I went through a lot of products and shops to compare the options:

- **Cables:** [spiral cables at Conrad](https://www.conrad.nl/nl/o/spiraalkabels-2511140.html), [a cable at RS](https://benl.rs-online.com/web/p/power-cable/2836018) and RJ10 sockets on Amazon
- **Connections:** sets of Dupont connectors and prototype circuit boards
- **Buttons:** arcade buttons of 30 mm, 60 mm and 100 mm, for example [these](https://www.amazon.com.be/-/en/EG-STARTS-Bright-Buttons-Machine/dp/B071FSMHDF), [these](https://www.amazon.com.be/-/en/Arcade-Button-Compatible-MadCatz-Joysticks/dp/B0FVLRZQ16) and [these](https://www.amazon.com.be/-/en/Tissting-Gaming-Illuminated-Areadess-Machines/dp/B0DPWM8FLP)

### Asking Claude for help

I asked **Claude (AI)** to help me with this. The prompt (translated):

> I'm building an interactive installation with a screen of 3×2 m and a small pillar in the middle that holds an ESP32 on a breadboard. Two players stand to the left and right of the pillar, about 1 to 1.5 m away, each with a handheld controller with an accelerometer. How do I connect those controllers to the ESP32 reliably, so that the cables are long enough, don't come loose when visitors pull on them, and don't lie around on the floor? Which cables, connectors and parts do I need (preferably from amazon.be), and can you visualise how everything has to be connected step by step?

Claude's answer, summarised:

- **Regular breadboard wires aren't suitable.** It's better to use **RJ10 spiral cords** with 4 wires, the cords of a telephone. An accelerometer needs exactly four wires: 3V3, GND, SDA and SCL.
- On both ends comes an **RJ10 socket on a small circuit board**, so the controllers can be **unplugged and replaced**.
- Each controller gets its **own I2C bus** on the ESP32.
- **Measure the cord first**, because telephone cords are often crossed.
- It also made a shopping list of about €21, and a step-by-step plan with wiring diagrams.

According to Claude, this would be the setup:

![Claude's diagram: controller A and B each have a sensor and an RJ10 socket, a spiral cord goes to an RJ10 board on each side of the pillar, and both boards are connected to one ESP32 on a breadboard, which has a USB cable. Red is 3V3, grey is GND, orange is SDA and blue is SCL](./claude-setup.jpg)

#### How it should work, according to Claude

1. **Measure the cord:** find out with a multimeter whether it's straight or crossed, and solder the boards to match. Otherwise you connect 3V3 to GND.
2. **The ESP32 on the breadboard:** across the middle gap. The 3V3 pin goes to the red rail and GND to the blue or black rail, so both controllers get their power from those rails.
3. **The RJ10 boards in the pillar:** solder an RJ10 socket and four pins onto a small board of 2 × 8 cm, one for each controller. Put it into the breadboard, or connect it with four jumper wires.
4. **In each controller:** an RJ10 socket and the accelerometer on one board. The accelerometer preferably sits on a female header, so it can be **replaced**.
5. **Two I2C buses in the code,** one for each controller.
6. **Testing:** connect one controller first and test it, and only then the second one.

Most accelerometer boards already have **pull-up resistors**. If the data falters over a 4 m cord, we can add a resistor of 4.7 kΩ from SDA to 3V3 and from SCL to 3V3, for each controller.

<div class="flipbook" aria-label="Claude's step-by-step plan for the RJ10 cords, 6 pages, in Dutch">

![Claude's step-by-step plan, step 1, overview: both controllers are connected to adapters and the ESP32 in the pillar with spiral cords](./rj10-plan-1.jpg)

![Claude's step-by-step plan, step 2, measure the cord first: straight or crossed, crossed is most common](./rj10-plan-2.jpg)

![Claude's step-by-step plan, step 3, the adapter board in the pillar (two of them): RJ10 pins to 3V3, SDA, SCL and GND](./rj10-plan-3.jpg)

![Claude's step-by-step plan, step 4, the board in the controller (two of them): RJ10 pins to the sensor, drawn for a crossed cord](./rj10-plan-4.jpg)

![Claude's step-by-step plan, step 5, the breadboard and the ESP32: what connects to what](./rj10-plan-5.jpg)

![Claude's step-by-step plan, step 6, testing: code that scans both I2C buses for the sensors](./rj10-plan-6.jpg)

</div>

We can't copy the plan exactly:

- **The pins:** 21/22 and 32/33 are those of a regular ESP32. On our **ESP32-S3** we keep the pins from test 2: 8 and 9 for player 1, 10 and 11 for player 2. The code has to use those pins too.
- **The USB cable:** Claude suggests a regular USB adapter for later. But our game reads the sensor data over USB, so the ESP32 has to stay connected to the **computer**.

This is all still **on paper**: we can only test it when the parts arrive.

### What I ordered

In the end I bought three things on 29 November, which should arrive on Tuesday 1 December:

| Part | Amount | Price | What it's for |
| --- | --- | --- | --- |
| Set of double-sided prototype circuit boards, with pin headers and screw terminals (46 pieces) | 1 | €10.77 | The small boards at both ends of each cord |
| RJ10 sockets with 4 pins (12 pieces) | 1 | €6.76 | Plugging the cords in and out |
| RJ10 spiral cord with 4 wires, 4 m | 2 | €1.79 each | One cord per controller |
| **Total** | | **€21.11** | |

<div class="carousel" aria-label="The three parts we ordered">

![A set with green prototype circuit boards, pin headers and blue screw terminals](./order-boards.jpg)

![Small black RJ10 sockets with four pins](./order-sockets.jpg)

![Two ends of a black spiral telephone cord with RJ10 plugs](./order-cord.jpg)

</div>

## The installation

- An **LED wall of 3 × 2 metres**, probably with a pixel pitch of 1.9 or 2.5.
- A **stack of books** with two buttons on top, and the two controllers attached to it with cables.
- The game doesn't have to come online.

## What we still have to find out

- **The new cables:** do the spiral cords work reliably at this length, and are they crossed?
- **Buttons:** how do they connect to the ESP32 in the docking station?
- **Calibration:** how can we make it automatic?
- **Handover:** a simple script to run the game locally, with clear steps, and the device the client needs.
- **LED wall:** the resolution, scaling and price, which we have to discuss with a building partner.
