# Chameleon Eyes

**English** · [Español](README.es.md)

Animated eyes for masks and fursuits.

![Chameleon Eyes](branding/chameleon-eyes-logo-para-fondo-claro.png)

Design eyes that blink, look around and change expression, and bring them to your mask or
fursuit's screens. Free, no account, and open source.

![Designing eyes in the editor: a template, new iris colours, a slit pupil and three expressions, live on a 3D head](branding/gifs/disenar-ojos-en.gif)

## Start here

1. Open **[chameleoneyes.com](https://chameleoneyes.com)** and check out the demo.
2. Go to the **[editor](https://chameleoneyes.com/editor/)** and pick a template (chameleon, cat, dog, human…).
3. Change it to your taste: shape and colors, your own images (animated GIFs too), pixel-by-pixel
   drawing, expressions, how much and how often they look around and blink, and your screen's size and
   shape (round or rectangular).
4. Save it with **Exportar .eyepack** (Export .eyepack): that's the file you load into the mask.

Everything is saved in your browser or on your phone; nothing is uploaded to any server.

### See them on your own mask

Give the editor a photo of your mask from the front and it turns it into a low-poly 3D head, right in your browser: the
photo never leaves your device. Take away what isn't the mask, wait a few minutes, choose how many triangles
and colours it has, and your eyes look out of it. The first time, it downloads the model that does it (485 MB). Photos from the sides are optional: they give the snout its
length. There are six ready-made heads too. (The one below is a 3D picture of our own, not a real mask.)

![From a picture of a hyena mask to a low-poly 3D head with live eyes that turns around](branding/gifs/foto-a-mascara-en.gif)

### On a phone

- **Android:** [download the app](https://chameleoneyes.com/app/chameleon-eyes.apk) (APK; Android will ask
  you to allow installing apps from outside the store). Works offline.
- **iPhone and anything else:** use the web app in your browser.
- **English or Spanish:** it follows your browser or phone language; the ES | EN buttons at the top change it
  (in the app's list of designs, «Theme and language»).

### The mask

The first firmware is out, for the **Seeed XIAO ESP32-S3 Sense with two round 1.28" GC9A01
screens**: it starts with the chameleon and the eyes blink and look around on their own. It is
installed from **[the browser](https://chameleoneyes.com/editor/instalar.html)** (Chrome or Edge on a
computer) or from the Android app, over the phone's cable (with the app it works on the big mask; on the XIAO, not tested). You put your own `.eyepack`s on it over the USB cable, from the
**[Masks](https://chameleoneyes.com/editor/mascaras.html)** panel, and they stay saved on the board.
From 0.22.0 the Android app can also drive it without the cable, over a WiFi network of the mask's own that
comes turned off (still to be tried on a board). The panel also includes a simulated mask to try them out
without a board: uploading them, switching expression, shine and behavior.

![The Masks panel: the gaze follows the pointer, the eyes get angry and blink](branding/gifs/manejar-la-mascara-en.gif)

**The big mask** has two Waveshare ESP32-P4-WIFI6 boards, each with a round 4" screen. Both screens, the cable between the
boards, the panel over USB and its own WiFi network (2026-12-29) have been seen on real boards. From 0.24.1 it can also run from
a single USB-C plug, for power and data: that, the cameras, the fans and the air sensor are not tested on a board. It has its [assembly guide](hardware/p4/README.md) and its [first-day guide](firmware-p4/README.md) (in Spanish).

**Eye tracking can already be tried without a mask:** in that panel, the *Tracking* tab makes the
simulated mask look and blink with a test eye or with your computer's or phone's camera (the image
never leaves your device). It is the same pupil detector the mask's camera runs. The firmware for
that camera is written (`tracker/`) and is installed from «Install on the board»; with the board
plugged in over USB, the *Tracking* tab shows what it sees and what it detects («Board over USB», in
Chrome or Edge on a computer). The eyes board already reads those cameras over their cable and is
driven from the panel over USB («Add by cable»), even with no screens attached. The camera board, the detector
with a real eye and the calibration have been seen on real boards; the cameras of the big mask, not yet.

**The remote is written too:** a generic ESP32-C3 (or a XIAO) with three buttons tells the mask
over ESP-NOW what you press (short, long or double press). It is installed from «Install on the
board» and paired from the *Remotes* tab of the panel. It hasn't been tested on a real board yet
either.

Ideas or bugs? Open an *issue* on GitHub.

## Build it yourself

Everything works without chameleoneyes.com: each [release](../../releases) has the firmware, the
Android app and the whole website.

**Hardware:** a Seeed XIAO ESP32-S3 (the plain one or the Sense: both have the 8 MB of PSRAM the
eyes need; the Sense adds the camera that eye tracking will use later) and two round 1.28" GC9A01
screens (240 × 240, SPI). Both screens are wired in parallel except CS:

| Screen | XIAO |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SCL / SCK | D8 |
| SDA / MOSI | D10 |
| DC | D2 |
| RST | D3 |
| CS | D0 left, D1 right |
| BL / BLK | D6 (only on 8-pin displays; for brightness) |

Left and right are as seen from the front, facing the mask, like in the editor: the left eye is
the display on your left when you look at the mask (in front of the wearer's right eye).

**Do both displays show the same thing?** The built-in eyes are one eye and its mirror image, so look at the red part of
the ring, with both displays the right way up: it has to be towards the nose on both. If it is on the same side, or
jumps from side to side, your displays may be ignoring their CS pin. The cure is moving one wire, the right display's
SCL, from D8 to D4, and using another firmware file: «Install on the board» offers it, and the guide explains [how to
tell if this is your case](hardware/README.md#if-both-displays-show-the-same-thing).

The **[build guide](hardware/README.md)** has the parts lists, step-by-step drawings, the schematic
and other boards that work with the same firmware. It also shows
[what comes next](hardware/README.md#the-whole-system): gyroscope and light sensor (no firmware
yet on the small masks; the big one already has the gyroscope, [not tested on a board](hardware/p4/README.md#the-gyroscope-bmi160)),
eye tracking and the remote.

**Install the firmware**, either way:

- With the **[Install on the board](https://chameleoneyes.com/editor/instalar.html)** page and a USB cable: in Chrome or Edge on
  a computer, or inside the Android app (0.24.2 or later; it works on the big mask, and is not tested on the XIAO). It installs the latest version;
  under “Which firmware” you can choose a `.bin` of your own or, on the computer, an earlier one.
- With esptool: download `chameleon-eyes-<version>-firmware-xiao_s3_gc9a01x2.bin` from the release (the one ending in
  `_sincs.bin` if you have moved the wire above) and run
  `pip install esptool` and `esptool.py --chip esp32s3 write_flash 0x0 chameleon-eyes-<version>-firmware-xiao_s3_gc9a01x2.bin`.
  This writes the whole image and erases the saved settings (paired remotes, calibration). To keep them, split
  the image (`head -c 36864 F.bin > a.bin && tail -c +65537 F.bin > b.bin`) and run
  `esptool.py --chip esp32s3 write_flash 0x0 a.bin 0x10000 b.bin`; the browser page already does this.

If the board doesn't show up, unplug it, hold down its **B** (BOOT) button and plug it back in.
Red and blue swapped, negative colors or noise? See the firmware README in the source code.

**Host the website yourself:** unzip `chameleon-eyes-<version>-web.zip` on any static web host (any
folder) or on your computer:

```sh
cd chameleon-eyes-web && python3 -m http.server 8000   # → http://localhost:8000
```

It brings the editor, the Masks panel, the simulator, the install page (with the firmware and its
earlier versions next to it) and the Android app. Installing from the browser needs `https://` or `localhost`.

## What's next

- **Testing the mask prototype** with the real screens and tuning it (speed, colors).
- Change eyes, expression and brightness from the app without a cable. Over the mask's own WiFi it
  works on the big mask; on the XIAO, what's left is testing it. Over Bluetooth comes later.
- Eyes that move when you turn your head. Written for the big mask (gyroscope), not tested on a board; the small masks, later.
- Remotes and gloves to change expression without taking the mask off. The remote's firmware is
  written (`remote/`); what's left is testing it.
- Eye tracking: the mask looks and blinks with you. The detector already works in the panel
  (*Tracking* tab) and the camera firmware is written; what's left is testing it in the mask.
- Finishing the big mask (ESP32-P4): testing on the boards what is written but not seen yet (touch gestures and photo mode,
  gyroscope, cameras, fans, air sensor), and the remotes. Later, a menu on the touch screen.
- Later on: eyes that look at whoever is in front of you (with a camera) and brightness that
  adapts to the light on its own.

## Source code

The code of each version is in its [release](../../releases) (`chameleon-eyes-<version>-codigo.zip`),
with build instructions in its README.

## Credits

Made by Rubén, with help from Claude writing the code and documentation.

## License

Chameleon Eyes' code is free software: you can use it, study it, change it and
share it under the [GNU Affero General Public License, version 3 or later](LICENSE)
(AGPL-3.0-or-later). If you offer a modified version as a network service (for example,
a web with the editor), you must also give its source code to anyone who uses it.

The name «Chameleon Eyes» and the logo (`branding/` folder) are not covered by that license: if
you publish a modified version, give it another name and another logo.

Libraries and typefaces by other authors keep their own license: see
[THIRD_PARTY.md](THIRD_PARTY.md).