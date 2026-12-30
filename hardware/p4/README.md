# Big eyes: how to assemble and solder the two boards

[Español](README.es.md) · [Guide for the other masks](../README.md)

For the mask with two big eyes: 2 × **Waveshare ESP32-P4-WIFI6** and 2 × 4" round display
**Waveshare 4-DSI-TOUCH-C**. One board is the **main** one (the left eye, seen from outside, facing the mask) and the
other is the **follower** (the right eye). Both run the same firmware.

> **Already seen on real boards:** both displays, the cable between the boards, the panel over the board's USB-C, installing the
> firmware from the Android app and the WiFi (2026-12-29, with the program the radio comes with from the factory).
> **Not tested on a board:** the single plug of [section 4](#4-power-a-single-plug), the cameras, the fans, the air sensor, the
> gyroscope and the touch of the displays.
>
> The pins come from the official schematic, compared with Waveshare's photo and with the firmware. If a letter on your board
> does not match the drawing, trust the board: stop and ask.

## Before soldering: test each board

A soldered board usually cannot be returned. With each one, and without soldering anything to the board:

1. Plug it in on its own and press “Connect and install” on
   [“Install on the board”](https://chameleoneyes.com/editor/instalar.html#p4), on a computer, or in the Android app (with
   the app, not tested on a board). Write down the chip version it shows.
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
| Gyroscope | only on the main board, on the same wires as the air sensor: `3V3`, `20`, `21` and `GND` | yes, in [section 3](#the-gyroscope-bmi160) |
| Red and black for the power | `VSYS` and `GND` of both | yes, in [section 4](#4-power-a-single-plug) |
| Separate USB-C socket | those same `VSYS` and `GND`, and 24 and 25 of the main board | yes, and it can wait |
| Displays and cameras | the connectors of each board | no, they plug in |
| The touch of the displays | already in the ribbon of each display | no, there is nothing to build |
| The 5 V for the display | the white `USB` connector of each board | no, its cable plugs in |
| Infrared LEDs | 3V3 and GND of each board | yes, but [last of all](#5-what-is-not-soldered-yet) |

You need:

- Thin flexible wire in several colours (26 or 28 AWG), 2 × 1 kΩ resistors, heat-shrink tubing and a multimeter.
- For the power, red and black wire **of 22 to 24 AWG** and a 5 V, 3 A USB-C charger.
- For the separate socket, a female USB-C socket on a small board, with `5V` (or `VBUS`), `GND`, `D+`, `D−`, `CC1` and `CC2`
  within reach, and 2 × 5.1 kΩ resistors.
- For **each** fan, an AO3400A transistor on a SOT-23 adapter, a 1N5819 or 1N4148 diode, a 100 Ω resistor and a 10 kΩ
  resistor.
- For the gyroscope, a BMI160 module and six thin wires. If its pins come unsoldered, solder them first.

**How to read the letters on the board.** With the USB-C at the top, each letter names **the hole just below it**, not the one
above ([drawing 5](#4-power-a-single-plug), close up). `DISPLAY` partly covers 28: if you cannot see all of it, count from the
top, it is the 7th on the left.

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

**If just one of them is wrong, plug nothing in.** Find the bad joint and measure again. If you cannot find it, take a photo and
ask.

**If it ends up not crossed** (28 to 28 and 29 to 29), the boards cannot hear each other, and from outside it looks as if the
second one were missing. In the panel, the “Mask” tab says “Second board: not connected”, and each eye moves on its own. In the
“# …” line, the main board says `otra placa: no contesta` and the follower, `principal: no contesta (va sola)`. Unplug
everything and measure from 28 of one board to 29 of the other: if it does not read about 1000 Ω, that is it.

## 2. The display and the camera

![The display ribbon, its power cable and the camera ribbon](img/en/enchufes.svg)

The same on both boards. Nothing is soldered: the 22-pin ribbon and the power cable come in the display's box.

**The board has two connectors called USB. They are not the same:**

| Connector | What it is for |
|---|---|
| **USB-C**, the one on the top edge | Installing the firmware, opening the panel and giving power. |
| **Small white `USB`**, with the letters `V D- D+ G` | Here it only gives the 5 V to the display. Its cable **plugs in**; it is not soldered. |

1. **The power cable, first only on the board,** in the white connector. Check that red lands on **V** and black on **G**.
   Plug in the USB-C and measure at the other end: between 4.75 and 5.30 V, with no minus sign. Unplug the USB-C and
   connect that end to the display.
2. **The ribbon, into `DISPLAY`.** Check its direction with the multimeter before powering anything:
   [like this](../../firmware-p4/README.md#la-cinta) (in Spanish).
3. The back cover of the display is aluminium. Put something that does not conduct between it and the board.

**The camera, once the display works.** With everything unplugged, its ribbon goes into `CAMERA`. For now, no LEDs.
- The **BerryBase RPIZ-CAM-NO** (an OV5647 with no infrared filter) is 6 cm long in all. It ends in a 22-contact ribbon that goes straight
  into `CAMERA`. There is no filter to remove, and you do not need the Raspberry Pi 5 ribbon.
- A camera **with** a filter keeps the filter on, and needs the Raspberry Pi 5 ribbon (22 to 15 pins).

What you should see, and what to do if you do not:
[step 8 of the first-day guide](../../firmware-p4/README.md#paso-8-la-cámara) (in Spanish).

## 3. The sensor, the gyroscope and the fans

![The six pins of the main board, the two splices, the sensor, the gyroscope and both fans](img/en/tira.svg)

<!-- gen:tira -->
| Pin of the main board | Where it is | Colour | Where it goes |
|---|---|---|---|
| **3V3** | right, 5th from the top | red | 3.3 V splice: `VCC` and `CS` of the sensor, `3V3` and `CS` of the gyroscope, and both 10 kΩ resistors |
| **20** | right, 6th from the top | purple | `SDA` of the sensor and `SDA` of the gyroscope |
| **21** | right, 7th from the top | teal | `SCL` of the sensor and `SCL` of the gyroscope |
| **GND** | right, 8th from the top | black | GND splice: `GND` and `SDO` of the sensor, `GND` and `SAO` of the gyroscope, both transistors and the black wire of the 5 V |
| **22** | right, 9th from the top | orange | circuit of fan 1 |
| **23** | right, 10th from the top | blue | circuit of fan 2 |
<!-- /gen -->

Make both splices (3.3 V and GND) on a small piece of perfboard. The sensor and the gyroscope take **3.3 V only**: 5 V destroys
them. Each splice must have room for the wires of the sensor, of the gyroscope and of the fans.

![The circuit of one fan](img/en/ventilador.svg)

Build and test one fan before making the second one:
[step by step, with what to measure](../../firmware-p4/README.md#paso-7-los-ventiladores) (in Spanish).

### The gyroscope (BMI160)

> **Not tested on a board.** This is what firmware 0.25.0 or later is meant to do, not something that has been seen.

It goes **only on the main board**. It uses no pins of its own: it shares the four wires of the air sensor. It is a small module
with several pins. Use only these six. The others, nothing.

<!-- gen:giroscopio -->
| Pin of the gyroscope | Goes to, on the main board | Colour |
|---|---|---|
| `3V3` (or `VIN`, if it only has that) | **3V3** (right, 5th from the top) | red |
| `GND` | **GND** (right, 8th from the top) | black |
| `SCL` | **21** (right, 7th from the top) | teal |
| `SDA` | **20** (right, 6th from the top) | purple |
| `CS`: this keeps it talking over I²C | **3V3** (right, 5th from the top) | red |
| `SAO`: this makes its address 0x68 | **GND** (right, 8th from the top) | black |
| the other pins | nothing | |
<!-- /gen -->

- **3.3 V only.** 5 V destroys it, and it can destroy the board too. If the module has both `3V3` and `VIN`, use `3V3`.
- **`CS` and `SAO` are not left loose:** `CS` to 3.3 V and `SAO` to `GND`.

1. **Everything unplugged.** Solder the six wires as the table says. Those of `3V3`, `CS`, `GND` and `SAO` go to the splices.
   Those of `SDA` and `SCL` are joined, with solder and heat-shrink, to the wires of the air sensor that go to 20 and 21.
2. Measure with the multimeter, with nothing plugged in:

| Between | It must read |
|---|---|
| `3V3` and `GND`, on the main board | does not beep continuously |
| `3V3` and `VSYS`, on the main board | does not beep continuously |
| `20` and `21` | does not beep continuously |
| `20` and `3V3`, and `21` and `3V3` | does not beep continuously |
| `20` and `GND`, and `21` and `GND` | does not beep continuously |

Where it says “does not beep continuously”, a short beep when you touch is normal. **If a single one fails, plug nothing in.**
Find the joint that fails and measure again. If you cannot find it, take a photo and ask.

3. Plug in the USB-C. **If anything gets hot or smells, unplug at once.** With the black probe on `GND`, measure `20` and `21`:
   about 3.3 V each. **If either goes above 3.6 V, unplug and go no further.**
4. Look at the “# …” line ([step 2 of the first-day guide](../../firmware-p4/README.md#paso-2-la-línea--), in Spanish). It must say
   `giroscopio: bien (BMI160)`. What to do about anything else it says:
   [step 13](../../firmware-p4/README.md#paso-13-el-giroscopio) (in Spanish).
5. In the app: “Movement” → “Gyroscope” → “How it is mounted” (in a Spanish app: “Movimiento” → “Giroscopio” → “Cómo está
   puesto”). It is a two-step wizard.

**Where to put it in the mask:**
- **Flat**, and **stuck to something rigid** that moves with your head. If it wobbles, the readings are false.
- **Away from the fans:** they vibrate.
- Stick it with the mask off, and repeat “How it is mounted” every time it changes place.

## 4. Power: a single plug

> **Not tested on a board.** It comes from Waveshare's schematic and from the firmware.

The mask ends up with a single plug in sight. It takes two steps, and step A already works on its own.

![The two power wires between the boards and the separate USB-C socket, with its two resistors](img/en/toma.svg)

**The rules, from step A on and for good:**

- **Only one USB at a time:** the one on the socket or the one on a board. Never two: that would join two supplies.
- **Red goes to `VSYS`.** Never to `3V3`: 5 V there damages the board. Not to `VBUS` either, which is the hole above.
- **The first time, with a 5 V, 3 A charger.** Not with the computer or the phone.
- **Solder, and measure for beeps, with everything unplugged.**

Before step A it is different: each board uses its own USB-C, because no 5 V wire joins them.

### Step A. Power from one board to the other

<!-- gen:entre -->
| Wire | On the main board | On the follower |
|---|---|---|
| red | **VSYS** (right, 2nd from the top) | **VSYS** (right, 2nd from the top) |
| black | **GND** (right, 3rd from the top) | **GND** (right, 3rd from the top) |
<!-- /gen -->

1. **Everything unplugged:** the USB-C cables and the charger of the fans. Use wire **of 22 to 24 AWG**: a thick one, of
   0.75 mm², does not fit the holes.
2. Solder the red one and the black one. You can tell this `GND` because it is the square one.
3. Check in good light that the solder does not join `VSYS` with the holes next to it, which are `VBUS` and `GND`.
4. Measure with the multimeter, with nothing plugged in:

| Between | It should read |
|---|---|
| `VSYS` of one board and `VSYS` of the other | beeps |
| `GND` of one board and `GND` of the other | beeps |
| `VSYS` and `GND` | no steady beep |
| `VSYS` and `3V3`, on each board | no steady beep |
| `VSYS` (red probe) and `VBUS` (black probe), on each board | no beep |

In all of them, if one of the two is `VSYS`, the red probe goes there. Where it says “no steady beep”, a short beep when you
touch is normal. Do not skip the last one: if the solder joins `VSYS` with `VBUS`, the board loses the part that protects its
USB-C, and everything seems to work.

**If just one of them is wrong, plug nothing in.** Find the bad joint and measure again. If you cannot find it, take a photo and
ask.

5. Plug the charger into the USB-C of the **main** board. Nothing in the follower. Both have to turn on. **If anything gets hot
   or smells, unplug it at once.**
6. Measure the volts on the follower: red probe on `VSYS` and black on the 8th `GND` hole on the right, which is far away, so
   the probe cannot join two holes. **Between 4.75 and 5.30 V.** If it does not read that, unplug it and ask. If it does, unplug
   it and go on.

**That is already a single plug:** the USB-C of the main board, which carries the power of both and the data too. The fans keep
their separate cable, which does not count as a second USB as long as its red wire does not touch the one of the boards. Do not
join them.

### Step B. The separate socket

<!-- gen:toma -->
| On the socket | Colour | On the main board |
|---|---|---|
| **5V** | red | **VSYS** (right, 2nd from the top), with the wire of step A |
| **GND** | black | **GND** (right, 3rd from the top), with the wire of step A |
| **D−** | white | **24** (left, 19th from the top) |
| **D+** | green | **25** (left, 20th from the top) |
| **CC1** | | nothing: a 5.1 kΩ resistor between this contact and the GND of the socket |
| **CC2** | | nothing: a 5.1 kΩ resistor between this contact and the GND of the socket |
<!-- /gen -->

- **Both resistors are needed.** Without them, a charger with a USB-C to USB-C cable gives no power. Some sockets already have
  them: you find out by measuring (point 1).
- **The wires.** The four wires of a USB data cable fit the holes. The usual colours are red for 5 V, black for `GND`, white for
  `D−` and green for `D+`, but they change from one cable to another: **check them one by one.** Red and black have to be 22 to
  24 AWG. It is often printed on the jacket: `24AWG/2C` are the two power ones. If they are thinner, use that cable only for the
  data.
- **The data goes only to the main board, to 24 and 25.** Those of the follower stay empty. And **not to the white `USB`
  connector,** even though it says the same (`D- D+`): those are different ones.

1. **The socket alone, not soldered to the boards and not plugged in.** Measure in ohms: from `CC1` to `GND`, about 5100; from
   `CC2` to `GND`, about 5100; and from `CC1` to `CC2`, about 10,000.
   - If it reads nothing, your socket does not have them: solder one on each CC, to `GND`, and measure again.
   - If the two CC read almost 0 between them, they are joined: each one needs its own resistor. Separate them and measure again; if
     you cannot separate them, use another socket.
2. Plug the charger into the socket, with a USB-C to USB-C cable. Between `5V` and `GND` there has to be **between 4.75 and
   5.30 V**, with no minus sign. Turn the plug over and measure again. Unplug it. **If it does not read that both ways round, do
   not solder it to the boards:** go over the two resistors and, if it goes on, ask.
3. **Everything unplugged:** the socket, the USB-C cables and the charger of the fans. Solder the four wires as the table says.
   The data ones, short and side by side. `VSYS` and `GND` already hold the wire of step A: if the new one does not fit, do not
   force it. Cut the one of step A and join the three there, with solder and tubing.
4. **The fans.** Remove their cut USB cable. The red wire that went to it now goes to the red of the socket, and the black one,
   to the black.
5. Measure again, with nothing plugged in:

| Between | It should read |
|---|---|
| `5V` of the socket and `VSYS` of each board | beeps |
| `GND` of the socket and `GND` of each board | beeps |
| `D−` and 24 of the main board | beeps |
| `D+` and 25 of the main board | beeps |
| `D−` and `D+` | no beep |
| `D−` or `D+`, with `5V`, with `GND` and with `3V3` | no beep |
| `5V` and each CC | no beep |
| `5V` and `GND` | no steady beep |
| `5V` and `3V3` of each board | no steady beep |
| `5V` (red probe) and `VBUS` of each board (black probe) | no beep |

In all of them, if one of the two is `5V`, the red probe goes there.

**If just one of them is wrong, plug nothing in.** Find the bad joint and measure again. If you cannot find it, take a photo and
ask.

**Insulate each joint of the socket on its own,** with tubing. `D−` and `D+` take 3.3 V: if one touches the 5 V, the board can be
damaged.

6. **The USB-C of both boards, empty.** Plug the charger into the socket. **If anything gets hot or smells, unplug it at once.**
   Repeat the measurement of point 6 of step A: if it does not read that, unplug it and ask.
7. Unplug the charger, plug the computer into the socket and open the panel with “Add by cable”. In the browser's list it is
   usually called “USB JTAG/serial debug unit”. If no board shows up, or the panel does not find it, unplug it and check that
   `D−` and `D+` are not swapped.

### How much current

- **Up to 1.8 A with both displays, and 2.1 A with the fans.** It is a sum, not measured: 2 × 0.9 = 1.8, and with the
  2 × 0.15 of the fans, 2.1. The [WiFi](../../firmware-p4/README.md#paso-12-sin-cable) (in Spanish) takes more, and that is not
  measured either.
- **A power bank or a charger that gives 5 V and 3 A from a single output,** with a cable that can take it.
- **A computer or a phone may fall short.** A wide USB 3 port gives 0.9 A. If the board restarts and says `bajón de tensión`
  (voltage drop), that is it: lower the brightness in the panel or use a hub with its own power supply.

### Installing the firmware once the boards are joined

Plug in **only the USB-C of the board you are updating**: it powers both. The follower cannot be updated through the socket. The
main board, from a computer, perhaps can, but it is not tested on a board: use its USB-C.

## 5. What is not soldered yet

- **The infrared LEDs**, until you have checked the camera: with the BerryBase, which has no filter, seeing its image is enough;
  with one that has a filter, first with the filter and then without it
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

With the cable and the jumper in place, the main board leads and the follower moves its eye in step with it. The two boards have
already been seen talking to each other. How to power up both, and what each one has to say (in Spanish):
[step 10 of the first-day guide](../../firmware-p4/README.md#paso-10-la-segunda-placa). If the “# …” line of the main board
does not say “otra placa:”, it runs an older firmware, and each board moves its eye on its own. You can solder the cable all
the same.

The camera part is written, but not tested on a board. If the “# …” line of yours does not say “cámara:”, it runs an older
firmware.

### Touching the eyes and photo mode

There is nothing to solder or plug in: the touch is in the display itself, through its ribbon. **Not tested on a board.** From
firmware 0.25.0 on, on either eye (left and right, seen from outside):

- **Slide one finger to the left:** the next expression, on both eyes. **To the right:** the previous one.
- **Leave your finger or your hand on it:** that eye closes, and opens when you let go.
- **A short tap with two fingers:** enters or leaves **photo mode**: eyes open, no blinking, looking straight ahead.

Each gesture is turned off on its own in the app, “Movement” tab → “Touching the eyes” (in Spanish: “Movimiento” → “Tocar los
ojos”). Photo mode also has its own button in “Eyes” (“Ojos”). The touch feels skin, not a plush paw. How to test it and what to do if something fails:
[step 14 of the first-day guide](../../firmware-p4/README.md#paso-14-tocar-los-ojos-y-el-modo-foto) (in Spanish). If the “# …”
line of yours does not say “táctil:”, it runs an older firmware.

Data through the separate socket, and the WiFi, are there from version 0.24.1 on. Data through the socket has been seen on a real
board with a computer (2026-12-30). With an earlier version, the socket gives power but no data.

With a VPN on the phone (Tailscale, for example), the app may not reach the mask over WiFi: turn it off, or leave Chameleon Eyes out
of it. In Tailscale: tap your photo → “App split tunneling” → exclude mode → tick Chameleon Eyes. Checked on a phone:
that way it connects with Tailscale on.

## Where the pins come from

From [Waveshare's schematic](https://files.waveshare.com/wiki/ESP32-P4-WIFI6/ESP32-P4-WIFI6.pdf) (header U10 and
connectors J1, J2 and P1), read on 2026-12-27. The drawings and tables are generated from
[`conexiones.json`](conexiones.json), which is compared with the firmware.
