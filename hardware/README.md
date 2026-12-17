# Build guide: wiring the eyes

[Español](README.es.md)

How to connect a board and two round displays so that a mask gets Chameleon Eyes: what to buy,
where every wire goes and what each wire does. The simple drawings come first, the technical ones
after them.

> **Not tested on real hardware yet.** The firmware compiles and its logic is tested on a computer,
> but nobody has powered a board with it so far. Read every drawing as "this is what the firmware
> expects", not as "this is known to work". This notice will go away, combination by combination,
> as each one is tried.

## What you are building

One small board runs the eyes and each round display shows one eye. The two displays share every
wire except one, so the whole job is nine pins on the board and eight on each display.

Left and right are always as seen from the front, facing the mask, the same as in the editor's
preview. The left eye is the display you see on your left when you look at the mask; it sits in
front of the wearer's right eye.

On a phone the drawings are small: tap one to open it full size. The table next to each drawing
says the same in text.

## Choose your combination

| | Board | Displays | Status |
|---|---|---|---|
| **A** | Seeed Studio XIAO ESP32-S3 (plain or Sense) | 2 × GC9A01, round, 1.28", 240 × 240 | Supported by today's firmware. Not tried on a board yet. |
| **B** | Another ESP32-S3 board with 8 MB of PSRAM, for example ESP32-S3-DevKitC-1 N16R8 | 2 × GC9A01, round, 1.28", 240 × 240 | Same firmware file as A, wired by GPIO number. Not tried on a board yet. |
| **C** | Seeed Studio XIAO ESP32-C3, small and cheap | 2 × GC9A01, round, 1.28", 240 × 240 | Coming later. No firmware yet. |
| **D** | ESP32-P4-WIFI6 | 2 × ST77916, round, 1.85" | Coming later. No firmware yet. |
| **E** | 2 × ESP32-P4-WIFI6-Touch-LCD-4C | Built into each board | Coming later. No firmware yet. |

Open the one you have:

<details>
<summary><b>A. XIAO ESP32-S3 + 2 × GC9A01 1.28"</b> (the one to start with)</summary>

> **Not tested on real hardware yet.** This is the combination the firmware was written for and the
> first one that will be tried.

### A1. What to buy

| Part | How many | Notes |
|---|---|---|
| Seeed Studio XIAO ESP32-S3, plain or Sense | 1 | Both have the 8 MB of PSRAM the eyes need. The Sense adds a camera and a microphone that the firmware does not use yet. Other XIAO boards (C3, C6, RP2040, SAMD21) are different chips and today's firmware does not run on them. The C3 is planned: see combination C. |
| Round GC9A01 display, 1.28", 240 × 240, SPI | 2 | It must have a **CS** pin. With a **BLK** (or BL) pin the firmware can dim the backlight; without one the backlight normally stays fully on. If its row of pins comes loose in the bag, it has to be soldered on. |
| USB-C cable that carries data | 1 | Charge-only cables cannot install the firmware. |

Wire, tools and power are listed further down, in [Parts for everything else](#parts-for-everything-else).

### A2. The whole picture

![Simple wiring of the XIAO ESP32-S3 with the two GC9A01 displays](img/en/a-general.svg)

<!-- gen:cables-a -->
| Board pin | Display pin | Which display | Wire in the drawings |
|---|---|---|---|
| **3V3** | **VCC** | both | red |
| **GND** | **GND** | both | black |
| **D8** (GPIO7) | **SCL** | both | yellow |
| **D10** (GPIO9) | **SDA** | both | blue |
| **D2** (GPIO3) | **DC** | both | green |
| **D3** (GPIO4) | **RES** | both | purple |
| **D0** (GPIO1) | **CS** | left | orange |
| **D1** (GPIO2) | **CS** | right | brown |
| **D6** (GPIO43) | **BLK** | both | grey |
<!-- /gen -->

Before you start:

- The drawing shows which pin goes to which pin, not how the parts sit in the mask.
- Pin order is different from one display module to another. Go by the name printed next to each
  pin, never by its position. Some modules print SCK or CLK for SCL, MOSI or DIN for SDA, RST for
  RES and BL for BLK: they are the same pins.
- The XIAO is drawn from above with the USB-C connector at the top, like Seeed's own pinout.
- Wire colours are only a suggestion, but using one colour per signal makes mistakes easy to spot.

### A3. Step by step

#### Before wiring

1. Install the firmware with the board on its own, nothing connected to it. The two ways (from the
   browser or with esptool) are in [Build it yourself](../README.md#build-it-yourself). Doing this
   first tells you that the board and the USB cable are fine.
2. Unplug the USB cable. Do all the wiring with the board unpowered.

#### Step 1 of 5: power

![Step 1: 3V3 to VCC and GND to GND on both displays](img/en/a-paso-1.svg)

Use the **3V3** pin, not 5V: not every display module accepts 5 V.

#### Step 2 of 5: data

![Step 2: D8 to SCL and D10 to SDA on both displays](img/en/a-paso-2.svg)

The names SCL and SDA look like I²C, but this is SPI: SCL is the clock and SDA is the data.

#### Step 3 of 5: control

![Step 3: D2 to DC and D3 to RES on both displays](img/en/a-paso-3.svg)

#### Step 4 of 5: CS, one for each display

![Step 4: D0 to CS on the left display and D1 to CS on the right display](img/en/a-paso-4.svg)

These two wires decide which display is which: the one on D0 is the left eye, the display on your
left when you look at the mask from the front.

#### Step 5 of 5: backlight

![Step 5: D6 to BLK on both displays](img/en/a-paso-5.svg)

On most of these modules BLK is only the input of a small transistor that switches the backlight,
so one board pin can control both displays. Two cases are different:

- Your modules have no BLK pin: skip this step. Their backlight is always on.
- The seller says that the pin (often labelled LED) powers the backlight directly: do not connect
  it to D6, because a board pin cannot give that much current. Connect it the way the seller says,
  normally to 3V3. The backlight then stays fully on and the brightness setting does nothing.

#### First power-on

1. Check every wire once more, by name. With a multimeter, make sure 3V3 and GND are not joined.
2. Plug in the USB cable. Within a couple of seconds both displays should light up with the
   chameleon's eyes, which blink and look around on their own.
3. Before fixing the displays into the mask, turn each one until its eye is the right way up. The
   image cannot be rotated from the app yet.
4. Look at the displays from the front and compare them with the preview in the editor: the eye
   on the left there has to be the display on your left. If they are the other way round, swap the
   two CS wires (D0 and D1).

If it does not look like that, go to [If something does not work](#if-something-does-not-work).

### A4. Technical schematic

![Schematic of the XIAO ESP32-S3 with the two GC9A01 displays](img/en/a-esquema.svg)

- The 3V3 pin is the output of the XIAO's regulator (up to 700 mA according to Seeed).
- Pins left free for what comes later: D4 and D5 (I²C, gyroscope), D7 (UART, eye-tracking board)
  and D9.
- On the Sense, the SD card slot uses the same clock and data lines (GPIO7 and GPIO9). Leave the
  slot empty for now.
- GPIO3 (DC) is a strapping pin of the ESP32-S3. A display input does not drive it, so it should
  not affect start-up; keep it in mind if you connect anything else to that line.

</details>

<details>
<summary><b>B. Another ESP32-S3 board with 8 MB of PSRAM + 2 × GC9A01 1.28"</b> (example: ESP32-S3-DevKitC-1 N16R8)</summary>

> **Not tested on real hardware yet.** The chip and the memory are the same as in A, so the same
> firmware file is expected to work when the displays are wired to the same GPIO numbers. Nobody
> has tried it.

### B1. What to buy

| Part | How many | Notes |
|---|---|---|
| ESP32-S3 board whose module is an **N8R8** or an **N16R8** (8 MB of octal PSRAM and 8 or 16 MB of flash) | 1 | Example: Espressif ESP32-S3-DevKitC-1 with the N16R8 module. It must bring out GPIO 1, 2, 3, 4, 7, 9 and 43 and have the chip's own USB port. Copies of this board by other makers can have the pins in other places: go by the GPIO number printed on yours. |
| Round GC9A01 display, 1.28", 240 × 240, SPI | 2 | Same as in A: it must have a **CS** pin. |
| USB cable that carries data | 1 | For the port marked **USB**. |

These do not work with this firmware file: boards without PSRAM (N8, N16), boards with 2 MB of
PSRAM (N8R2, N4R2), the N32R8V and the N32R16V (their flash is a different kind), and chips that
are not an ESP32-S3 (ESP32, S2, C3, C6). The N16R16V has not been looked at.

### B2. The whole picture

![Simple wiring of the ESP32-S3-DevKitC-1 with the two GC9A01 displays](img/en/b-general.svg)

<!-- gen:cables-b -->
| Board pin | Display pin | Which display | Wire in the drawings |
|---|---|---|---|
| **3V3** (J1, pin 1) | **VCC** | both | red |
| **G** (GND; J3, pin 1) | **GND** | both | black |
| **GPIO7** (J1, pin 7) | **SCL** | both | yellow |
| **GPIO9** (J1, pin 15) | **SDA** | both | blue |
| **GPIO3** (J1, pin 13) | **DC** | both | green |
| **GPIO4** (J1, pin 4) | **RES** | both | purple |
| **GPIO1** (J3, pin 4) | **CS** | left | orange |
| **GPIO2** (J3, pin 5) | **CS** | right | brown |
| **TX** (GPIO43; J3, pin 2) | **BLK** | both | grey |
<!-- /gen -->

Before you start:

- The board is drawn from above with the antenna at the top, like Espressif's own pinout. Its
  pins are labelled with the GPIO number.
- It has two USB ports. Use the one marked **USB** (orange outline in the drawing) to install from
  the browser and to read the log. The **UART** port also powers the board and works with esptool,
  but the browser installer does not list it.
- GPIO43 is also the TX line that goes to the board's USB-to-UART chip. Sharing it with the
  backlight does no harm.
- Everything said in A about the displays applies here too: pin names, pin order and the BLK pin.

### B3. Step by step

#### Before wiring

1. Install the firmware with the board on its own, through the port marked **USB**. It is the same
   file as for the XIAO; see [Build it yourself](../README.md#build-it-yourself).
2. Unplug the USB cable. Do all the wiring with the board unpowered.

#### Step 1 of 5: power

![Step 1: 3V3 to VCC and G to GND on both displays](img/en/b-paso-1.svg)

Use a **3V3** pin, not 5V: not every display module accepts 5 V.

#### Step 2 of 5: data

![Step 2: GPIO7 to SCL and GPIO9 to SDA on both displays](img/en/b-paso-2.svg)

#### Step 3 of 5: control

![Step 3: GPIO3 to DC and GPIO4 to RES on both displays](img/en/b-paso-3.svg)

#### Step 4 of 5: CS, one for each display

![Step 4: GPIO1 to CS on the left display and GPIO2 to CS on the right display](img/en/b-paso-4.svg)

#### Step 5 of 5: backlight

![Step 5: TX (GPIO43) to BLK on both displays](img/en/b-paso-5.svg)

#### First power-on

1. Check every wire once more, by name. With a multimeter, make sure 3V3 and G are not joined.
2. Plug in the USB cable. Within a couple of seconds both displays should light up with the
   chameleon's eyes, which blink and look around on their own.
3. Before fixing the displays into the mask, turn each one until its eye is the right way up.
4. Look at the displays from the front and compare them with the preview in the editor: the eye
   on the left there has to be the display on your left. If they are the other way round, swap the
   two CS wires (GPIO1 and GPIO2).

### B4. Technical schematic

![Schematic of the ESP32-S3-DevKitC-1 with the two GC9A01 displays](img/en/b-esquema.svg)

- J1 and J3 are the two pin headers, numbered from the antenna end, as in Espressif's documentation.
- The board's RGB LED is not used.

</details>

<details>
<summary><b>C. XIAO ESP32-C3 + 2 × GC9A01 1.28"</b> (coming later)</summary>

> **No firmware yet.** Today's firmware does not start on an ESP32-C3: it needs the 8 MB of PSRAM
> of the boards in A and B, and a C3 has none. A version for the C3 is planned. The drawings show
> where the wires are expected to go; pins and parts may change before it works.

| Part | How many | Notes |
|---|---|---|
| Seeed Studio XIAO ESP32-C3 | 1 | Cheaper than the XIAO ESP32-S3, with a slower chip and much less memory. Other ESP32-C3 boards, such as the SuperMini, have their pins in other places: there is no drawing for them yet. |
| Round GC9A01 display, 1.28", 240 × 240, SPI | 2 | The same displays as in A and B. |

![Planned wiring of the XIAO ESP32-C3 with the two GC9A01 displays](img/en/c-general.svg)

<!-- gen:cables-c -->
| Board pin | Display pin | Which display | Wire in the drawings |
|---|---|---|---|
| **3V3** | **VCC** | both | red |
| **GND** | **GND** | both | black |
| **D8** (GPIO8) | **SCL** | both | yellow |
| **D10** (GPIO10) | **SDA** | both | blue |
| **D2** (GPIO4) | **DC** | both | green |
| **D3** (GPIO5) | **RES** | both | purple |
| **D0** (GPIO2) | **CS** | left | orange |
| **D1** (GPIO3) | **CS** | right | brown |
| **D6** (GPIO21) | **BLK** | both | grey |
<!-- /gen -->

![Planned schematic of the XIAO ESP32-C3 with the two GC9A01 displays](img/en/c-esquema.svg)

- The XIAO ESP32-C3 has the same shape and the same labels as the XIAO ESP32-S3, so the plan is the
  same wire on the same label as in A. Only the chip's own numbers (GPIO) are different.
- Three of those labels are strapping pins of the ESP32-C3, which the chip reads when it starts:
  D0, D8 and D9. A display input should not disturb them, but it is the first thing to check when
  the firmware exists.
- D6 also carries the chip's start-up messages, so expect the same flash of the backlight as in A.
- Whether one C3 can move both displays smoothly is not known yet.

</details>

<details>
<summary><b>D. ESP32-P4-WIFI6 + 2 × ST77916 1.85"</b> (coming later)</summary>

> **No firmware yet.** This is the plan for bigger, sharper eyes. The parts, the pins and even the
> board may change before it works, so do not buy anything for this project from this list yet.

| Part | How many | Notes |
|---|---|---|
| ESP32-P4-WIFI6 board | 1 | Much faster than the ESP32-S3, with a 2D accelerator. |
| Round ST77916 display, 1.85" | 2 | Bigger than the GC9A01 and connected by QSPI. |
| Camera with CSI connector | 1 | For eye tracking, on the same board. |

There is no wiring drawing until there is firmware to check it against.

</details>

<details>
<summary><b>E. 2 × ESP32-P4-WIFI6-Touch-LCD-4C</b> (coming later)</summary>

> **No firmware yet.** This is the plan for the largest eyes. It may change before it works, so do
> not buy anything for this project from this list yet.

| Part | How many | Notes |
|---|---|---|
| ESP32-P4-WIFI6-Touch-LCD-4C | 2 | A board with its own round touch display. One for each eye, kept in step with each other. |

There is no wiring drawing until there is firmware to check it against.

</details>

## The whole system

The eyes work with just a board and two displays. This map shows everything the mask can grow
into:

![System map: the display board in the centre; around it, the two displays, the sensors, the eye tracking boards, the remote and the phone or computer](img/en/sistema.svg)

In green ("today"), what the firmware already does: drive the two displays, and it is installed
over USB. In orange ("later"), the plans. **None of the plans has firmware yet.** They are drawn
so that the pins stay reserved and you can see where each part will go.

The add-on drawings are made for XIAO boards. On another board, like the one in combination B,
their pins are not decided yet: do not copy them by GPIO number, because on that board they may
already be in use. Open the one you want:

<details>
<summary><b>Sensors: gyroscope and light sensor</b> (planned)</summary>

> **No firmware yet.** The plan: a gyroscope so that the eyes follow the movement of the head, and a
> light sensor so that the pupils and the brightness of the displays react to the light around
> you. Parts and pins may change before it works.

| Part | How many | Notes |
|---|---|---|
| BMI160 gyroscope and accelerometer module, I²C | 1 | It has to be fixed firmly to the mask, anywhere. |
| Light sensor module, BH1750 or VEML7700, I²C | 1 | It has to see the light outside the mask, not the light of the displays. |
| Thin wire | 4 colours | The same wire as for the displays. |

![Wiring of the gyroscope and the light sensor to the board](img/en/sensores.svg)

<!-- gen:anadido-sensores -->
| Board pin | Goes to pin | Wire in the drawing | Direction | What it does |
|---|---|---|---|---|
| **3V3** | **VIN** (gyroscope), **CS** (gyroscope), **VCC** (light sensor) | red | power | Powers both sensors with 3.3 V. On the gyroscope it also goes to CS, which keeps it talking over I²C. |
| **GND** | **GND** (gyroscope), **SAO** (gyroscope), **GND** (light sensor), **ADDR** (light sensor) | black | power | Common ground of the board and the sensors. SAO and ADDR to ground fix the address of each sensor on the bus. |
| **D5** (GPIO6) | **SCL** (gyroscope, light sensor) | teal | board → sensors | Clock of the I²C bus. Shared by both sensors. |
| **D4** (GPIO5) | **SDA** (gyroscope, light sensor) | pink | both ways | Data of the I²C bus: the board asks and each sensor answers. Shared by both. |
<!-- /gen -->

- Both sensors hang from the same four wires. You can fit one, the other or both.
- On the gyroscope, CS goes to 3V3 and SAO goes to GND. On the BH1750 light sensor, ADDR goes to
  GND. These pins set how the sensor talks and which address it answers to: left floating, the
  sensor may not answer. The easiest way is to make those links on the module itself, with a short
  piece of wire to its own power or ground pin.
- If your module lacks one of those pins (the VEML7700 has no ADDR), there is nothing to do. Any
  other pin it has, such as INT, stays unconnected.
- Pin names differ between modules: power can be called VIN, VCC or 3V3. Go by the name, as with
  the displays. If your module has both VIN and 3V3, use only 3V3 and leave VIN unconnected.
- Power them from 3V3, not from 5V.
- On a XIAO ESP32-C3 the labels printed on the board are the same.

</details>

<details>
<summary><b>Eye tracking: the cameras that watch your eyes</b> (planned)</summary>

> **No firmware yet.** The plan: a small camera, inside the mask, looks at one of your eyes, and
> that tells the board of the displays where you are looking, so that the eyes of the mask move
> like yours and blink when you blink. A second camera for the other eye makes winks possible.
> Parts and pins may change before it works.

There are three ways to build it. What changes is how many boards you carry and how the camera
reaches the board of the displays:

| Build | Boards | Eyes it follows | Wires between boards |
|---|---|---|---|
| **1. All in one board** | 1 XIAO ESP32-S3 Sense, which carries the displays and the camera | 1, no winks | None |
| **2. All in one, plus another camera board** | 2 XIAO ESP32-S3 Sense: the board of the displays watches one eye and the other board, the other eye | 2, with winks | 1 data wire and ground |
| **3. Separate camera boards** | The board of the displays, without a camera, and 1 or 2 XIAO ESP32-S3 Sense | 1 or 2 | 1 data wire for each camera board, and ground |

Two cameras cannot be connected to the same board: the chip has only one camera port, and the
camera takes 14 of its pins. That is why the second eye always needs its own board.

| Part | How many | Notes |
|---|---|---|
| Seeed Studio XIAO ESP32-S3 Sense | Build 1: 1. Build 2: 2. Build 3: 1 or 2, besides the board of the displays. | The one with the camera connector: one for each eye you want to follow. In builds 1 and 2 the board of the displays has to be a Sense. The plain XIAO ESP32-S3 does not have that connector: it is fine for the displays in build 3, not for carrying a camera. |
| Camera and infrared light | Not decided | The camera sold with the board is meant for normal pictures. Which camera and which light will be used is not decided. |
| Thin wire | 2 or 3 colours | Only in builds 2 and 3. One data wire for each board, and ground. |
| 1 kΩ resistor | 1 for each data wire | Only in builds 2 and 3. Recommended. It goes in series, anywhere along the data wire: it stops a powered board from feeding an unpowered one through that wire. |

**Build 1: all in one board**

![Planned build with a single board: XIAO ESP32-S3 Sense with its camera and the two displays](img/en/seguimiento-una.svg)

<!-- gen:sense -->
| Part of the small board | Chip pins | What it means for you |
|---|---|---|
| Camera | GPIO10, GPIO11, GPIO12, GPIO13, GPIO14, GPIO15, GPIO16, GPIO17, GPIO18, GPIO38, GPIO39, GPIO40, GPIO47, GPIO48 (14 pins: 1 clock, 8 image, 3 sync and 2 settings) | They run inside, none reaches the edges: they take no pins from the displays or the add-ons. |
| Microphone | GPIO41, GPIO42 | It runs inside. This project does not use it. |
| Card slot | GPIO21 (inside) and **D8** (GPIO7), **D9** (GPIO8), **D10** (GPIO9) | Leave it empty. Pins already in use: D8 and D10 (displays), D9 (eye tracking, second board). |
<!-- /gen -->

- The displays are wired exactly as in combination A. The camera adds no wires: it plugs into the
  board through its own connector.
- Leave the card slot empty on that board: some of its lines are pins that the displays use. Seeed
  warns that the card and those pins cannot be used at the same time. The small camera board has
  a jumper (J3) that disconnects the slot: do not cut it on your own. With the slot empty it
  should not be needed, but nobody has tried it yet. If it turns out to be needed, this guide
  will say so.
- One camera follows one eye. Both eyes of the mask move and blink together, with no winks.
- The whole board has to sit where the camera can see your eye, and the wires to the two displays
  start from there. The camera that comes with the board has a very short cable. Whether a camera
  with a longer cable will work is not decided.
- Nobody has measured yet whether a single board can cope with everything: drawing both displays
  and reading the camera at the same time. If it cannot, fall back to build 3.

**Builds 2 and 3: separate camera boards**

![Planned wiring of the eye-tracking boards to the board of the displays](img/en/seguimiento.svg)

<!-- gen:anadido-seguimiento -->
| Board pin | Goes to pin | Wire in the drawing | Direction | What it does |
|---|---|---|---|---|
| **D7** (GPIO44) | **D6 (TX)** (tracking board) | lime green | tracking board → board | The gaze arrives here: where the pupil is and whether the eye is open. |
| **D9** (GPIO8) | **D6 (TX)** (second board) | light blue | second board → board | The same, from the other eye. With both, winks can be copied. |
| **GND** | **GND** (tracking board, second board) | black | reference | Common ground of the boards: without it the data cannot be read. |
<!-- /gen -->

- In build 2, the board of the displays is the one in the drawing of build 1, with its camera, and
  from this drawing you only add the first tracking board: one data wire and ground.
- Each board is powered through its own USB port, for example from a power bank with two outputs.
  Do not join the 5V or 3V3 pins of two boards.
- The second tracking board is planned only where the board of the displays is an ESP32-S3. On a
  XIAO ESP32-C3 that label is also the BOOT pin.

This applies to all three builds. **Do not add infrared LEDs near the eye on your own.** Infrared
light cannot be seen and does not make you blink, so too much of it does harm without any warning.
This guide will give the part, the current and the distance once they are worked out.

</details>

<details>
<summary><b>Remote and glove</b> (planned)</summary>

> **No firmware yet.** The plan: a small remote in your hand, or contacts on the fingers of a glove,
> to change expression without touching the phone. It talks to the mask by radio, so no wire goes
> from the hand to the mask. Parts and pins may change before it works.

| Part | How many | Notes |
|---|---|---|
| Seeed Studio XIAO ESP32-C3 | 1 | Its small antenna has to be plugged in for the radio to reach. |
| Push buttons | 3 | For a glove: a contact on three fingers and one on the thumb. |
| 3.7 V single-cell lithium battery | 1 | Pick one with a protection circuit (cells sold with wires and a connector usually have one). Soldered to the battery pads under the board, which charges it from USB. Check the polarity against [Seeed's page](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/) before soldering. |
| Thin wire | 4 colours | |

![Planned wiring of the remote: a XIAO ESP32-C3 with three buttons](img/en/mando.svg)

<!-- gen:anadido-mando -->
| Board pin | Goes to pin | Wire in the drawing | Direction | What it does |
|---|---|---|---|---|
| **D1** (GPIO3) | **A** (button 1) | orange | button → board | Pressing button 1 joins this pin to ground. It also wakes the remote up. |
| **D2** (GPIO4) | **A** (button 2) | green | button → board | The same for button 2. |
| **D3** (GPIO5) | **A** (button 3) | purple | button → board | The same for button 3. |
| **GND** | **B** (button 1, button 2, button 3) | black | reference | The other leg of the three buttons. |
<!-- /gen -->

- Each button is planned to do three things: a short press, a long press and a double press.
- The buttons go to pins that can wake the chip up, so that the remote sleeps between presses and
  the battery lasts.
- Leave D0, D8 and D9 without buttons: the chip reads them when it starts, and a button held down
  there could stop it from starting.
- The board cannot measure its own battery. How to show what is left is not designed yet.

</details>

## Parts for everything else

These lists are the same for combinations A and B.

### To try it on the desk first

Nothing here is soldered to the displays, so you can check that everything works before it goes
into the mask.

| Part | How many | Notes |
|---|---|---|
| Breadboard | 1 large or 2 small | The board is pushed into it. Each shared signal gets a row: the board's pin and one wire to each display meet there. |
| Jumper wires, male-to-female | A pack of 40 | You need 16. The male end goes into the breadboard and the female end onto a pin of a display. |
| Jumper wires, male-to-male | 7, only for a wide board | A DevKitC-1 covers almost the whole width of a breadboard and leaves no room for two wires next to a pin: take each shared signal to an empty row with one of these. If one side is left with no free hole at all, put the board across two breadboards. |
| Pin headers for the board | 1 set | On a breadboard the board needs its pins soldered on. A XIAO is sold without them soldered, or with them if the listing says "pre-soldered". A DevKitC-1 comes with them soldered. |

### To mount it in the mask

| Part | How many | Notes |
|---|---|---|
| Thin, flexible stranded wire (28 to 30 AWG, silicone insulation) | 9 colours if you can | One colour per signal. |
| Heat-shrink tubing | 1 assortment | To cover every solder joint. |
| Small connectors | Optional | So that the displays can be unplugged from the board. |
| Something to hold the displays | Depends on the mask | Hot glue, foam tape or a printed ring. |

- A shared wire can go from the board to the first display and from there to the second one, or
  split in two near the board. Both are fine.
- Keep the wires as short as the mask allows. Long wires can show up as noise or stripes on the
  image; the fix is in [If something does not work](#if-something-does-not-work).
- Seen from inside the mask the sides are the other way round: the left eye goes on your right.

### Power

| Part | How many | Notes |
|---|---|---|
| USB power bank | 1 | The simplest option: it plugs into the board's USB port. |
| 3.7 V single-cell lithium battery | Optional, XIAO only | It is soldered to the battery pads on the back of the XIAO, which charges it from USB. Check the polarity against [Seeed's page](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) before soldering. |

- Consumption has not been measured yet. Going by typical figures for these parts (an estimate,
  not a measurement), expect between 100 and 300 mA.
- Some power banks switch themselves off when the load is small. If yours does, try another one.

### Tools

| Tool | Notes |
|---|---|
| Soldering iron with a fine tip, and solder | For the mask. The desk test needs it only for the pin headers. |
| Wire cutters and a wire stripper | |
| Tweezers | The pads are small. |
| Multimeter | Optional, but it finds a wrong or broken wire in seconds. |
| A computer with Chrome or Edge | To install the firmware from the browser. With esptool, any computer with Python. |

## How the two displays share the wires

![How the two displays share the bus: timing of CS, DC, clock and data](img/en/bus.svg)

<!-- gen:senales -->
| Net | Display pin | Other names | GPIO | Direction | What it does |
|---|---|---|---|---|---|
| `+3V3` | **VCC** | VIN, 3V3 | – | power | Powers both displays with 3.3 V. |
| `GND` | **GND** | G | – | power | Common ground of the board and the displays. |
| `SCK` | **SCL** | SCK, CLK | 7 | board → displays | SPI clock: marks when each bit is read. Shared by both displays. |
| `MOSI` | **SDA** | MOSI, DIN | 9 | board → displays | SPI data: commands and image travel here. Shared by both displays. |
| `DC` | **DC** | D/C | 3 | board → displays | Says whether the data line carries a command (0) or image (1). Shared. |
| `RST` | **RES** | RST, RESET | 4 | board → displays | Resets both displays at power-on. Shared. |
| `CS_L` | **CS** | SS | 1 | board → left display | Selects the left display: it only listens while this is 0. A wire of its own. |
| `CS_R` | **CS** | SS | 2 | board → right display | Selects the right display: it only listens while this is 0. A wire of its own. |
| `BL` | **BLK** | BL, LED | 43 | board → displays | Backlight of both displays; brightness is set by PWM. Shared. |
<!-- /gen -->

The values in the drawing and in the table (pins, SPI speed, backlight frequency) are the ones the
firmware uses: a test compares them every time.

## If something does not work

These are the causes to expect from how the firmware works. They will be replaced by real cases as
people try it.

| What you see | Likely cause | What to do |
|---|---|---|
| Nothing lights up | No power, or VCC and GND swapped | Unplug at once. Check 3V3 and GND. |
| The backlight is on but there is no image | A data or control wire is wrong or loose, or the firmware is not installed | Check SCL, SDA, DC, RES and CS by name. Install the firmware again. |
| Only one eye works | The CS wire of the other display, or one of its own joints | Check that display's eight pins. |
| Both displays show exactly the same eye | The two CS pins are joined together | Each CS needs its own wire. |
| The eyes are on the wrong sides | The CS wires are swapped | Swap them. |
| The image is there but the backlight is off or very dim | On this module BLK is not the input the firmware expects | See the two cases in step 5 of A. |
| Red and blue are swapped | The module uses the other colour order | Set `kBgr = false` in the board profile and build the firmware again. |
| Colours look like a photo negative | The module does not need inverted colours | Set `kInvertColors = false` and build again. |
| Noise, stripes or flicker in the image | Wires too long for the SPI speed | Shorten them, or set `kSpiHz` to 40 MHz and build again. |
| The backlight flashes for an instant at power-on | That pin also carries the chip's start-up messages | Nothing: it is expected for now. |
| An eye is upside down or tilted | The display is mounted rotated | Turn the display. Rotating from the app comes later. |
| The browser does not find the board | Charge-only cable, a browser other than Chrome or Edge, or the board needs help to enter install mode | Unplug it, hold its **B** (BOOT) button and plug it back in. |

The board profile and the instructions to build the firmware are in the source code zip of each
release.

## Where the pins in this guide come from

Every pin, table and drawing here is generated from one file, [conexiones.json](conexiones.json).
A test checks that file against the board profile of the firmware
(`firmware/boards/xiao_s3_gc9a01x2.h`), so the guide and the firmware cannot disagree. To change a
pin, change it in both places and run `tools/esquemas.py`: it redraws everything in both languages.
The board profile and that tool are in the source code zip of each release.

Back to the [main page](../README.md).
