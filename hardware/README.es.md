# Guía de montaje: cómo conectar los ojos

[English](README.md)

Cómo conectar una placa y dos pantallas redondas para que una máscara tenga Chameleon Eyes: qué
comprar, dónde va cada cable y para qué sirve cada uno. Primero van los dibujos sencillos y después
los técnicos.

> **Aún sin probar en una placa real**, menos una cosa: el cableado con [un reloj para cada pantalla](#si-las-dos-pantallas-enseñan-lo-mismo),
> visto en una placa con una versión de prueba. Lo demás compila y su lógica se prueba en un ordenador. Lee cada dibujo como «esto es lo que espera el
> firmware», no como «esto se sabe que funciona». Este aviso se irá quitando, combinación por
> combinación, según se vayan probando.

## Qué vas a montar

Una placa pequeña mueve los ojos y cada pantalla redonda enseña un ojo. Las dos pantallas comparten
todos los cables menos uno, así que el trabajo entero son ocho pines en la placa y siete en cada
pantalla (nueve en la placa si tus pantallas tienen el pin BLK opcional).

Izquierda y derecha son siempre vistas desde fuera, mirando a la máscara de frente, igual que en la
vista previa del editor. El ojo izquierdo es la pantalla que ves a tu izquierda cuando miras la
máscara; queda delante del ojo derecho de quien la lleva.

En el móvil los dibujos se ven pequeños: toca uno para abrirlo en grande. La tabla que hay junto a
cada dibujo dice lo mismo con texto.

## Elige tu combinación

| | Placa | Pantallas | Estado |
|---|---|---|---|
| **A** | Seeed Studio XIAO ESP32-S3 (normal o Sense) | 2 × GC9A01, redonda, 1,28", 240 × 240 | El firmware de hoy está hecho para ella. En una placa solo se ha visto con [un reloj para cada pantalla](#si-las-dos-pantallas-enseñan-lo-mismo). |
| **B** | Otra placa ESP32-S3 con 8 MB de PSRAM, por ejemplo ESP32-S3-DevKitC-1 N16R8 | 2 × GC9A01, redonda, 1,28", 240 × 240 | El mismo archivo de firmware que A, cableada por número de GPIO. Todavía sin probar en una placa. |
| **C** | Seeed Studio XIAO ESP32-C3, pequeña y barata | 2 × GC9A01, redonda, 1,28", 240 × 240 | Más adelante. Aún no hay firmware. |
| **D** | ESP32-P4-WIFI6 | 2 × ST77916, redonda, 1,85" | Más adelante. Aún no hay firmware. |
| **E** | 2 × ESP32-P4-WIFI6-Touch-LCD-4C | Incluida en cada placa | Más adelante. Aún no hay firmware. |
| **F** | 2 × ESP32-P4-WIFI6 | 2 × 4-DSI-TOUCH-C, redonda, 4", 720 × 720 | Tiene [su propia guía](p4/README.es.md). Hay firmware para las dos placas y para el cable que las une. Las dos pantallas y ese cable ya se han visto en placas de verdad; lo que falta por probar lo dice la guía. |

Abre la que tengas:

<details>
<summary><b>A. XIAO ESP32-S3 + 2 × GC9A01 de 1,28"</b> (la recomendada para empezar)</summary>

> **Aún sin probar en una placa real** con este cableado, que es para el que se escribió el firmware. El
> que se ha visto funcionar es el de [un reloj para cada pantalla](#si-las-dos-pantallas-enseñan-lo-mismo), que solo cambia un cable.

### A1. Qué comprar

| Pieza | Cuántas | Notas |
|---|---|---|
| Seeed Studio XIAO ESP32-S3, normal o Sense | 1 | Las dos tienen los 8 MB de PSRAM que necesitan los ojos. La Sense añade una cámara y un micrófono que el firmware todavía no usa. Las otras XIAO (C3, C6, RP2040, SAMD21) llevan otro chip y el firmware de hoy no funciona en ellas. La C3 está prevista: mira la combinación C. |
| Pantalla redonda GC9A01 de 1,28", 240 × 240, SPI | 2 | Tiene que tener pin **CS**. El módulo corriente tiene **7 pines** (RST, CS, DC, SDA, SCL, GND, VCC) y no tiene pin BLK: funciona, pero su luz está siempre encendida y el ajuste de brillo del panel no la cambia. Un módulo de 8 pines (el octavo es BLK o BL) deja que el firmware baje la luz. Si su tira de pines viene suelta en la bolsa, hay que soldarla. |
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
| **D3** (GPIO4) | **RST** | las dos | morado |
| **D0** (GPIO1) | **CS** | la izquierda | naranja |
| **D1** (GPIO2) | **CS** | la derecha | marrón |
| **D6** (GPIO43) | **BLK** (solo en pantallas de 8 pines) | las dos | gris |
<!-- /gen -->

Antes de empezar:

- El dibujo enseña qué pin va con qué pin, no cómo quedan las piezas dentro de la máscara.
- El orden de los pines cambia de un módulo de pantalla a otro. Guíate por el nombre escrito junto a
  cada pin, nunca por su posición. Algunos módulos ponen SCK o CLK en vez de SCL, MOSI o DIN en vez
  de SDA, RES en vez de RST: son los mismos pines. Tu módulo puede tener 7 pines, sin BLK: mira el paso 5.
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

![Paso 3: D2 a DC y D3 a RST en las dos pantallas](img/es/a-paso-3.svg)

#### Paso 4 de 5: CS, uno para cada pantalla

![Paso 4: D0 al CS de la pantalla izquierda y D1 al CS de la pantalla derecha](img/es/a-paso-4.svg)

Estos dos cables deciden cuál es cada pantalla: la que va a D0 es el ojo izquierdo, la pantalla que
queda a tu izquierda cuando miras la máscara de frente, desde fuera.

#### Paso 5 de 5: luz

Este paso no tiene dibujo. Solo si tus pantallas tienen 8 pines (el octavo es BLK o BL): une D6 a BLK en las dos pantallas. Con él, el panel puede bajar el brillo. Las de 7 pines no lo tienen: su luz está siempre encendida y el brillo del panel no la cambia.

Si el vendedor dice que el octavo pin (muchas veces lo llaman LED) alimenta la luz directamente, no lo conectes a D6, porque un pin de la placa no puede dar tanta corriente. Conéctalo como diga el vendedor, normalmente a 3V3.

#### Primer encendido

1. Repasa cada cable una vez más, por su nombre. Con un polímetro, comprueba que 3V3 y GND no están unidos.
2. Enchufa el cable USB. En un par de segundos las dos pantallas deberían encenderse con los ojos
   del camaleón, que parpadean y miran a los lados ellos solos.
3. Antes de fijar las pantallas en la máscara, gira cada una hasta que su ojo quede derecho. Desde
   la app todavía no se puede girar la imagen.
4. Mira las pantallas de frente y compáralas con la vista previa del editor: el ojo que allí está
   a la izquierda tiene que ser la pantalla que queda a tu izquierda. Si están al revés,
   intercambia los dos cables de CS (D0 y D1).
5. Mira el rojo del anillo de los ojos de serie: tiene que quedar hacia la nariz en las dos. Si queda al mismo lado
   en las dos, o salta de un lado a otro, las dos enseñan lo mismo: mira [este apartado](#si-las-dos-pantallas-enseñan-lo-mismo).

Si no se ve así, mira [Si algo no funciona](#si-algo-no-funciona).

### A4. Esquema técnico

![Esquema eléctrico de la XIAO ESP32-S3 con las dos pantallas GC9A01](img/es/a-esquema.svg)

- El pin 3V3 es la salida del regulador de la XIAO (hasta 700 mA, según Seeed).
- Pines que quedan libres para lo que viene: D4 y D5 (I²C, giroscopio), D7 (UART, placa de
  seguimiento de ojos) y D9. Con [un reloj para cada pantalla](#si-las-dos-pantallas-enseñan-lo-mismo), D4 ya no.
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
| **GPIO4** (J1, pin 4) | **RST** | las dos | morado |
| **GPIO1** (J3, pin 4) | **CS** | la izquierda | naranja |
| **GPIO2** (J3, pin 5) | **CS** | la derecha | marrón |
| **TX** (GPIO43; J3, pin 2) | **BLK** (solo en pantallas de 8 pines) | las dos | gris |
<!-- /gen -->

Antes de empezar:

- La placa está dibujada desde arriba con la antena arriba, igual que en el patillaje de Espressif.
  Sus pines llevan escrito el número de GPIO.
- Tiene dos puertos USB. Usa el marcado **USB** (borde naranja en el dibujo) para instalar desde el
  navegador y para leer el registro. El puerto **UART** también alimenta la placa y sirve con
  esptool, pero el instalador del navegador no lo ofrece.
- El GPIO43 es también la línea TX que va al chip USB-UART de la placa. Compartirla con la luz no
  hace daño.
- Todo lo dicho en A sobre las pantallas vale también aquí: los nombres de los pines, su orden y el pin BLK que solo tienen los módulos de 8 pines.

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

![Paso 3: GPIO3 a DC y GPIO4 a RST en las dos pantallas](img/es/b-paso-3.svg)

#### Paso 4 de 5: CS, uno para cada pantalla

![Paso 4: GPIO1 al CS de la pantalla izquierda y GPIO2 al CS de la pantalla derecha](img/es/b-paso-4.svg)

#### Paso 5 de 5: luz

Este paso no tiene dibujo. Solo si tus pantallas tienen 8 pines (el octavo es BLK o BL): une TX (GPIO43) a BLK en las dos pantallas. Con él, el panel puede bajar el brillo. Las de 7 pines no lo tienen: su luz está siempre encendida y el brillo del panel no la cambia.

#### Primer encendido

1. Repasa cada cable una vez más, por su nombre. Con un polímetro, comprueba que 3V3 y G no están unidos.
2. Enchufa el cable USB. En un par de segundos las dos pantallas deberían encenderse con los ojos
   del camaleón, que parpadean y miran a los lados ellos solos.
3. Antes de fijar las pantallas en la máscara, gira cada una hasta que su ojo quede derecho.
4. Mira las pantallas de frente y compáralas con la vista previa del editor: el ojo que allí está
   a la izquierda tiene que ser la pantalla que queda a tu izquierda. Si están al revés,
   intercambia los dos cables de CS (GPIO1 y GPIO2).
5. Mira el rojo del anillo de los ojos de serie: tiene que quedar hacia la nariz en las dos. Si queda al mismo lado
   en las dos, o salta de un lado a otro, las dos enseñan lo mismo: mira [este apartado](#si-las-dos-pantallas-enseñan-lo-mismo).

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
| **D3** (GPIO5) | **RST** | las dos | morado |
| **D0** (GPIO2) | **CS** | la izquierda | naranja |
| **D1** (GPIO3) | **CS** | la derecha | marrón |
| **D6** (GPIO21) | **BLK** (solo en pantallas de 8 pines) | las dos | gris |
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

## Si las dos pantallas enseñan lo mismo

> **Visto en una placa real**, una XIAO ESP32-S3 con dos módulos de 7 pines (diciembre de 2026), con una
> versión de prueba del firmware. La versión que se instala desde la página todavía no se ha probado ahí.

Hay pantallas GC9A01 que no hacen caso a su pin CS: escuchan todo lo que pasa por los cables, también
lo que es para la otra. No están rotas ni hay que cambiarlas. Se arregla moviendo un cable, para que
cada pantalla tenga su propio reloj, e instalando el archivo de firmware hecho para ese cableado.

### Cómo saber si es tu caso

Con los ojos de serie no basta con que se parezcan: son el mismo ojo en espejo y miran al mismo sitio,
también cuando todo va bien. Fíjate en el rojo del anillo, con ninguna pantalla del revés (el rojo queda en la
mitad de arriba; con una girada, unas pantallas que van bien parecen enseñar lo mismo):

- **Hacia la nariz en las dos:** cada pantalla enseña su ojo. No muevas ningún cable.
- **Al mismo lado en las dos:** enseñan el mismo ojo. Con un firmware hasta la versión 0.20.1 salta de un lado
  a otro muy deprisa, porque salen los dos ojos alternándose; desde la 0.21.0 se queda el derecho, con algún
  destello del otro.

Con un diseño que tenga los dos ojos distintos se ve sin fijarse en nada: las dos pantallas enseñan el mismo.

Si es así, falta saber si el fallo es del cableado: pasa igual con los dos CS unidos por una soldadura, o
sueltos. El polímetro solo descarta eso. No dice si las pantallas hacen caso a su CS: con unas que van
bien se mide lo mismo que en la última columna. Las dos primeras medidas, con el USB desenchufado:

| Qué medir | Si falla el cableado del CS | Si está bien |
|---|---|---|
| Continuidad entre el CS de una pantalla y el de la otra | Pita: están unidos. Sepáralos. | No pita |
| Continuidad de D0 al CS de la izquierda, y de D1 al CS de la derecha | Alguna no pita: ese cable está suelto. | Pitan las dos |
| Encendida, tensión de cada CS a GND | Alguna está siempre a 0 V: no le llega. | Las dos, entre 2 y 3,3 V |

La tensión sale por debajo de 3,3 V porque el CS baja a 0 mientras se manda su ojo y el polímetro
enseña la media. En la placa en la que se vio, con todo apagado había 1 kΩ entre el CS de cada pantalla
y GND, y encendida, 3,3 V en los dos CS: les llegaba bien, y aun así lo escuchaban todo.

### Qué cable se mueve

![El SCL de la pantalla derecha pasa de D8 a D4; los demás cables no se tocan](img/es/a2-cambio.svg)

1. Desenchufa el USB.
2. Lleva el SCL de la pantalla derecha de D8 a D4. El de la izquierda se queda en D8. Izquierda y
   derecha son vistas desde fuera, mirando a la máscara de frente.
3. Con el polímetro, comprueba que el SCL de una pantalla ya no está unido al de la otra.
4. Instala el firmware de este cableado. En la página «Instalar en la placa», con «Ojos» elegido, di
   que las dos pantallas enseñan lo mismo. Con esptool, es el archivo que acaba en `xiao_s3_gc9a01x2_sincs.bin`.

Para saber cuál lleva tu placa, abre el panel Máscaras: en la pestaña «Máscara», la línea «Placa» lo dice.

En una placa como la de la combinación B es lo mismo por número: el SCL de la derecha pasa de GPIO7 a
GPIO5. Ahí nadie lo ha probado.

### Un reloj para cada pantalla, entero

![Esquema sencillo de la XIAO ESP32-S3 con un reloj para cada pantalla](img/es/a2-general.svg)

<!-- gen:cables-a2 -->
| Pin de la placa | Pin de la pantalla | A qué pantalla | Cable en los dibujos |
|---|---|---|---|
| **3V3** | **VCC** | las dos | rojo |
| **GND** | **GND** | las dos | negro |
| **D8** (GPIO7) | **SCL** | la izquierda | amarillo |
| **D4** (GPIO5) | **SCL** | la derecha | rosa |
| **D10** (GPIO9) | **SDA** | las dos | azul |
| **D2** (GPIO3) | **DC** | las dos | verde |
| **D3** (GPIO4) | **RST** | las dos | morado |
| **D6** (GPIO43) | **BLK** (solo en pantallas de 8 pines) | las dos | gris |
<!-- /gen -->

![Esquema eléctrico de la XIAO ESP32-S3 con un reloj para cada pantalla](img/es/a2-esquema.svg)

- **El CS** no hace falta. Si ya lo tienes en D0 y D1, déjalo: el firmware lo sigue moviendo, y así
  también se ve bien si solo una de las dos pantallas no le hace caso.
- **Si una pantalla se queda de golpe con la imagen revuelta**, pulsa el botón **R** de la placa. Sin
  CS, una pantalla que recibe un pulso de reloj de más no puede volver a su sitio sola. Si se repite,
  repasa las soldaduras de su SCL y de GND.
- **El giroscopio** no cabe en este cableado tal como está en esta guía: D4 era para su SDA. Quedan
  D0 y D1, que aquí no hacen falta, pero el firmware todavía los mueve y todavía no lee ningún
  giroscopio. Dónde irá está por decidir: no lo conectes aún.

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
> alrededor. Las piezas y los pines pueden cambiar antes de que funcione. Esto es para las máscaras de esta página. **La máscara
> grande (ESP32-P4) es distinta:** su firmware ya lee un giroscopio (sin probar en una placa), y tiene
> [su propia guía](p4/README.es.md#el-giroscopio-bmi160).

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
- Si tu máscara lleva [un reloj para cada pantalla](#si-las-dos-pantallas-enseñan-lo-mismo), D4 ya está ocupado: no conectes todavía el
  giroscopio ni el sensor de luz. Su sitio en ese cableado está por decidir.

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
| Cámara | La que trae la placa | Es para fotos normales y puede llevar un filtro que no deja pasar el infrarrojo: compruébalo con la prueba del mando, más abajo. Si no lo ve, hará falta otra cámara; no está decidido cuál. |
| Luz infrarroja | De 2 a 4 piezas con LED por cada cámara | Mira «Luz infrarroja para la cámara», más abajo. |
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

**Luz infrarroja para la cámara**

> **Sin probar todavía en la máscara.** Dentro de la máscara está oscuro, y una luz que se ve te
> deslumbraría. La cámara se ilumina con luz infrarroja: tú no la ves y ella sí (si no lleva
> filtro: haz antes la prueba del mando). Pero la luz infrarroja no hace parpadear ni cerrar la
> pupila, así que si es demasiada hace daño sin avisar. **No pongas otros LED, ni más, ni con menos
> resistencia de lo que dice aquí.**

Vale para los tres montajes: cada placa con cámara lleva su propia cadena. La cadena son piezas
pequeñas, cada una con su LED y su resistencia, enchufadas una detrás de otra: un cable desde la
placa, los **puentes** (con dos conectores: entrada y salida) y, al final, la **pieza final** (con
uno solo, el de entrada). 3V3 y GND pasan de largo por cada puente, así que los LED van en paralelo:
cada puente que añades suma un LED.

![Cadena de piezas con LED infrarrojo: el cable de 3V3 y GND de la placa de la cámara, tres puentes y la pieza final, cada una con su LED y su resistencia](img/es/infrarrojo.svg)

| Pieza | Cuántas | Notas |
|---|---|---|
| LED infrarrojo de 850 nm, SMD 1206, sin lente | 1 por pieza: 2 por cámara para empezar; como mucho 4 | Las cuentas de abajo son para este LED. Con otro hay que rehacerlas. |
| Resistencia de 1 kΩ, 1/4 W | 1 por pieza | En la propia pieza, en serie con su LED. No pongas una menor. |
| Conector de 2 pines con forma (Molex PicoBlade de 1,25 mm o JST-PH de 2 mm) | 1 pareja por pieza | Con forma, para que no entre al revés. La hembra (contactos escondidos) va en el lado que trae la corriente: al final del cable de la placa y en la salida de cada puente. El macho, en la entrada de cada pieza. |
| Trocito de placa perforada | 1 por pieza | Para soldar el LED y la resistencia. |
| Cable fino rojo y negro | Un poco | Del pin 3V3 y del GND de la placa de la cámara hasta la primera hembra. |

1. **Antes de soldar, busca el − del LED.** Con el polímetro en modo diodo, en un sentido marca
   unos 1,1–1,4 V y en el otro nada. Cuando marca, la punta negra está en el −. Suele ser el lado
   de la marca verde.
2. **Haz la pieza final:** en un trocito de placa, del + a la resistencia de 1 kΩ, de la
   resistencia al LED y del − del LED al −. Suelda al + y al − los cables de un macho: el rojo al
   +, el negro al −.
3. **Haz cada puente** igual que la pieza final y suelda además, al mismo + y al mismo −, los
   cables de una hembra: rojo con rojo y negro con negro. Así 3V3 y GND siguen hacia la pieza
   siguiente.
4. **Haz el cable de la placa:** rojo del pin **3V3** de la placa de la cámara y negro de **GND**,
   a una hembra. El mismo color en el mismo hueco en todos los conectores.
5. **Comprueba la cadena** antes de meterla en la máscara: cable, puente 1 y pieza final.
   Conecta la placa por USB y mira los LED con la cámara delantera del móvil (la de atrás de
   algunos móviles no ve el infrarrojo). Encendidos, se ve un brillo violeta. Si uno no brilla,
   mira si está al revés: así no se rompe, solo no se enciende.
6. **Colócalos como en el segundo dibujo** y mira la imagen en el panel antes de ponerte la máscara.

![Dónde van los LED: de lado, a 3 cm o más del ojo; de frente, a 1–2 cm a los lados del objetivo](img/es/infrarrojo-sitio.svg)

- **Al pin 3V3, no al 5V.** Con 5V pasaría casi el doble de corriente.
- Empieza con el puente 1 y la pieza final: 2 LED. Si la imagen sale oscura, añade puentes, como
  mucho 3 puentes: 4 LED por ojo. Nunca una resistencia menor de 1 kΩ: para más luz, más puentes.
- Cada LED, a 3 cm o más del ojo y a 1–2 cm del objetivo, apuntando al ojo. Pegado al objetivo, la
  pupila sale clara y el detector, que busca una oscura, no la encuentra.
- Nada de placas de iluminación infrarroja, aros de LED de cámaras de vigilancia ni LED de 1–3 W.
- **La prueba del mando**, antes de comprar o soldar nada: conecta la placa de la cámara al panel
  («Seguimiento», «Placa por USB»), pon delante un mando de la tele y pulsa un botón. Si en la
  imagen se ve parpadear la luz del mando, la cámara ve el infrarrojo. Si no, la cámara lleva
  filtro y estos LED no le sirven.

**Las cuentas.** La norma IEC 62471 pone el límite para la córnea en 100 W/m² con la luz encendida
todo el rato (más de 1000 s). Esta guía se queda 10 veces por debajo: 10 W/m² como mucho. Con este
LED, en el peor caso (30 mW de luz a 20 mA), cada pieza con 1 kΩ en 3V3 pasa unos 2 mA y da como
mucho 1,1 W/m² a 3 cm; 4 piezas, 4,3 W/m²; 4 piezas al pin 5V por error, 8,3 W/m². Con otro LED, la
regla es: la suma de las intensidades de todos los LED, en mW/sr, no debe pasar de la distancia al
ojo en cm, al cuadrado (a 3 cm, 9 mW/sr).
</details>

<details>
<summary><b>Mando y guante</b> (sin probar)</summary>

> **Sin probar todavía en una placa.** Un mando pequeño en la mano, o contactos en los dedos de un
> guante, para cambiar de expresión sin tocar el móvil. Habla con la máscara por radio, así que no
> va ningún cable de la mano a la máscara. El firmware ya existe (está en `remote/`) y compila, pero
> nadie lo ha probado en una placa: las piezas y los pines pueden cambiar.

**Qué placa elegir.** Sirve cualquier ESP32-C3, también las genéricas (como la SuperMini): en ellas
los pines se buscan por su número, **3, 4, 5** y **G/GND**, no por el rótulo (la XIAO C3 los rotula
D1, D2 y D3). O una XIAO ESP32-S3 (sirve una S3 Sense, sin usar la cámara).

| Pieza | Cuántas | Notas |
|---|---|---|
| Una placa ESP32-C3 (genérica o XIAO) o una XIAO ESP32-S3 | 1 | Hay que enchufarle su antena pequeña, si la trae, para que la radio llegue. |
| Pulsadores | 3 | En un guante: un contacto en tres dedos y otro en el pulgar. |
| Batería de litio de 3,7 V, de una celda | 1 | Que lleve circuito de protección (las que se venden con cables y conector suelen llevarlo). |
| Cable fino | 4 colores | |

**La batería.**

- **XIAO C3 y XIAO S3**: la batería va soldada a los pads de batería de debajo de la placa, que la
  carga por USB. Comprueba la polaridad en la página de Seeed
  ([C3](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/),
  [S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)) antes de soldar.
- **Una C3 genérica no carga baterías.** Pon un cargador TP4056 con protección entre la batería y la
  placa, y un interruptor desde el cargador hasta el pin 5V de la placa. Apaga el interruptor antes
  de enchufar el USB de la placa.
- Si la placa tiene un LED rojo de encendido, gasta corriente siempre: para que la batería dure
  meses, hay que quitarlo.

**C3: cualquier ESP32-C3.** Los botones van a los pines GPIO3, GPIO4 y GPIO5, y la otra pata de
cada uno a GND. En la XIAO C3 son D1, D2 y D3, y por eso lleva el dibujo.

![Cableado del mando en una ESP32-C3, dibujado en la XIAO ESP32-C3: tres botones](img/es/mando.svg)

<!-- gen:anadido-mando -->
| Pin de la placa | A qué pin va | Cable en el dibujo | Sentido | Para qué sirve |
|---|---|---|---|---|
| **GPIO3** (en la XIAO C3: D1) | **A** (botón 1) | naranja | botón → placa | Al pulsar el botón 1, este pin queda unido a masa. También despierta al mando. |
| **GPIO4** (en la XIAO C3: D2) | **A** (botón 2) | verde | botón → placa | Lo mismo para el botón 2. |
| **GPIO5** (en la XIAO C3: D3) | **A** (botón 3) | morado | botón → placa | Lo mismo para el botón 3. |
| **GND** | **B** (botón 1, botón 2, botón 3) | negro | referencia | La otra pata de los tres botones. |
<!-- /gen -->

**XIAO ESP32-S3**

![Cableado del mando en la XIAO ESP32-S3: tres botones](img/es/mando-s3.svg)

<!-- gen:anadido-mando-s3 -->
| Pin de la placa | A qué pin va | Cable en el dibujo | Sentido | Para qué sirve |
|---|---|---|---|---|
| **D1** (GPIO2) | **A** (botón 1) | naranja | botón → placa | Al pulsar el botón 1, este pin queda unido a masa. También despierta al mando. |
| **D2** (GPIO3) | **A** (botón 2) | verde | botón → placa | Lo mismo para el botón 2. |
| **D3** (GPIO4) | **A** (botón 3) | morado | botón → placa | Lo mismo para el botón 3. |
| **GND** | **B** (botón 1, botón 2, botón 3) | negro | referencia | La otra pata de los tres botones. |
<!-- /gen -->

**Instalarlo, emparejarlo y olvidarlo**

- Instalarlo: en la página «Instalar en la placa», elige «Mando (ESP32-C3)» o «Mando (XIAO ESP32-S3)».
  El firmware está en `remote/`.
- Emparejarlo: en el panel, pestaña «Mandos» → «Emparejar un mando», y pulsa cualquier botón del mando.
- Pasarlo a otra máscara, o después de «Olvidar» en el panel: mantén el botón 1 pulsado diez segundos y
  vuelve a emparejarlo.
- El LED está solo en la S3: parpadea mientras se empareja. La C3 no lo usa.
- Cada botón hace tres cosas: pulsación corta, larga y doble.
- El mando duerme entre pulsaciones para que la batería dure; la primera pulsación tras dormir
  puede tardar hasta medio segundo.
- Los botones van a pines que despiertan al chip. En la S3 sirven los pines de D1 a D3.
- Deja D0, D8 y D9 sin botones: el chip los mira al arrancar, y un botón pulsado ahí podría
  impedirle arrancar. Es lo que pasa en la XIAO C3; en otra C3, los pines de arranque son los de los
  números 2, 8 y 9.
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
| Un ordenador con Chrome o Edge, o un móvil Android con la app | Para instalar el firmware. Con la app (0.24.2 o posterior) funciona en la máscara grande; en esta placa, sin probar. Con esptool, cualquier ordenador con Python. |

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
| `RST` | **RST** | RES, RESET | 4 | placa → pantallas | Reinicia las dos pantallas al arrancar. Común. |
| `CS_L` | **CS** | SS | 1 | placa → pantalla izquierda | Elige la pantalla izquierda: solo escucha mientras está a 0. Un cable para ella sola. |
| `CS_R` | **CS** | SS | 2 | placa → pantalla derecha | Elige la pantalla derecha: solo escucha mientras está a 0. Un cable para ella sola. |
| `BL` | **BLK** | BL, LED | 43 | placa → pantallas | Solo en pantallas de 8 pines: luz de fondo de las dos; el brillo se regula por PWM. Común. |
<!-- /gen -->

Es el cableado de siempre, con un reloj para las dos. Con [un reloj para cada pantalla](#si-las-dos-pantallas-enseñan-lo-mismo) lo que
cambia es a cuál le llega el reloj, y el CS da igual.

Los valores del dibujo y de la tabla (pines, velocidad del SPI, frecuencia de la luz) son los que
usa el firmware: una prueba los compara cada vez.

## Si algo no funciona

Estas son las causas que cabe esperar por cómo funciona el firmware. Se irán cambiando por casos
reales según lo pruebe la gente.

| Lo que ves | Causa probable | Qué hacer |
|---|---|---|
| No se enciende nada | Sin alimentación, o VCC y GND cambiados | Desenchufa enseguida. Revisa 3V3 y GND. |
| La luz se enciende pero no hay imagen | Un cable de datos o de control está mal o suelto, o el firmware no está instalado | Revisa SCL, SDA, DC, RST y CS por su nombre. Instala el firmware otra vez. |
| Solo funciona un ojo | El cable CS de la otra pantalla, o una de sus soldaduras | Revisa los siete pines de esa pantalla. |
| Las dos pantallas enseñan lo mismo: el rojo del anillo queda al mismo lado en las dos, o salta de un lado a otro | Los dos pines CS están unidos, o tus pantallas no hacen caso a su CS | Mira [cómo distinguirlo y qué cable mover](#si-las-dos-pantallas-enseñan-lo-mismo). |
| Con el firmware de un reloj para cada pantalla, las dos siguen enseñando lo mismo (el ojo izquierdo), o la derecha se queda apagada | El SCL de la derecha sigue en D8, o no hace contacto en D4 | Llévalo a D4 y [repasa ese cableado](#si-las-dos-pantallas-enseñan-lo-mismo). |
| Después de mover el SCL de la derecha, esa pantalla no enseña nada | El firmware instalado es el de un reloj para las dos | Instala el de [un reloj para cada pantalla](#si-las-dos-pantallas-enseñan-lo-mismo). |
| Con un reloj para cada pantalla, una se queda de golpe con la imagen revuelta | Le ha llegado un pulso de reloj de más, casi siempre por un mal contacto | Pulsa el botón **R** de la placa. Si se repite, repasa su SCL y GND. |
| Los ojos salen en el lado contrario | Los cables de CS están cambiados (con un reloj para cada pantalla, los de SCL) | Intercámbialos. |
| Hay imagen pero la luz está apagada o muy floja | Un módulo de 8 pines cuyo BLK no es la entrada que espera el firmware (los de 7 pines tienen la luz siempre encendida) | Mira el paso 5 de A. |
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
Una prueba compara ese archivo con los perfiles de placa del firmware (`firmware/boards/`), así que la guía y el firmware no pueden decir cosas
distintas. Para cambiar un pin, cámbialo en los dos sitios y ejecuta `tools/esquemas.py`: redibuja
todo en los dos idiomas. El perfil de placa y esa herramienta van en el zip del código de cada
versión.

Volver a la [página principal](../README.es.md).
