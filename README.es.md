# Chameleon Eyes

[English](README.md) · **Español**

Ojos animados para máscaras y fursuits.

![Chameleon Eyes](branding/chameleon-eyes-logo-para-fondo-claro.png)

Diseña unos ojos que parpadean, miran a los lados y cambian de expresión, y llévalos a las
pantallas de tu máscara o fursuit. Gratis, sin cuenta y de código abierto.

![Diseñar los ojos en el editor: una plantilla, otros colores para el iris, la pupila de rendija y tres expresiones, en vivo sobre una cabeza en 3D](branding/gifs/disenar-ojos-es.gif)

## Empieza aquí

1. Abre **[chameleoneyes.com](https://chameleoneyes.com)** y mira la demo.
2. Entra en el **[editor](https://chameleoneyes.com/editor/)** y elige una plantilla (camaleón, gato, perro, humano…).
3. Cámbialo a tu gusto: forma y colores, tus propias imágenes (también GIF animados), dibujo
   píxel a píxel, expresiones, cuánto y cada cuánto miran y parpadean, y el tamaño y la forma
   de tu pantalla (redonda o rectangular).
4. Guárdalo con **Exportar .eyepack**: es el archivo que se carga en la máscara.

Todo se guarda en tu navegador o en tu móvil; no se sube nada a ningún servidor.

### Míralos en tu propia máscara

Dale al editor una foto de tu máscara de frente y la convierte en una cabeza 3D low-poly, en tu propio navegador: la foto
no sale de tu dispositivo. Quita lo que no sea la máscara, espera unos minutos, elige cuántos triángulos y colores
tiene, y tus ojos ya miran desde ella. La primera vez descarga el modelo que lo hace (485 MB). Las fotos de los lados son
opcionales: le dan su largo al hocico. También hay seis cabezas ya hechas. (La de aquí abajo es una imagen en 3D nuestra, no una
máscara de verdad.)

![De la imagen de una máscara de hiena a una cabeza 3D low-poly con los ojos vivos, que gira](branding/gifs/foto-a-mascara-es.gif)

### En el móvil

- **Android:** [descarga la app](https://chameleoneyes.com/app/chameleon-eyes.apk) (APK; Android te pide
  permitir instalar apps de fuera de la tienda). Funciona sin conexión.
- **iPhone y cualquier otro:** usa la web desde el navegador.
- **En español o en inglés:** sigue el idioma del navegador o del móvil; los botones ES | EN de arriba lo cambian
  (en la lista de diseños de la app, «Aspecto e idioma»).

### La máscara

Ya está el primer firmware, para la **Seeed XIAO ESP32-S3 Sense con dos pantallas redondas GC9A01
de 1,28"**: arranca con el camaleón y los ojos parpadean y miran solos. Se instala desde
**[el navegador](https://chameleoneyes.com/editor/instalar.html)** (Chrome o Edge en un ordenador) o desde la app de
Android, con el cable del móvil (con la app funciona en la máscara grande; en la XIAO, sin probar).
Tus `.eyepack` se le ponen por el cable USB, desde el panel
**[Máscaras](https://chameleoneyes.com/editor/mascaras.html)**, y se quedan guardados en la placa.
Desde la 0.22.0 la app de Android la maneja también sin cable, por una red WiFi de la propia máscara que
viene apagada (falta probarlo en una placa). El panel trae también una máscara simulada para probarlos sin
placa: subirlos, cambiar de expresión, de brillo y de comportamiento.

![El panel Máscaras: la mirada sigue al puntero, y los ojos se enfadan y parpadean](branding/gifs/manejar-la-mascara-es.gif)

**La máscara grande** lleva dos Waveshare ESP32-P4-WIFI6, cada una con una pantalla redonda de 4". Las dos pantallas, el cable
entre las placas, el panel por USB y su red WiFi (29-12-2026) ya se han visto en placas de verdad. Desde la 0.24.1 puede ir
además con un solo enchufe USB-C, para la corriente y los datos: eso, las cámaras, los ventiladores y el sensor de aire están
sin probar en una placa. Tiene su [guía de montaje](hardware/p4/README.es.md) y su
[guía del primer día](firmware-p4/README.md).

**El seguimiento de ojos ya se puede probar sin máscara:** en ese panel, la pestaña *Seguimiento*
hace que la máscara simulada mire y parpadee con un ojo de prueba o con la cámara de tu ordenador o
tu móvil (la imagen no sale de tu equipo). Es el mismo detector de pupila que lleva la cámara de
la máscara. El firmware de esa cámara ya está escrito (`tracker/`) y se instala desde «Instalar en
la placa»; con ella enchufada por USB, la pestaña *Seguimiento* enseña lo que ve y lo que detecta
(«Placa por USB», en Chrome o Edge de un ordenador). La placa de los ojos ya lee esas cámaras por
su cable y se maneja desde el panel por USB («Añadir por cable»), aunque no tenga las pantallas
puestas. La placa de la cámara, el detector con un ojo de verdad y la calibración ya se han visto en placas de
verdad; las cámaras de la máscara grande, todavía no.

**El mando también está escrito:** una ESP32-C3 cualquiera (o una XIAO) con tres botones le dice a
la máscara por ESP-NOW lo que pulsas (pulsación corta, larga o doble). Se instala desde «Instalar
en la placa» y se empareja desde la pestaña *Mandos* del panel. Tampoco está probado todavía en
una placa de verdad.

¿Ideas o fallos? Abre una *issue* en GitHub.

## Móntalo tú

Todo funciona sin chameleoneyes.com: cada [versión](../../releases) trae el firmware, la app de
Android y la web entera.

**Hardware:** una Seeed XIAO ESP32-S3 (la normal o la Sense: las dos llevan los 8 MB de PSRAM que
necesitan los ojos; la Sense añade la cámara que usará más adelante el seguimiento de los ojos) y dos
pantallas redondas GC9A01 de 1,28" (240 × 240, SPI). Las dos pantallas van en paralelo
salvo el CS:

| Pantalla | XIAO |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SCL / SCK | D8 |
| SDA / MOSI | D10 |
| DC | D2 |
| RST | D3 |
| CS | D0 la izquierda, D1 la derecha |
| BL / BLK | D6 (solo en pantallas de 8 pines; para el brillo) |

Izquierda y derecha son vistas desde fuera, mirando a la máscara, como en el editor: el ojo
izquierdo es la pantalla que ves a tu izquierda (delante del ojo derecho de quien la lleva).

**¿Las dos pantallas enseñan lo mismo?** Con los ojos de serie, que son el mismo en espejo, y ninguna pantalla del
revés, míralo en el rojo del anillo: tiene que quedar hacia la nariz en las dos. Si queda al mismo lado, o salta de un
lado a otro, puede que tus pantallas no hagan caso a su CS. Se arregla moviendo un cable, el SCL de la derecha, de D8 a
D4, y con otro archivo de firmware: «Instalar en la placa» lo ofrece, y la guía explica [cómo saber si es tu
caso](hardware/README.es.md#si-las-dos-pantallas-enseñan-lo-mismo).

La **[guía de montaje](hardware/README.es.md)** tiene las listas de piezas, los dibujos paso a paso, el
esquema eléctrico y otras placas que valen con el mismo firmware. También enseña
[lo que viene después](hardware/README.es.md#el-sistema-entero): giroscopio y sensor de luz (todavía
sin firmware en las máscaras pequeñas; la grande ya tiene el giroscopio, [sin probar en una placa](hardware/p4/README.es.md#el-giroscopio-bmi160)),
seguimiento de ojos y mando.

**Instalar el firmware**, de una de estas dos formas:

- Con la página **[Instalar en la placa](https://chameleoneyes.com/editor/instalar.html)** y un cable USB: en Chrome o Edge en
  un ordenador, o dentro de la app de Android (0.24.2 o posterior; funciona en la máscara grande, y en la XIAO está sin probar). Instala la última
  versión; en «Qué firmware» puedes elegir un `.bin` tuyo o, en el ordenador, una anterior.
- Con esptool: descarga `chameleon-eyes-<versión>-firmware-xiao_s3_gc9a01x2.bin` de la versión (el que acaba en
  `_sincs.bin`, si has movido el cable de arriba) y ejecuta
  `pip install esptool` y `esptool.py --chip esp32s3 write_flash 0x0 chameleon-eyes-<versión>-firmware-xiao_s3_gc9a01x2.bin`.
  Escribe la imagen entera y borra los ajustes guardados (mandos emparejados, calibración). Para conservarlos,
  parte la imagen (`head -c 36864 F.bin > a.bin && tail -c +65537 F.bin > b.bin`) y ejecuta
  `esptool.py --chip esp32s3 write_flash 0x0 a.bin 0x10000 b.bin`; la página del navegador ya lo hace sola.

Si la placa no aparece, desenchúfala, mantén pulsado su botón **B** (BOOT) y vuelve a enchufarla.
¿Rojo y azul cambiados, colores en negativo o ruido? Mira el README del firmware en el código.

**Alojar la web tú:** descomprime `chameleon-eyes-<versión>-web.zip` en cualquier servidor web
estático (en cualquier carpeta) o en tu ordenador:

```sh
cd chameleon-eyes-web && python3 -m http.server 8000   # → http://localhost:8000
```

Trae el editor, el panel Máscaras, el simulador, la página de instalar (con el firmware y sus
versiones anteriores al lado) y la app de Android. Instalar desde el navegador necesita `https://` o `localhost`.

## Lo que viene

- **Probar el prototipo de la máscara** con las pantallas de verdad y ajustarlo (velocidad, colores).
- Cambiar de ojos, expresión y brillo desde la app sin cable. Por la WiFi de la propia máscara funciona en
  la máscara grande; en la XIAO falta probarlo. Por Bluetooth, más adelante.
- Ojos que se mueven al girar la cabeza. Escrito para la máscara grande (giroscopio), sin probar en una placa; las pequeñas, más adelante.
- Mandos y guantes para cambiar de expresión sin quitarte la máscara. El firmware del mando está
  escrito (`remote/`); falta probarlo.
- Seguimiento de tus ojos: la máscara mira y parpadea contigo. El detector ya funciona en el
  panel (pestaña *Seguimiento*) y el firmware de la cámara está escrito; falta probarlo en la
  máscara.
- Acabar la máscara grande (ESP32-P4): probar en las placas lo que está escrito y aún no se ha visto (gestos táctiles y modo foto,
  giroscopio, cámaras, ventiladores y sensor de aire), y los mandos. Más adelante, un menú en la pantalla táctil.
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
