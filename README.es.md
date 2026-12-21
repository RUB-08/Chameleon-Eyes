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

- **Android:** [descarga la app](https://chameleoneyes.com/app/chameleon-eyes.apk) (APK; Android te pide
  permitir instalar apps de fuera de la tienda). Funciona sin conexión.
- **iPhone y cualquier otro:** usa la web desde el navegador.
- **En español o en inglés:** sigue el idioma del navegador o del móvil; los botones ES | EN de arriba lo cambian.

### La máscara

Ya está el primer firmware, para la **Seeed XIAO ESP32-S3 Sense con dos pantallas redondas GC9A01
de 1,28"**: arranca con el camaleón y los ojos parpadean y miran solos. Se instala desde
**[el navegador](https://chameleoneyes.com/editor/instalar.html)** (Chrome o Edge en un ordenador).
Todavía sin WiFi ni paquetes propios: es lo siguiente. Mientras tanto, el panel
**[Máscaras](https://chameleoneyes.com/editor/mascaras.html)** trae una máscara simulada para
probar tus `.eyepack`: subirlos, cambiar de expresión, de brillo y de comportamiento.

**El seguimiento de ojos ya se puede probar sin máscara:** en ese panel, la pestaña *Seguimiento*
hace que la máscara simulada mire y parpadee con un ojo de prueba o con la cámara de tu ordenador o
tu móvil (la imagen no sale de tu equipo). Es el mismo detector de pupila que lleva la cámara de
la máscara. El firmware de esa cámara ya está escrito (`tracker/`) y se instala desde «Instalar en
la placa»; con ella enchufada por USB, la pestaña *Seguimiento* enseña lo que ve y lo que detecta
(«Placa por USB», en Chrome o Edge de un ordenador). La placa de los ojos ya lee esas cámaras por
su cable y se maneja desde el panel por USB («Añadir por USB»), aunque no tenga las pantallas
puestas. Todavía no está probado en una placa de verdad.

**El mando también está escrito:** una ESP32-C3 cualquiera (o una XIAO) con tres botones le dice a
la máscara por ESP-NOW lo que pulsas (pulsación corta, larga o doble). Se instala desde «Instalar
en la placa» y se empareja desde la pestaña *Botones* del panel. Tampoco está probado todavía en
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

La **[guía de montaje](hardware/README.es.md)** tiene las listas de piezas, los dibujos paso a paso, el
esquema eléctrico y otras placas que valen con el mismo firmware. También enseña
[lo que viene después](hardware/README.es.md#el-sistema-entero): giroscopio y sensor de luz (todavía
sin firmware), seguimiento de ojos y mando.

**Instalar el firmware**, de una de estas dos formas:

- Desde el navegador: **[Instalar en la placa](https://chameleoneyes.com/editor/instalar.html)** (Chrome o
  Edge en un ordenador, cable USB).
- Con esptool: descarga `chameleon-eyes-<versión>-firmware-xiao_s3_gc9a01x2.bin` de la versión y ejecuta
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

Trae el editor, el panel Máscaras, el simulador, la página de instalar (con el firmware al lado) y
la app de Android. Instalar desde el navegador necesita `https://` o `localhost`.

## Lo que viene

- **Probar el prototipo de la máscara** con las pantallas de verdad y ajustarlo (velocidad, colores).
- Cambiar de ojos, expresión y brillo desde el móvil por WiFi, y desde la app por Bluetooth.
- Ojos que se mueven al girar la cabeza.
- Mandos y guantes para cambiar de expresión sin quitarte la máscara. El firmware del mando está
  escrito (`remote/`); falta probarlo.
- Seguimiento de tus ojos: la máscara mira y parpadea contigo. El detector ya funciona en el
  panel (pestaña *Seguimiento*) y el firmware de la cámara está escrito; falta probarlo en la
  máscara.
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
