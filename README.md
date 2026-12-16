# Chameleon Eyes

**English** · [Español](README.es.md)

Animated eyes for masks and fursuits.

![Chameleon Eyes](branding/chameleon-eyes-logo-para-fondo-claro.png)

Design eyes that blink, look around and change expression, and bring them to your mask or
fursuit's screens. Free, no account, and open source.

## Start here

1. Open **[chameleoneyes.com](https://chameleoneyes.com)** and check out the demo.
2. Go to the **[editor](https://chameleoneyes.com/editor/)** and pick a template (chameleon, cat, dog, human…).
3. Change it to your taste: shape and colors, your own images (animated GIFs too), pixel-by-pixel
   drawing, expressions, how much and how often they look around and blink, and your screen's size and
   shape (round or rectangular).
4. Save it with **Exportar .eyepack** (Export .eyepack): that's the file you load into the mask.

The interface is in Spanish for now.

Everything is saved in your browser or on your phone; nothing is uploaded to any server.

### On a phone

- **Android:** [download the app](https://chameleoneyes.com/app/ojos.apk) (APK; Android will ask
  you to allow installing apps from outside the store). Works offline.
- **iPhone and anything else:** use the web app in your browser.
- **English or Spanish:** it follows your browser or phone language; the ES | EN buttons at the top change it.

### The mask

The firmware for the boards (ESP32-S3 with two round 1.28" GC9A01 displays, and later
ESP32-P4) **is still in development**. In the meantime, the
**[Máscaras](https://chameleoneyes.com/editor/mascaras.html)** (Masks) panel includes a simulated mask to
try out your `.eyepack`s: uploading them, switching expression, shine and behavior.

Ideas or bugs? Open an *issue* on GitHub.

## What's next

- **The mask prototype is coming soon:** the first real screens (two round 1.28" displays with
  an ESP32-S3) showing your eyes.
- Change eyes, expression and brightness from your phone over WiFi, and from the app over
  Bluetooth.
- Eyes that move when you turn your head.
- Remotes and gloves to change expression without taking the mask off.
- Eye tracking: the mask looks and blinks with you.
- Bigger screens (ESP32-P4) with a touch menu.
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