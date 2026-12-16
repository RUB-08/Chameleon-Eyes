# Chameleon Eyes

[English](README.md) · **Español**

Ojos animados para máscaras y fursuits.

![Chameleon Eyes](branding/chameleon-eyes-logo-para-fondo-claro.png)

Diseña unos ojos que parpadean, miran a los lados y cambian de expresión, y llévalos a las
pantallas de tu máscara o fursuit. Gratis, sin cuenta y de código abierto.

## Empieza aquí

1. Abre **[chameleoneyes.com](https://chameleoneyes.com)** y mira la demo.
2. Entra en el **[editor](https://chameleoneyes.com/editor/)** y elige una plantilla (camaleón, gato, perro, humano…).
3. Cámbialo a tu gusto: forma y colores, tus propias imágenes (también GIF animados), dibujo
   píxel a píxel, expresiones, cuánto y cada cuánto miran y parpadean, y el tamaño y la forma
   de tu pantalla (redonda o rectangular).
4. Guárdalo con **Exportar .eyepack**: es el archivo que se carga en la máscara.

Todo se guarda en tu navegador o en tu móvil; no se sube nada a ningún servidor.

### En el móvil

- **Android:** [descarga la app](https://chameleoneyes.com/app/ojos.apk) (APK; Android te pide
  permitir instalar apps de fuera de la tienda). Funciona sin conexión.
- **iPhone y cualquier otro:** usa la web desde el navegador.
- **En español o en inglés:** sigue el idioma del navegador o del móvil; los botones ES | EN de arriba lo cambian.

### La máscara

El firmware para las placas (ESP32-S3 con dos pantallas redondas GC9A01 de 1,28", y más
adelante ESP32-P4) **todavía está en desarrollo**. Mientras tanto, el panel
**[Máscaras](https://chameleoneyes.com/editor/mascaras.html)** trae una máscara simulada para
probar tus `.eyepack`: subirlos, cambiar de expresión, de brillo y de comportamiento.

¿Ideas o fallos? Abre una *issue* en GitHub.

## Lo que viene

- **El prototipo de la máscara llega pronto:** las primeras pantallas de verdad (dos pantallas
  redondas de 1,28" con un ESP32-S3) mostrando tus ojos.
- Cambiar de ojos, expresión y brillo desde el móvil por WiFi, y desde la app por Bluetooth.
- Ojos que se mueven al girar la cabeza.
- Mandos y guantes para cambiar de expresión sin quitarte la máscara.
- Seguimiento de tus ojos: la máscara mira y parpadea contigo.
- Pantallas más grandes (ESP32-P4) con menú táctil.
- Más adelante: que los ojos miren a quien tienes delante (con una cámara) y que el brillo se
  ajuste solo a la luz.

## Código fuente

El código de cada versión está en su [release](../../releases) (`chameleon-eyes-<versión>-codigo.zip`),
con las instrucciones para compilarlo en su README.

## Créditos

Hecho por Rubén con la ayuda de Claude para escribir el código y la documentación.

## Licencia

El código de Chameleon Eyes es software libre: puedes usarlo, estudiarlo, cambiarlo y
compartirlo según la [GNU Affero General Public License, versión 3 o posterior](LICENSE)
(AGPL-3.0-or-later). Si ofreces una versión modificada como servicio en la red (por ejemplo,
una web con el editor), tienes que dar también su código fuente a quien la use.

El nombre «Chameleon Eyes» y el logo (carpeta `branding/`) no entran en esa licencia: si
publicas una versión modificada, ponle otro nombre y otro logo.

Las bibliotecas y tipografías de otros autores mantienen su propia licencia: ver
[THIRD_PARTY.md](THIRD_PARTY.md).
