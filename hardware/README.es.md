# Guía de montaje: cómo conectar los ojos

[English](README.md)

Cómo conectar una placa y dos pantallas redondas para que una máscara tenga Chameleon Eyes: qué
comprar, dónde va cada cable y para qué sirve cada uno. Primero van los dibujos sencillos y después
los técnicos.

> **Aún sin probar en una placa real.** El firmware compila y su lógica se prueba en un ordenador,
> pero todavía nadie ha encendido una placa con él. Lee cada dibujo como «esto es lo que espera el
> firmware», no como «esto se sabe que funciona». Este aviso se irá quitando, combinación por
> combinación, según se vayan probando.

## Qué vas a montar

Una placa pequeña mueve los ojos y cada pantalla redonda enseña un ojo. Las dos pantallas comparten
todos los cables menos uno, así que el trabajo entero son nueve pines en la placa y ocho en cada
pantalla.

Izquierda y derecha son siempre vistas desde fuera, mirando a la máscara de frente, igual que en la
vista previa del editor. El ojo izquierdo es la pantalla que ves a tu izquierda cuando miras la
máscara; queda delante del ojo derecho de quien la lleva.

En el móvil los dibujos se ven pequeños: toca uno para abrirlo en grande. La tabla que hay junto a
cada dibujo dice lo mismo con texto.

## Elige tu combinación

| | Placa | Pantallas | Estado |
|---|---|---|---|
| **A** | Seeed Studio XIAO ESP32-S3 (normal o Sense) | 2 × GC9A01, redonda, 1,28", 240 × 240 | El firmware de hoy está hecho para ella. Todavía sin probar en una placa. |
| **B** | Otra placa ESP32-S3 con 8 MB de PSRAM, por ejemplo ESP32-S3-DevKitC-1 N16R8 | 2 × GC9A01, redonda, 1,28", 240 × 240 | El mismo archivo de firmware que A, cableada por número de GPIO. Todavía sin probar en una placa. |
| **C** | Seeed Studio XIAO ESP32-C3, pequeña y barata | 2 × GC9A01, redonda, 1,28", 240 × 240 | Más adelante. Aún no hay firmware. |
| **D** | ESP32-P4-WIFI6 | 2 × ST77916, redonda, 1,85" | Más adelante. Aún no hay firmware. |
| **E** | 2 × ESP32-P4-WIFI6-Touch-LCD-4C | Incluida en cada placa | Más adelante. Aún no hay firmware. |

Abre la que tengas:

<details>
<summary><b>A. XIAO ESP32-S3 + 2 × GC9A01 de 1,28"</b> (la recomendada para empezar)</summary>

> **Aún sin probar en una placa real.** Es la combinación para la que se escribió el firmware y la
> primera que se va a probar.

### A1. Qué comprar

| Pieza | Cuántas | Notas |
|---|---|---|
| Seeed Studio XIAO ESP32-S3, normal o Sense | 1 | Las dos tienen los 8 MB de PSRAM que necesitan los ojos. La Sense añade una cámara y un micrófono que el firmware todavía no usa. Las otras XIAO (C3, C6, RP2040, SAMD21) llevan otro chip y el firmware de hoy no funciona en ellas. La C3 está prevista: mira la combinación C. |
| Pantalla redonda GC9A01 de 1,28", 240 × 240, SPI | 2 | Tiene que tener pin **CS**. Con pin **BLK** (o BL) el firmware puede bajar el brillo; sin él, la luz suele quedarse siempre al máximo. Si su tira de pines viene suelta en la bolsa, hay que soldarla. |
| Cable USB-C que lleve datos | 1 | Con los cables que solo cargan no se puede instalar el firmware. |

El cable, las herramientas y la alimentación están más abajo, en [Piezas para todo lo demás](#piezas-para-todo-lo-demás).

### A2. Todo de un vistazo

![Esquema sencillo de la XIAO ESP32-S3 con las dos pantallas GC9A01](img/es/a-general.svg)

<!-- gen:cables-a -->
| Pin de la placa | Pin de la pantalla | A qué pantalla | Cable en los dibujos |
|---|---|---|---|
| **3V3** | **VCC** | las dos | rojo |
| **GND** | **GND** | las dos | negro |
| **D8** (GPIO7) | **SCL** | las dos | amarillo |
| **D10** (GPIO9) | **SDA** | las dos | azul |
| **D2** (GPIO3) | **DC** | las dos | verde |
| **D3** (GPIO4) | **RES** | las dos | morado |
| **D0** (GPIO1) | **CS** | la izquierda | naranja |
| **D1** (GPIO2) | **CS** | la derecha | marrón |
| **D6** (GPIO43) | **BLK** | las dos | gris |
<!-- /gen -->

Antes de empezar:

- El dibujo enseña qué pin va con qué pin, no cómo quedan las piezas dentro de la máscara.
- El orden de los pines cambia de un módulo de pantalla a otro. Guíate por el nombre escrito junto a
  cada pin, nunca por su posición. Algunos módulos ponen SCK o CLK en vez de SCL, MOSI o DIN en vez
  de SDA, RST en vez de RES y BL en vez de BLK: son los mismos pines.
- La XIAO está dibujada desde arriba con el conector USB-C arriba, igual que en el patillaje de Seeed.
- Los colores de los cables son solo una sugerencia, pero usar un color por señal ayuda a ver los fallos.

### A3. Paso a paso

#### Antes de cablear

1. Instala el firmware con la placa sola, sin nada conectado. Las dos maneras (desde el navegador o
   con esptool) están en [Móntalo tú](../README.es.md#móntalo-tú). Hacerlo primero te confirma que
   la placa y el cable USB están bien.
2. Desenchufa el cable USB. Haz todo el cableado con la placa sin alimentar.

#### Paso 1 de 5: alimentación

![Paso 1: 3V3 a VCC y GND a GND en las dos pantallas](img/es/a-paso-1.svg)

Usa el pin **3V3**, no el de 5V: no todos los módulos de pantalla aceptan 5 V.

#### Paso 2 de 5: datos

![Paso 2: D8 a SCL y D10 a SDA en las dos pantallas](img/es/a-paso-2.svg)

Los nombres SCL y SDA parecen de I²C, pero esto es SPI: SCL es el reloj y SDA son los datos.

#### Paso 3 de 5: control

![Paso 3: D2 a DC y D3 a RES en las dos pantallas](img/es/a-paso-3.svg)

#### Paso 4 de 5: CS, uno para cada pantalla

![Paso 4: D0 al CS de la pantalla izquierda y D1 al CS de la pantalla derecha](img/es/a-paso-4.svg)

Estos dos cables deciden cuál es cada pantalla: la que va a D0 es el ojo izquierdo, la pantalla que
queda a tu izquierda cuando miras la máscara de frente, desde fuera.

#### Paso 5 de 5: luz

![Paso 5: D6 a BLK en las dos pantallas](img/es/a-paso-5.svg)

En casi todos estos módulos BLK es solo la entrada de un transistor pequeño que enciende la luz,
así que un pin de la placa puede mandar en las dos pantallas. Hay dos casos distintos:

- Tus módulos no tienen pin BLK: sáltate este paso. Su luz está siempre encendida.
- El vendedor dice que ese pin (muchas veces lo llaman LED) alimenta la luz directamente: no lo
  conectes a D6, porque un pin de la placa no puede dar tanta corriente. Conéctalo como diga el
  vendedor, normalmente a 3V3. La luz se queda al máximo y el ajuste de brillo no hace nada.

#### Primer encendido

1. Repasa cada cable una vez más, por su nombre. Con un polímetro, comprueba que 3V3 y GND no están unidos.
2. Enchufa el cable USB. En un par de segundos las dos pantallas deberían encenderse con los ojos
   del camaleón, que parpadean y miran a los lados ellos solos.
3. Antes de fijar las pantallas en la máscara, gira cada una hasta que su ojo quede derecho. Desde
   la app todavía no se puede girar la imagen.
4. Mira las pantallas de frente y compáralas con la vista previa del editor: el ojo que allí está
   a la izquierda tiene que ser la pantalla que queda a tu izquierda. Si están al revés,
   intercambia los dos cables de CS (D0 y D1).

Si no se ve así, mira [Si algo no funciona](#si-algo-no-funciona).

### A4. Esquema técnico

![Esquema eléctrico de la XIAO ESP32-S3 con las dos pantallas GC9A01](img/es/a-esquema.svg)

- El pin 3V3 es la salida del regulador de la XIAO (hasta 700 mA, según Seeed).
- Pines que quedan libres para lo que viene: D4 y D5 (I²C, giroscopio), D7 (UART, placa de
  seguimiento de ojos) y D9.
- En la Sense, la ranura de la tarjeta SD usa las mismas líneas de reloj y datos (GPIO7 y GPIO9).
  Déjala vacía por ahora.
- El GPIO3 (DC) es un pin de arranque del ESP32-S3. La entrada de una pantalla no lo fuerza, así que
  no debería afectar al arranque; tenlo en cuenta si conectas algo más a esa línea.

</details>

<details>
<summary><b>B. Otra placa ESP32-S3 con 8 MB de PSRAM + 2 × GC9A01 de 1,28"</b> (ejemplo: ESP32-S3-DevKitC-1 N16R8)</summary>

> **Aún sin probar en una placa real.** El chip y la memoria son los mismos que en A, así que se
> espera que el mismo archivo de firmware funcione si las pantallas van a los mismos números de
> GPIO. Nadie lo ha probado.

### B1. Qué comprar

| Pieza | Cuántas | Notas |
|---|---|---|
| Placa ESP32-S3 cuyo módulo sea un **N8R8** o un **N16R8** (8 MB de PSRAM octal y 8 o 16 MB de flash) | 1 | Ejemplo: Espressif ESP32-S3-DevKitC-1 con el módulo N16R8. Tiene que sacar los GPIO 1, 2, 3, 4, 7, 9 y 43 y tener el puerto USB propio del chip. Las copias de esta placa de otros fabricantes pueden llevar los pines en otro sitio: guíate por el número de GPIO impreso en la tuya. |
| Pantalla redonda GC9A01 de 1,28", 240 × 240, SPI | 2 | Como en A: tiene que tener pin **CS**. |
| Cable USB que lleve datos | 1 | Para el puerto marcado **USB**. |

Con este archivo de firmware no valen: las placas sin PSRAM (N8, N16), las de 2 MB de PSRAM (N8R2,
N4R2), la N32R8V y la N32R16V (su flash es de otro tipo) ni los chips que no son un ESP32-S3
(ESP32, S2, C3, C6). La N16R16V está sin mirar.

### B2. Todo de un vistazo

![Esquema sencillo de la ESP32-S3-DevKitC-1 con las dos pantallas GC9A01](img/es/b-general.svg)

<!-- gen:cables-b -->
| Pin de la placa | Pin de la pantalla | A qué pantalla | Cable en los dibujos |
|---|---|---|---|
| **3V3** (J1, pin 1) | **VCC** | las dos | rojo |
| **G** (GND; J3, pin 1) | **GND** | las dos | negro |
| **GPIO7** (J1, pin 7) | **SCL** | las dos | amarillo |
| **GPIO9** (J1, pin 15) | **SDA** | las dos | azul |
| **GPIO3** (J1, pin 13) | **DC** | las dos | verde |
| **GPIO4** (J1, pin 4) | **RES** | las dos | morado |
| **GPIO1** (J3, pin 4) | **CS** | la izquierda | naranja |
| **GPIO2** (J3, pin 5) | **CS** | la derecha | marrón |
| **TX** (GPIO43; J3, pin 2) | **BLK** | las dos | gris |
<!-- /gen -->

Antes de empezar:

- La placa está dibujada desde arriba con la antena arriba, igual que en el patillaje de Espressif.
  Sus pines llevan escrito el número de GPIO.
- Tiene dos puertos USB. Usa el marcado **USB** (borde naranja en el dibujo) para instalar desde el
  navegador y para leer el registro. El puerto **UART** también alimenta la placa y sirve con
  esptool, pero el instalador del navegador no lo ofrece.
- El GPIO43 es también la línea TX que va al chip USB-UART de la placa. Compartirla con la luz no
  hace daño.
- Todo lo dicho en A sobre las pantallas vale también aquí: los nombres de los pines, su orden y el pin BLK.

### B3. Paso a paso

#### Antes de cablear

1. Instala el firmware con la placa sola, por el puerto marcado **USB**. Es el mismo archivo que
   para la XIAO; mira [Móntalo tú](../README.es.md#móntalo-tú).
2. Desenchufa el cable USB. Haz todo el cableado con la placa sin alimentar.

#### Paso 1 de 5: alimentación

![Paso 1: 3V3 a VCC y G a GND en las dos pantallas](img/es/b-paso-1.svg)

Usa un pin **3V3**, no el de 5V: no todos los módulos de pantalla aceptan 5 V.

#### Paso 2 de 5: datos

![Paso 2: GPIO7 a SCL y GPIO9 a SDA en las dos pantallas](img/es/b-paso-2.svg)

#### Paso 3 de 5: control

![Paso 3: GPIO3 a DC y GPIO4 a RES en las dos pantallas](img/es/b-paso-3.svg)

#### Paso 4 de 5: CS, uno para cada pantalla

![Paso 4: GPIO1 al CS de la pantalla izquierda y GPIO2 al CS de la pantalla derecha](img/es/b-paso-4.svg)

#### Paso 5 de 5: luz

![Paso 5: TX (GPIO43) a BLK en las dos pantallas](img/es/b-paso-5.svg)

#### Primer encendido

1. Repasa cada cable una vez más, por su nombre. Con un polímetro, comprueba que 3V3 y G no están unidos.
2. Enchufa el cable USB. En un par de segundos las dos pantallas deberían encenderse con los ojos
   del camaleón, que parpadean y miran a los lados ellos solos.
3. Antes de fijar las pantallas en la máscara, gira cada una hasta que su ojo quede derecho.
4. Mira las pantallas de frente y compáralas con la vista previa del editor: el ojo que allí está
   a la izquierda tiene que ser la pantalla que queda a tu izquierda. Si están al revés,
   intercambia los dos cables de CS (GPIO1 y GPIO2).

### B4. Esquema técnico

![Esquema eléctrico de la ESP32-S3-DevKitC-1 con las dos pantallas GC9A01](img/es/b-esquema.svg)

- J1 y J3 son las dos tiras de pines, numeradas desde el lado de la antena, como en la documentación de Espressif.
- El LED RGB de la placa no se usa.

</details>

<details>
<summary><b>C. XIAO ESP32-C3 + 2 × GC9A01 de 1,28"</b> (más adelante)</summary>

> **Aún no hay firmware.** El firmware de hoy no arranca en un ESP32-C3: necesita los 8 MB de PSRAM
> de las placas de A y B, y un C3 no tiene. Está prevista una versión para el C3. Los dibujos
> enseñan dónde se espera que vayan los cables; los pines y las piezas pueden cambiar antes de que
> funcione.

| Pieza | Cuántas | Notas |
|---|---|---|
| Seeed Studio XIAO ESP32-C3 | 1 | Más barata que la XIAO ESP32-S3, con un chip más lento y mucha menos memoria. Otras placas ESP32-C3, como la SuperMini, llevan los pines en otro sitio: para ellas todavía no hay dibujo. |
| Pantalla redonda GC9A01 de 1,28", 240 × 240, SPI | 2 | Las mismas pantallas que en A y B. |

![Cableado previsto de la XIAO ESP32-C3 con las dos pantallas GC9A01](img/es/c-general.svg)

<!-- gen:cables-c -->
| Pin de la placa | Pin de la pantalla | A qué pantalla | Cable en los dibujos |
|---|---|---|---|
| **3V3** | **VCC** | las dos | rojo |
| **GND** | **GND** | las dos | negro |
| **D8** (GPIO8) | **SCL** | las dos | amarillo |
| **D10** (GPIO10) | **SDA** | las dos | azul |
| **D2** (GPIO4) | **DC** | las dos | verde |
| **D3** (GPIO5) | **RES** | las dos | morado |
| **D0** (GPIO2) | **CS** | la izquierda | naranja |
| **D1** (GPIO3) | **CS** | la derecha | marrón |
| **D6** (GPIO21) | **BLK** | las dos | gris |
<!-- /gen -->

![Esquema eléctrico previsto de la XIAO ESP32-C3 con las dos pantallas GC9A01](img/es/c-esquema.svg)

- La XIAO ESP32-C3 tiene la misma forma y los mismos rótulos que la XIAO ESP32-S3, así que el plan
  es el mismo cable en el mismo rótulo que en A. Solo cambian los números propios del chip (GPIO).
- Tres de esos rótulos son pines de arranque del ESP32-C3, que el chip mira al arrancar:
  D0, D8 y D9. La entrada de una pantalla no debería molestarlos, pero es lo primero que habrá que
  comprobar cuando exista el firmware.
- D6 lleva también los mensajes de arranque del chip, así que se espera el mismo destello de la luz
  que en A.
- Todavía no se sabe si un solo C3 puede mover las dos pantallas con fluidez.

</details>

<details>
<summary><b>D. ESP32-P4-WIFI6 + 2 × ST77916 de 1,85"</b> (más adelante)</summary>

> **Aún no hay firmware.** Es el plan para unos ojos más grandes y nítidos. Las piezas, los pines y
> hasta la placa pueden cambiar antes de que funcione, así que todavía no compres nada de esta
> lista para este proyecto.

| Pieza | Cuántas | Notas |
|---|---|---|
| Placa ESP32-P4-WIFI6 | 1 | Mucho más rápida que el ESP32-S3 y con acelerador 2D. |
| Pantalla redonda ST77916 de 1,85" | 2 | Más grande que la GC9A01 y conectada por QSPI. |
| Cámara con conector CSI | 1 | Para el seguimiento de ojos, en la misma placa. |

No habrá dibujo de cableado hasta que haya un firmware con el que comprobarlo.

</details>

<details>
<summary><b>E. 2 × ESP32-P4-WIFI6-Touch-LCD-4C</b> (más adelante)</summary>

> **Aún no hay firmware.** Es el plan para los ojos más grandes. Todo puede cambiar antes de que
> funcione, así que todavía no compres nada de esta lista para este proyecto.

| Pieza | Cuántas | Notas |
|---|---|---|
| ESP32-P4-WIFI6-Touch-LCD-4C | 2 | Una placa con su propia pantalla redonda táctil. Una para cada ojo, sincronizadas entre sí. |

No habrá dibujo de cableado hasta que haya un firmware con el que comprobarlo.

</details>

## El sistema entero

Los ojos funcionan solo con una placa y dos pantallas. Este mapa enseña todo lo que se le puede ir
añadiendo a la máscara:

![Mapa del sistema: en el centro, la placa de las pantallas; alrededor, las dos pantallas, los sensores, las placas de seguimiento de ojos, el mando y el móvil u ordenador](img/es/sistema.svg)

En verde («hoy»), lo que el firmware ya hace: mover las dos pantallas, y se instala por USB. En
naranja («más adelante»), los planes. **Ninguno de los planes tiene firmware todavía.** Están
dibujados para que los pines queden reservados y se vea dónde irá cada pieza.

Los dibujos de los añadidos están hechos para las placas XIAO. En otra placa, como la de la
combinación B, sus pines están por decidir: no los copies por su número de GPIO, porque en esa
placa pueden estar ya ocupados. Abre el que quieras:

<details>
<summary><b>Sensores: giroscopio y sensor de luz</b> (previsto)</summary>

> **Aún no hay firmware.** El plan: un giroscopio para que los ojos sigan el movimiento de la cabeza
> y un sensor de luz para que las pupilas y el brillo de las pantallas reaccionen a la luz que hay
> alrededor. Las piezas y los pines pueden cambiar antes de que funcione.

| Pieza | Cuántas | Notas |
|---|---|---|
| Módulo BMI160, giroscopio y acelerómetro, I²C | 1 | Tiene que ir bien sujeto a la máscara, en cualquier sitio. |
| Módulo sensor de luz BH1750 o VEML7700, I²C | 1 | Tiene que ver la luz de fuera de la máscara, no la de las pantallas. |
| Cable fino | 4 colores | El mismo cable que para las pantallas. |

![Cableado del giroscopio y del sensor de luz a la placa](img/es/sensores.svg)

<!-- gen:anadido-sensores -->
| Pin de la placa | A qué pin va | Cable en el dibujo | Sentido | Para qué sirve |
|---|---|---|---|---|
| **3V3** | **VIN** (giroscopio), **CS** (giroscopio), **VCC** (sensor de luz) | rojo | alimentación | Alimenta los dos sensores con 3,3 V. En el giroscopio va también a CS, que así se queda hablando por I²C. |
| **GND** | **GND** (giroscopio), **SAO** (giroscopio), **GND** (sensor de luz), **ADDR** (sensor de luz) | negro | alimentación | Masa común de la placa y los sensores. SAO y ADDR a masa dejan fija la dirección de cada sensor en el bus. |
| **D5** (GPIO6) | **SCL** (giroscopio, sensor de luz) | turquesa | placa → sensores | Reloj del bus I²C. Lo comparten los dos sensores. |
| **D4** (GPIO5) | **SDA** (giroscopio, sensor de luz) | rosa | en los dos sentidos | Datos del bus I²C: la placa pregunta y cada sensor contesta. Lo comparten los dos. |
<!-- /gen -->

- Los dos sensores cuelgan de los mismos cuatro cables. Puedes poner uno, el otro o los dos.
- En el giroscopio, CS va a 3V3 y SAO va a GND. En el sensor de luz BH1750, ADDR va a GND. Son los
  pines que eligen cómo habla el sensor y con qué dirección: si se quedan al aire, puede que el
  sensor no conteste. Lo más cómodo es hacer esos puentes en el propio módulo, con un trocito de
  cable hasta su pin de alimentación o de masa.
- Si tu módulo no tiene alguno de esos pines (el VEML7700 no tiene ADDR), no hay que hacer nada.
  Cualquier otro pin que tenga, como INT, se queda sin conectar.
- Los nombres de los pines cambian de un módulo a otro: la alimentación puede llamarse VIN, VCC o
  3V3. Guíate por el nombre, igual que con las pantallas. Si tu módulo tiene a la vez VIN y 3V3,
  usa solo el 3V3 y deja VIN sin conectar.
- Aliméntalos desde 3V3, no desde 5V.
- En una XIAO ESP32-C3 los rótulos impresos en la placa son los mismos.

</details>

<details>
<summary><b>Seguimiento de ojos: las cámaras que miran tus ojos</b> (previsto)</summary>

> **Aún no hay firmware.** El plan: una cámara pequeña, dentro de la máscara, mira uno de tus ojos
> y la placa de las pantallas sabe así hacia dónde miras, para que los ojos de la máscara se muevan
> como los tuyos y parpadeen cuando parpadeas. Con una segunda cámara para el otro ojo se pueden
> copiar los guiños. Las piezas y los pines pueden cambiar antes de que funcione.

Hay tres formas de montarlo. Cambia cuántas placas llevas y cómo llega la cámara a la placa de las
pantallas:

| Montaje | Placas | Ojos que sigue | Cables entre placas |
|---|---|---|---|
| **1. Todo en una placa** | 1 XIAO ESP32-S3 Sense, que lleva las pantallas y la cámara | 1, sin guiños | Ninguno |
| **2. Todo en una, más otra placa con cámara** | 2 XIAO ESP32-S3 Sense: la de las pantallas mira un ojo y la otra, el otro | 2, con guiños | 1 de datos y la masa |
| **3. Placas con cámara aparte** | La placa de las pantallas, sin cámara, y 1 o 2 XIAO ESP32-S3 Sense | 1 o 2 | 1 de datos por cada placa con cámara, y la masa |

No se pueden conectar dos cámaras a una misma placa: el chip tiene una sola entrada de cámara, y
la cámara ocupa 14 de sus pines. Por eso el segundo ojo necesita siempre su propia placa.

| Pieza | Cuántas | Notas |
|---|---|---|
| Seeed Studio XIAO ESP32-S3 Sense | Montaje 1: 1. Montaje 2: 2. Montaje 3: 1 o 2, además de la placa de las pantallas. | La que tiene conector de cámara: una por cada ojo que quieras seguir. En los montajes 1 y 2 la placa de las pantallas tiene que ser una Sense. La XIAO ESP32-S3 normal no tiene ese conector: vale para las pantallas del montaje 3, no para llevar una cámara. |
| Cámara y luz infrarroja | Sin decidir | La cámara que se vende con la placa es para fotos normales. No está decidido qué cámara ni qué luz se usarán. |
| Cable fino | 2 o 3 colores | Solo en los montajes 2 y 3. Un cable de datos por placa, y la masa. |
| Resistencia de 1 kΩ | 1 por cable de datos | Solo en los montajes 2 y 3. Recomendada. Va en serie, en cualquier punto del cable de datos: evita que una placa encendida alimente por ese cable a otra que está apagada. |

**Montaje 1: todo en una placa**

![Montaje previsto con una sola placa: XIAO ESP32-S3 Sense con su cámara y las dos pantallas](img/es/seguimiento-una.svg)

<!-- gen:sense -->
| Parte de la plaquita | Pines del chip | Qué significa para ti |
|---|---|---|
| Cámara | GPIO10, GPIO11, GPIO12, GPIO13, GPIO14, GPIO15, GPIO16, GPIO17, GPIO18, GPIO38, GPIO39, GPIO40, GPIO47, GPIO48 (14 pines: 1 de reloj, 8 de imagen, 3 de sincronía y 2 de ajustes) | Van por dentro, ninguno sale a los bordes: no le quitan pines a las pantallas ni a los añadidos. |
| Micrófono | GPIO41, GPIO42 | Va por dentro. Este proyecto no lo usa. |
| Ranura de tarjeta | GPIO21 (por dentro) y **D8** (GPIO7), **D9** (GPIO8), **D10** (GPIO9) | Déjala vacía. Pines que ya tienen uso: D8 y D10 (pantallas), D9 (seguimiento de ojos, segunda placa). |
<!-- /gen -->

- Las pantallas se conectan igual que en la combinación A. La cámara no añade ningún cable: va
  enchufada a la placa por su propio conector.
- Deja vacía la ranura de la tarjeta que trae la placa: algunas de sus líneas son pines que usan
  las pantallas. Seeed avisa de que la tarjeta y esos pines no se pueden usar a la vez. La
  plaquita de la cámara tiene un puente (J3) que desconecta la ranura: no lo cortes por tu cuenta.
  Con la ranura vacía no debería hacer falta, pero está sin probar. Si hiciera falta, esta guía
  lo dirá.
- Con una cámara se sigue un ojo. Los dos ojos de la máscara se mueven y parpadean a la vez, sin
  guiños.
- La placa entera tiene que ir donde la cámara vea tu ojo, y desde ahí salen los cables a las dos
  pantallas. La cámara que trae la placa tiene el cable muy corto. No está decidido si valdrá una
  cámara con el cable más largo.
- No está medido si una sola placa puede con todo: dibujar las dos pantallas y leer la cámara a
  la vez. Si no llega, la salida es el montaje 3.

**Montajes 2 y 3: placas con cámara aparte**

![Cableado previsto de las placas de seguimiento a la placa de las pantallas](img/es/seguimiento.svg)

<!-- gen:anadido-seguimiento -->
| Pin de la placa | A qué pin va | Cable en el dibujo | Sentido | Para qué sirve |
|---|---|---|---|---|
| **D7** (GPIO44) | **D6 (TX)** (placa de seguimiento) | verde lima | seguimiento → placa | Por aquí llega la mirada: dónde está la pupila y si el ojo está abierto. |
| **D9** (GPIO8) | **D6 (TX)** (segunda placa) | azul claro | segunda placa → placa | Lo mismo, del otro ojo. Con las dos se pueden copiar los guiños. |
| **GND** | **GND** (placa de seguimiento, segunda placa) | negro | referencia | Masa común de las placas: sin ella los datos no se entienden. |
<!-- /gen -->

- En el montaje 2, la placa de las pantallas es la del dibujo del montaje 1, con su cámara, y de
  este dibujo solo se añade la primera placa de seguimiento: un cable de datos y la masa.
- Cada placa se alimenta por su propio USB, por ejemplo desde una batería externa con dos salidas.
  No unas los pines 5V ni 3V3 de dos placas.
- La segunda placa de seguimiento está prevista solo si la placa de las pantallas es un ESP32-S3.
  En una XIAO ESP32-C3 ese rótulo es también el pin BOOT.

Esto vale para los tres montajes. **No pongas LED infrarrojos cerca del ojo por tu cuenta.** La
luz infrarroja no se ve y no hace parpadear, así que si es demasiada hace daño sin avisar. Esta
guía dirá la pieza, la corriente y la distancia cuando estén calculadas.

</details>

<details>
<summary><b>Mando y guante</b> (previsto)</summary>

> **Aún no hay firmware.** El plan: un mando pequeño en la mano, o contactos en los dedos de un
> guante, para cambiar de expresión sin tocar el móvil. Habla con la máscara por radio, así que no
> va ningún cable de la mano a la máscara. Las piezas y los pines pueden cambiar antes de que
> funcione.

| Pieza | Cuántas | Notas |
|---|---|---|
| Seeed Studio XIAO ESP32-C3 | 1 | Hay que enchufarle su antena pequeña para que la radio llegue. |
| Pulsadores | 3 | En un guante: un contacto en tres dedos y otro en el pulgar. |
| Batería de litio de 3,7 V, de una celda | 1 | Que lleve circuito de protección (las que se venden con cables y conector suelen llevarlo). Soldada a los pads de batería de debajo de la placa, que la carga por USB. Comprueba la polaridad en [la página de Seeed](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/) antes de soldar. |
| Cable fino | 4 colores | |

![Cableado previsto del mando: una XIAO ESP32-C3 con tres botones](img/es/mando.svg)

<!-- gen:anadido-mando -->
| Pin de la placa | A qué pin va | Cable en el dibujo | Sentido | Para qué sirve |
|---|---|---|---|---|
| **D1** (GPIO3) | **A** (botón 1) | naranja | botón → placa | Al pulsar el botón 1, este pin queda unido a masa. También despierta al mando. |
| **D2** (GPIO4) | **A** (botón 2) | verde | botón → placa | Lo mismo para el botón 2. |
| **D3** (GPIO5) | **A** (botón 3) | morado | botón → placa | Lo mismo para el botón 3. |
| **GND** | **B** (botón 1, botón 2, botón 3) | negro | referencia | La otra pata de los tres botones. |
<!-- /gen -->

- Está previsto que cada botón haga tres cosas: pulsación corta, pulsación larga y doble pulsación.
- Los botones van a pines que pueden despertar al chip, para que el mando duerma entre pulsaciones
  y la batería dure.
- Deja D0, D8 y D9 sin botones: el chip los mira al arrancar, y un botón pulsado ahí podría
  impedirle arrancar.
- La placa no puede medir su propia batería. Cómo enseñar lo que queda está sin diseñar.

</details>

## Piezas para todo lo demás

Estas listas valen igual para las combinaciones A y B.

### Para probarlo antes en la mesa

Aquí no se suelda nada a las pantallas, así que puedes comprobar que todo funciona antes de meterlo
en la máscara.

| Pieza | Cuántas | Notas |
|---|---|---|
| Placa de pruebas (protoboard) | 1 grande o 2 pequeñas | La placa va pinchada en ella. Cada señal compartida tiene su fila: ahí se juntan el pin de la placa y un cable a cada pantalla. |
| Cables puente macho-hembra | Un paquete de 40 | Hacen falta 16. El lado macho va a la protoboard y el lado hembra a un pin de una pantalla. |
| Cables puente macho-macho | 7, solo con una placa ancha | Una DevKitC-1 ocupa casi todo el ancho de la protoboard y no deja sitio para dos cables junto a un pin: lleva cada señal compartida a una fila vacía con uno de estos. Si en un lado no queda ningún agujero libre, pon la placa a caballo entre dos protoboards. |
| Tiras de pines para la placa | 1 juego | En la protoboard la placa necesita sus pines soldados. La XIAO se vende sin soldarlos, o con ellos si el anuncio dice «pre-soldered». La DevKitC-1 los trae soldados. |

### Para montarlo en la máscara

| Pieza | Cuántas | Notas |
|---|---|---|
| Cable fino y flexible de hilos (28 a 30 AWG, funda de silicona) | 9 colores si puedes | Un color por señal. |
| Tubo termorretráctil | 1 surtido | Para tapar cada soldadura. |
| Conectores pequeños | Opcional | Para poder desenchufar las pantallas de la placa. |
| Algo para sujetar las pantallas | Depende de la máscara | Cola caliente, cinta de espuma o un aro impreso. |

- Un cable compartido puede ir de la placa a la primera pantalla y de ahí a la segunda, o partirse
  en dos cerca de la placa. Las dos formas valen.
- Deja los cables tan cortos como permita la máscara. Los cables largos pueden notarse como ruido o
  rayas en la imagen; el arreglo está en [Si algo no funciona](#si-algo-no-funciona).
- Vista desde dentro de la máscara, los lados van al revés: el ojo izquierdo queda a tu derecha.

### Alimentación

| Pieza | Cuántas | Notas |
|---|---|---|
| Batería externa USB (power bank) | 1 | Lo más sencillo: se enchufa al puerto USB de la placa. |
| Batería de litio de 3,7 V y una celda | Opcional, solo XIAO | Se suelda a los contactos de batería de la parte de atrás de la XIAO, que la carga por USB. Comprueba la polaridad en [la página de Seeed](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) antes de soldar. |

- El consumo todavía no se ha medido. Por las cifras típicas de estas piezas (una estimación, no una
  medida), cuenta con entre 100 y 300 mA.
- Algunas baterías externas se apagan solas cuando el consumo es pequeño. Si la tuya lo hace, prueba con otra.

### Herramientas

| Herramienta | Notas |
|---|---|
| Soldador de punta fina y estaño | Para la máscara. En la prueba de mesa solo hace falta para las tiras de pines. |
| Alicates de corte y pelacables | |
| Pinzas | Los contactos son pequeños. |
| Polímetro | Opcional, pero encuentra un cable mal puesto o roto en segundos. |
| Un ordenador con Chrome o Edge | Para instalar el firmware desde el navegador. Con esptool, cualquier ordenador con Python. |

## Cómo comparten los cables las dos pantallas

![Cómo comparten el bus las dos pantallas: cronograma de CS, DC, reloj y datos](img/es/bus.svg)

<!-- gen:senales -->
| Red | Pin de la pantalla | Otros nombres | GPIO | Sentido | Para qué sirve |
|---|---|---|---|---|---|
| `+3V3` | **VCC** | VIN, 3V3 | – | alimentación | Alimenta las dos pantallas con 3,3 V. |
| `GND` | **GND** | G | – | alimentación | Masa común de la placa y las pantallas. |
| `SCK` | **SCL** | SCK, CLK | 7 | placa → pantallas | Reloj del SPI: marca cuándo se lee cada bit. Común a las dos pantallas. |
| `MOSI` | **SDA** | MOSI, DIN | 9 | placa → pantallas | Datos del SPI: por aquí van las órdenes y la imagen. Común a las dos pantallas. |
| `DC` | **DC** | D/C | 3 | placa → pantallas | Dice si lo que llega por los datos es una orden (0) o imagen (1). Común. |
| `RST` | **RES** | RST, RESET | 4 | placa → pantallas | Reinicia las dos pantallas al arrancar. Común. |
| `CS_L` | **CS** | SS | 1 | placa → pantalla izquierda | Elige la pantalla izquierda: solo escucha mientras está a 0. Un cable para ella sola. |
| `CS_R` | **CS** | SS | 2 | placa → pantalla derecha | Elige la pantalla derecha: solo escucha mientras está a 0. Un cable para ella sola. |
| `BL` | **BLK** | BL, LED | 43 | placa → pantallas | Luz de fondo de las dos pantallas; el brillo se regula por PWM. Común. |
<!-- /gen -->

Los valores del dibujo y de la tabla (pines, velocidad del SPI, frecuencia de la luz) son los que
usa el firmware: una prueba los compara cada vez.

## Si algo no funciona

Estas son las causas que cabe esperar por cómo funciona el firmware. Se irán cambiando por casos
reales según lo pruebe la gente.

| Lo que ves | Causa probable | Qué hacer |
|---|---|---|
| No se enciende nada | Sin alimentación, o VCC y GND cambiados | Desenchufa enseguida. Revisa 3V3 y GND. |
| La luz se enciende pero no hay imagen | Un cable de datos o de control está mal o suelto, o el firmware no está instalado | Revisa SCL, SDA, DC, RES y CS por su nombre. Instala el firmware otra vez. |
| Solo funciona un ojo | El cable CS de la otra pantalla, o una de sus soldaduras | Revisa los ocho pines de esa pantalla. |
| Las dos pantallas enseñan exactamente el mismo ojo | Los dos pines CS están unidos | Cada CS necesita su propio cable. |
| Los ojos salen en el lado contrario | Los cables de CS están cambiados | Intercámbialos. |
| Hay imagen pero la luz está apagada o muy floja | En este módulo BLK no es la entrada que espera el firmware | Mira los dos casos del paso 5 de A. |
| El rojo y el azul salen cambiados | El módulo usa el otro orden de colores | Pon `kBgr = false` en el perfil de placa y compila el firmware otra vez. |
| Los colores parecen el negativo de una foto | El módulo no necesita los colores invertidos | Pon `kInvertColors = false` y compila otra vez. |
| Ruido, rayas o parpadeo en la imagen | Cables demasiado largos para la velocidad del SPI | Acórtalos, o pon `kSpiHz` a 40 MHz y compila otra vez. |
| La luz da un destello al encender | Ese pin también lleva los mensajes de arranque del chip | Nada: por ahora es lo esperado. |
| Un ojo sale del revés o torcido | La pantalla está montada girada | Gira la pantalla. Girarla desde la app llegará más adelante. |
| El navegador no encuentra la placa | Cable que solo carga, un navegador que no es Chrome ni Edge, o la placa necesita ayuda para entrar en modo de instalación | Desenchúfala, mantén pulsado su botón **B** (BOOT) y vuelve a enchufarla. |

El perfil de placa y las instrucciones para compilar el firmware están en el zip de código de cada
versión.

## De dónde salen los pines de esta guía

Todos los pines, tablas y dibujos de esta guía se generan de un solo archivo, [conexiones.json](conexiones.json).
Una prueba compara ese archivo con el perfil de placa del firmware
(`firmware/boards/xiao_s3_gc9a01x2.h`), así que la guía y el firmware no pueden decir cosas
distintas. Para cambiar un pin, cámbialo en los dos sitios y ejecuta `tools/esquemas.py`: redibuja
todo en los dos idiomas. El perfil de placa y esa herramienta van en el zip del código de cada
versión.

Volver a la [página principal](../README.es.md).
