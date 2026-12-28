# Big eyes: how to assemble and solder the two boards

[Español](README.es.md) · [Guide for the other masks](../README.md)

For the mask with two big eyes: 2 × **Waveshare ESP32-P4-WIFI6** and 2 × 4" round display
**Waveshare 4-DSI-TOUCH-C**. One board is the **main** one (the left eye, seen from outside, facing the mask) and the
other is the **follower** (the right eye). Both run the same firmware.

> **Not tested on a board yet.** The pins come from the official schematic, compared with Waveshare's photo and with the
> firmware. If a letter on your board does not match the drawing, trust the board: stop and ask.

## Before soldering: test each board

A soldered board usually cannot be returned. With each one, and without soldering anything to the board:

1. Plug it in on its own and press “Connect and install” on
   [“Install on the board”](https://chameleoneyes.com/editor/instalar.html#p4). Write down the chip version it shows.
2. Unplug it, connect its display ([section 2](#2-the-display-and-the-camera)) and plug it in again. You should see an eye.
3. Will it have a camera? Test it now, with
   [step 8 of the first-day guide](../../firmware-p4/README.md#paso-8-la-cámara) (in Spanish). On the board that will be the
   follower, only up to point 26. **Do not leave it for later:** once the two boards are joined, the panel no longer opens the
   follower.
4. Unplug it and repeat with the other one.

If something fails, [the first-day guide](../../firmware-p4/README.md) (in Spanish) explains it step by step.

## What is soldered and what is not

| What | Where | Soldered? |
|---|---|---|
| Jumper between 31 and GND | only on the follower | yes |
| 3-wire cable between the boards | 28, 29 and GND of both | yes |
| Air sensor and fans | only on the main board, six pins in a row | yes |
| Displays and cameras | the connectors of each board | no, they plug in |
| The 5 V for the display | the white `USB` connector of each board | no, its cable plugs in |
| Power | the USB-C of each board | no, it plugs in |
| Infrared LEDs | 3V3 and GND of each board | yes, but [last of all](#5-what-is-not-soldered-yet) |

You need: thin flexible wire in several colours (26 or 28 AWG), 2 × 1 kΩ resistors, heat-shrink tubing, a multimeter
and, for **each** fan, an AO3400A transistor on a SOT-23 adapter, a 1N5819 or 1N4148 diode, a 100 Ω resistor and a
10 kΩ resistor.

## 1. The jumper and the cable between the boards

![Both boards, with the crossed three-wire cable and the jumper of the follower](img/en/placas.svg)

<!-- gen:placas -->
| Wire | On the main board | On the follower | In the middle |
|---|---|---|---|
| orange | **28** (left, 7th from the top) | **29** (left, 6th from the top) | 1 kΩ resistor |
| blue | **29** (left, 6th from the top) | **28** (left, 7th from the top) | 1 kΩ resistor |
| black | **GND** (left, 8th from the top) | **GND** (left, 8th from the top) | nothing |
| jumper | nothing | **31** to **GND** (left, pins 3 and 4 from the top, next to each other) | |
<!-- /gen -->

1. **Everything unplugged.** Lay both boards with the USB-C at the top and the connectors facing you.
2. On the follower, join 31 and GND with a short piece of wire. Label that board “follower”.
3. Cut three equal wires, as short as you can. In the middle of the orange one and the blue one, solder a 1 kΩ resistor
   and cover it with tubing.
4. Solder the six ends as the table says.
5. Check it with the multimeter, with nothing plugged in:

| Between | It should read |
|---|---|
| GND of one board and GND of the other | beeps |
| 28 of the main board and 29 of the follower | about 1000 Ω |
| 29 of the main board and 28 of the follower | about 1000 Ω |
| 31 and GND, on the follower | beeps |
| 31 and GND, on the main board | no beep |
| 28 and 29, 28 and GND, 29 and GND, on each board | no beep |

## 2. The display and the camera

![The display ribbon, its power cable and the camera ribbon](img/en/enchufes.svg)

The same on both boards. Nothing is soldered: the 22-pin ribbon and the power cable come in the display's box.

**The board has two connectors called USB. They are not the same:**

| Connector | What it is for |
|---|---|
| **USB-C**, the one on the top edge | Installing the firmware and powering the board. |
| **Small white `USB`**, with the letters `V D- D+ G` | Here it only gives the 5 V to the display. Its cable **plugs in**; it is not soldered. |

1. **The power cable, first only on the board,** in the white connector. Check that red lands on **V** and black on **G**.
   Plug in the USB-C and measure at the other end: between 4.75 and 5.30 V, with no minus sign. Unplug the USB-C and
   connect that end to the display.
2. **The ribbon, into `DISPLAY`.** Check its direction with the multimeter before powering anything:
   [like this](../../firmware-p4/README.md#la-cinta) (in Spanish).
3. The back cover of the display is aluminium. Put something that does not conduct between it and the board.

**The camera, once the display works.** With everything unplugged, its ribbon goes into `CAMERA`. For now, no LEDs, and
with the filter it comes with still on. What you should see, and what to do if you do not:
[step 8 of the first-day guide](../../firmware-p4/README.md#paso-8-la-cámara) (in Spanish).

## 3. The sensor and the fans

![The six pins of the main board, the two splices, the sensor and both fans](img/en/tira.svg)

<!-- gen:tira -->
| Pin of the main board | Where it is | Colour | Where it goes |
|---|---|---|---|
| **3V3** | right, 5th from the top | red | 3.3 V splice: `VCC` and `CS` of the sensor, and both 10 kΩ resistors |
| **20** | right, 6th from the top | purple | `SDA` of the sensor |
| **21** | right, 7th from the top | teal | `SCL` of the sensor |
| **GND** | right, 8th from the top | black | GND splice: `GND` and `SDO` of the sensor, both transistors and the black wire of the power bank |
| **22** | right, 9th from the top | orange | circuit of fan 1 |
| **23** | right, 10th from the top | blue | circuit of fan 2 |
<!-- /gen -->

Make both splices (3.3 V and GND) on a small piece of perfboard. The sensor takes **3.3 V only**: 5 V destroys it.

![The circuit of one fan](img/en/ventilador.svg)

Build and test one fan before making the second one:
[step by step, with what to measure](../../firmware-p4/README.md#paso-7-los-ventiladores) (in Spanish).

## 4. Power

- **Each board through its own USB-C**, to one output of the power bank. The fans, to another output, with a cut USB
  cable.
- **Do not solder 5 V to the boards** (`VBUS` and `VSYS` stay empty). That way two supplies are never joined.
- To use the panel with a computer: take the USB-C of the main board out of the power bank and plug it into the computer.
  Everything else stays as it is.
- **A power bank that gives 3 A in total.** The sum, not measured yet: up to 0.9 A per eye and 0.15 A per fan, 2 × 0.9 +
  2 × 0.15 = 2.1 A.

## 5. What is not soldered yet

- **The infrared LEDs**, until you have checked the camera, first with its filter and then without it
  ([step 8](../../firmware-p4/README.md#paso-8-la-cámara), in Spanish). They sit very close to the eye and their light is
  invisible:
  - **3 cm or more from the eye**. **2 LEDs per camera to start with, and 4 at most.**
  - Only 850 nm, SMD 1206, without a lens: the sums are for that LED and are in the
    [guide for the other masks](../README.md), under “Infrared light for the camera”. **If yours is a different one, do not
    put it near an eye: ask.** Above all if it is a 5 mm one with a lens.
  - On 3V3 and with a 1 kΩ resistor each: never on 5 V, and never night-vision illuminators.
  - Before bringing one near an eye, measure its current: about 2 mA.
- **Pins 4 and 5 of the main board**: leave them free, they are for the remote.

## What today's firmware does

With the cable and the jumper in place, the main board leads and the follower moves its eye in step with it. That part is
written, but nobody has tested it on a board. How to power up both, and what each one has to say (in Spanish):
[step 10 of the first-day guide](../../firmware-p4/README.md#paso-10-la-segunda-placa). If the “# …” line of the main board
does not say “otra placa:”, it runs an older firmware, and each board moves its eye on its own. You can solder the cable all
the same.

The camera part is written, but nobody has tested it on a board. If the “# …” line of yours does not say “cámara:”, it runs
an older firmware.

## Where the pins come from

From [Waveshare's schematic](https://files.waveshare.com/wiki/ESP32-P4-WIFI6/ESP32-P4-WIFI6.pdf) (header U10 and
connectors J1, J2 and P1), read on 2026-12-27. The drawings and tables are generated from
[`conexiones.json`](conexiones.json), which is compared with the firmware.
