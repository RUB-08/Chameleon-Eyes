# Ojos grandes: cómo montar y soldar las dos placas

[English](README.md) · [Guía de las demás máscaras](../README.es.md)

Para la máscara de dos ojos grandes: 2 × **Waveshare ESP32-P4-WIFI6** y 2 × pantalla redonda de 4"
**Waveshare 4-DSI-TOUCH-C**. Una placa es la **principal** (el ojo izquierdo, visto desde fuera, mirando a la
máscara de frente) y la otra, la **seguidora** (el ojo derecho). Las dos llevan el mismo programa.

> **Ya visto en placas de verdad:** las dos pantallas, el cable entre las placas, el panel por el USB-C de la placa, instalar el
> programa desde la app de Android y la WiFi (29-12-2026, con el programa que trae de fábrica la radio).
> **Sin probar en una placa:** el enchufe único del [punto 4](#4-la-corriente-un-solo-enchufe), las cámaras, los ventiladores,
> el sensor de aire, el giroscopio y el táctil de las pantallas.
>
> Los pines salen del esquema eléctrico oficial, comparado con la foto de Waveshare y con el programa. Si en tu placa una
> letra no coincide con el dibujo, manda la placa: para y pregunta.

## Antes de soldar: prueba cada placa

Una placa soldada no se suele poder devolver. Con cada una, y sin soldar nada en la placa:

1. Enchúfala sola y pulsa «Conectar e instalar» en
   [«Instalar en la placa»](https://chameleoneyes.com/editor/instalar.html#p4), en un ordenador, o en la app de Android (con
   la app, sin probar en una placa). Apunta la versión del chip que diga.
2. Desenchúfala, ponle su pantalla ([punto 2](#2-la-pantalla-y-la-cámara)) y vuelve a enchufarla. Tiene que verse un ojo.
3. ¿Va a llevar cámara? Pruébala ahora, con el
   [paso 8 de la guía del primer día](../../firmware-p4/README.md#paso-8-la-cámara). En la que vaya a ser la seguidora, solo
   hasta el punto 26. **No lo dejes para luego:** con las dos placas unidas, el panel ya no abre la seguidora.
4. Desenchúfala y repite con la otra.

Si algo falla, está explicado paso a paso en [la guía del primer día](../../firmware-p4/README.md).

## Qué se suelda y qué no

| Qué | Dónde | ¿Se suelda? |
|---|---|---|
| Puente entre 31 y GND | solo en la seguidora | sí |
| Cable de 3 hilos entre las placas | 28, 29 y GND de las dos | sí |
| Sensor de aire y ventiladores | solo en la principal, seis pines seguidos | sí |
| Giroscopio | solo en la principal, con los mismos hilos del sensor de aire: `3V3`, `20`, `21` y `GND` | sí, en el [punto 3](#el-giroscopio-bmi160) |
| Rojo y negro para la corriente | `VSYS` y `GND` de las dos | sí, en el [punto 4](#4-la-corriente-un-solo-enchufe) |
| Toma USB-C aparte | esos mismos `VSYS` y `GND`, y el 24 y el 25 de la principal | sí, y puede esperar |
| Pantallas y cámaras | los conectores de cada placa | no, se enchufan |
| El táctil de las pantallas | ya va en la cinta de cada pantalla | no, no hay nada que montar |
| Los 5 V de la pantalla | el conector blanco `USB` de cada placa | no, se enchufa el cable que trae |
| LEDs infrarrojos | 3V3 y GND de cada placa | sí, pero [lo último de todo](#5-lo-que-todavía-no-se-suelda) |

Hace falta:

- Cable fino y flexible de varios colores (26 o 28 AWG), 2 resistencias de 1 kΩ, funda termorretráctil y un multímetro.
- Para la corriente, hilo rojo y negro **de 22 a 24 AWG** y un cargador USB-C de 5 V y 3 A.
- Para la toma aparte, una toma USB-C hembra en una plaquita, con `5V` (o `VBUS`), `GND`, `D+`, `D−`, `CC1` y `CC2` a mano, y
  2 resistencias de 5,1 kΩ.
- Para **cada** ventilador, un transistor AO3400A en una plaquita SOT-23, un diodo 1N5819 o 1N4148, una resistencia de 100 Ω
  y otra de 10 kΩ.
- Para el giroscopio, un módulo BMI160 y seis hilos finos. Si trae los pines sin soldar, suéldaselos antes.

**Cómo se leen las letras de la placa.** Con el USB-C arriba, cada letra nombra **el agujero que tiene justo debajo**, no el de
encima ([dibujo 5](#4-la-corriente-un-solo-enchufe), de cerca). `DISPLAY` tapa en parte el 28: si no lo ves entero, cuenta
desde arriba, que es el 7.º de la izquierda.

## 1. El puente y el cable entre las placas

![Las dos placas, con el cable cruzado de tres hilos y el puente de la seguidora](img/es/placas.svg)

<!-- gen:placas -->
| Hilo | En la principal | En la seguidora | En medio |
|---|---|---|---|
| naranja | **28** (izquierda, 7.º desde arriba) | **29** (izquierda, 6.º desde arriba) | resistencia de 1 kΩ |
| azul | **29** (izquierda, 6.º desde arriba) | **28** (izquierda, 7.º desde arriba) | resistencia de 1 kΩ |
| negro | **GND** (izquierda, 8.º desde arriba) | **GND** (izquierda, 8.º desde arriba) | nada |
| puente | nada | **31** con **GND** (izquierda, 3.º y 4.º desde arriba, seguidos) | |
<!-- /gen -->

1. **Todo desenchufado.** Pon las dos placas con el USB-C arriba y los conectores mirando hacia ti.
2. En la seguidora, une 31 y GND con un trocito de hilo. Pégale una etiqueta que ponga «seguidora».
3. Corta tres hilos iguales, lo más cortos que puedas. En medio del naranja y del azul, suelda una resistencia de 1 kΩ y
   tápala con funda.
4. Suelda los seis extremos como dice la tabla.
5. Compruébalo con el multímetro, sin enchufar nada:

| Entre | Tiene que dar |
|---|---|
| GND de una placa y GND de la otra | pita |
| 28 de la principal y 29 de la seguidora | unos 1000 Ω |
| 29 de la principal y 28 de la seguidora | unos 1000 Ω |
| 31 y GND, en la seguidora | pita |
| 31 y GND, en la principal | no pita |
| 28 y 29, 28 y GND, 29 y GND, en cada placa | no pita |

**Si una sola no sale, no enchufes nada.** Busca la soldadura que falla y mide otra vez. Si no la encuentras, haz una foto y
pregunta.

**Si te queda sin cruzar** (el 28 con el 28 y el 29 con el 29), las placas no se oyen, y desde fuera parece que la segunda no
está. En el panel, la pestaña «Máscara» dice «Otra placa: no está conectada», y cada ojo se mueve por su cuenta. En la línea
«# …», la principal dice `otra placa: no contesta` y la seguidora, `principal: no contesta (va sola)`. Desenchúfalo todo y mide
del 28 de una placa al 29 de la otra: si no da unos 1000 Ω, es eso.

## 2. La pantalla y la cámara

![La cinta de la pantalla, su cable de corriente y la cinta de la cámara](img/es/enchufes.svg)

Igual en las dos placas. Nada se suelda: la cinta de 22 pines y el cable de corriente vienen en la caja de la pantalla.

**La placa tiene dos conectores que se llaman USB. No son lo mismo:**

| Conector | Para qué es |
|---|---|
| **USB-C**, el del borde de arriba | Instalar el programa, abrir el panel y dar corriente. |
| **`USB` blanco y pequeño**, con las letras `V D- D+ G` | Aquí, solo dar los 5 V a la pantalla. Su cable **se enchufa**, no se suelda. |

1. **El cable de corriente, primero solo en la placa,** en el conector blanco. Mira que el rojo quede en la **V** y el
   negro en la **G**. Enchufa el USB-C y mide en la otra punta: entre 4,75 y 5,30 V, sin signo menos. Desenchufa el USB-C
   y pon esa punta en la pantalla.
2. **La cinta, en `DISPLAY`.** Su sentido se comprueba con el multímetro antes de enchufar nada:
   [así](../../firmware-p4/README.md#la-cinta).
3. La tapa de la pantalla es de aluminio. Pon algo que no conduzca entre ella y la placa.

**La cámara, cuando la pantalla ya funcione.** Todo desenchufado, su cinta va en `CAMERA`. De momento, sin LEDs.
- La **BerryBase RPIZ-CAM-NO** (una OV5647 sin filtro de infrarrojos) mide 6 cm en total. Acaba en una cinta de 22 contactos, que va directa
  a `CAMERA`. No hay que quitarle ningún filtro, y no hace falta la cinta de la Raspberry Pi 5.
- Una cámara **con** filtro se deja con el filtro puesto, y pide la cinta de la Raspberry Pi 5 (de 22 a 15 pines).

Qué tiene que salir y qué hacer si no sale:
[paso 8 de la guía del primer día](../../firmware-p4/README.md#paso-8-la-cámara).

## 3. El sensor, el giroscopio y los ventiladores

![Los seis pines de la principal, los dos empalmes, el sensor, el giroscopio y los dos ventiladores](img/es/tira.svg)

<!-- gen:tira -->
| Pin de la principal | Dónde está | Color | Adónde va |
|---|---|---|---|
| **3V3** | derecha, 5.º desde arriba | rojo | empalme de 3,3 V: `VCC` y `CS` del sensor, `3V3` y `CS` del giroscopio, y las dos resistencias de 10 kΩ |
| **20** | derecha, 6.º desde arriba | morado | `SDA` del sensor y `SDA` del giroscopio |
| **21** | derecha, 7.º desde arriba | turquesa | `SCL` del sensor y `SCL` del giroscopio |
| **GND** | derecha, 8.º desde arriba | negro | empalme de GND: `GND` y `SDO` del sensor, `GND` y `SAO` del giroscopio, los dos transistores y el negro de los 5 V |
| **22** | derecha, 9.º desde arriba | naranja | circuito del ventilador 1 |
| **23** | derecha, 10.º desde arriba | azul | circuito del ventilador 2 |
<!-- /gen -->

Haz los dos empalmes (3,3 V y GND) en un trocito de placa perforada. El sensor y el giroscopio, **solo a 3,3 V**: con 5 V se
rompen. En cada empalme tienen que caber los hilos del sensor, los del giroscopio y los de los ventiladores.

![El circuito de un ventilador](img/es/ventilador.svg)

Monta y prueba un ventilador antes de hacer el segundo:
[paso a paso, con lo que hay que medir](../../firmware-p4/README.md#paso-7-los-ventiladores).

### El giroscopio (BMI160)

> **Sin probar en una placa.** Es lo que hará el programa 0.25.0 o uno posterior, no algo que ya se haya visto.

Va **solo en la principal**. No usa pines propios: comparte los cuatro hilos del sensor de aire. Es un módulo pequeño, con
varios pines. Usa solo estos seis. Los demás, sin nada.

<!-- gen:giroscopio -->
| Pin del giroscopio | Va a, en la principal | Color |
|---|---|---|
| `3V3` (o `VIN`, si solo trae ese) | **3V3** (derecha, 5.º desde arriba) | rojo |
| `GND` | **GND** (derecha, 8.º desde arriba) | negro |
| `SCL` | **21** (derecha, 7.º desde arriba) | turquesa |
| `SDA` | **20** (derecha, 6.º desde arriba) | morado |
| `CS`: así se queda hablando por I²C | **3V3** (derecha, 5.º desde arriba) | rojo |
| `SAO`: así su dirección es la 0x68 | **GND** (derecha, 8.º desde arriba) | negro |
| los demás pines | nada | |
<!-- /gen -->

- **Solo a 3,3 V.** Con 5 V se rompe, y puede romper también la placa. Si el módulo trae `3V3` y `VIN`, usa `3V3`.
- **`CS` y `SAO` no se dejan sueltos:** `CS` a 3,3 V y `SAO` a `GND`.

1. **Todo desenchufado.** Suelda los seis hilos como dice la tabla. Los de `3V3`, `CS`, `GND` y `SAO`, a los empalmes. Los de
   `SDA` y `SCL`, unidos con estaño y funda a los hilos del sensor de aire que van a 20 y a 21.
2. Mide con el multímetro, sin enchufar nada:

| Entre | Tiene que dar |
|---|---|
| `3V3` y `GND`, en la principal | no pita seguido |
| `3V3` y `VSYS`, en la principal | no pita seguido |
| `20` y `21` | no pita seguido |
| `20` y `3V3`, y `21` y `3V3` | no pita seguido |
| `20` y `GND`, y `21` y `GND` | no pita seguido |

Donde pone «no pita seguido», un pitido corto al tocar es normal. **Si una sola no sale, no enchufes nada.** Busca la soldadura
que falla y mide otra vez. Si no la encuentras, haz una foto y pregunta.

3. Enchufa el USB-C. **Si algo se calienta o huele, desenchufa ya.** Con la punta negra en `GND`, mide `20` y `21`: unos 3,3 V
   cada una. **Si alguna pasa de 3,6 V, desenchufa y no sigas.**
4. Mira la línea «# …» ([paso 2 de la guía del primer día](../../firmware-p4/README.md#paso-2-la-línea--)). Tiene que decir
   `giroscopio: bien (BMI160)`. Qué hacer con cada otra cosa que diga:
   [paso 13](../../firmware-p4/README.md#paso-13-el-giroscopio).
5. En la app: «Movimiento» → «Giroscopio» → «Cómo está puesto». Es un asistente de dos pasos.

**Dónde ponerlo en la máscara:**
- **Plano** y **pegado a algo rígido** que se mueva con tu cabeza. Si baila, las medidas salen falsas.
- **Lejos de los ventiladores:** vibran.
- Pégalo con la máscara apagada, y repite «Cómo está puesto» cada vez que cambie de sitio.

## 4. La corriente: un solo enchufe

> **Sin probar en una placa.** Sale del esquema de Waveshare y del programa.

La máscara termina con un solo enchufe a la vista. Se hace en dos pasos, y el A ya vale solo.

![Los dos hilos de corriente entre las placas y la toma USB-C aparte, con sus dos resistencias](img/es/toma.svg)

**Las reglas, desde el paso A y para siempre:**

- **Un solo USB a la vez:** el de la toma o el de una placa. Nunca dos: se juntarían dos fuentes.
- **El rojo va a `VSYS`.** Nunca a `3V3`: 5 V ahí estropean la placa. Tampoco a `VBUS`, que es el agujero de encima.
- **La primera vez, con un cargador de 5 V y 3 A.** No con el ordenador ni con el móvil.
- **Se suelda, y se mide si pita, con todo desenchufado.**

Antes del paso A es distinto: cada placa va por su propio USB-C, porque entre ellas no hay ningún hilo de 5 V.

### Paso A. La corriente de una placa a la otra

<!-- gen:entre -->
| Hilo | En la principal | En la seguidora |
|---|---|---|
| rojo | **VSYS** (derecha, 2.º desde arriba) | **VSYS** (derecha, 2.º desde arriba) |
| negro | **GND** (derecha, 3.º desde arriba) | **GND** (derecha, 3.º desde arriba) |
<!-- /gen -->

1. **Todo desenchufado:** los USB-C y el cargador de los ventiladores. Usa hilo **de 22 a 24 AWG**: uno grueso, de 0,75 mm², no
   cabe en los agujeros.
2. Suelda el rojo y el negro. Este `GND` se reconoce porque es el cuadrado.
3. Mira con buena luz que el estaño no una `VSYS` con los agujeros de al lado, que son `VBUS` y `GND`.
4. Mide con el multímetro, sin enchufar nada:

| Entre | Tiene que dar |
|---|---|
| `VSYS` de una placa y `VSYS` de la otra | pita |
| `GND` de una placa y `GND` de la otra | pita |
| `VSYS` y `GND` | no pita seguido |
| `VSYS` y `3V3`, en cada placa | no pita seguido |
| `VSYS` (punta roja) y `VBUS` (punta negra), en cada placa | no pita |

En todas, si una de las dos es `VSYS`, la punta roja va ahí. Donde pone «no pita seguido», un pitido corto al tocar es normal.
La última medida no te la saltes: si el estaño une `VSYS` con `VBUS`, la placa pierde la pieza que protege su USB-C, y todo
parece ir bien.

**Si una sola no sale, no enchufes nada.** Busca la soldadura que falla y mide otra vez. Si no la encuentras, haz una foto y
pregunta.

5. Enchufa el cargador al USB-C de la **principal**. En la seguidora, nada. Se tienen que encender las dos. **Si algo se
   calienta o huele, desenchufa ya.**
6. Mide los voltios en la seguidora: punta roja en `VSYS` y negra en el `GND` 8.º de la derecha, que está lejos y así la punta
   no une dos agujeros. **Entre 4,75 y 5,30 V.** Si no da eso, desenchufa y pregunta. Si lo da, desenchufa y sigue.

**Con esto ya hay un solo enchufe:** el USB-C de la principal, que lleva la corriente de las dos y también los datos. Los
ventiladores siguen con su cable aparte, que no cuenta como segundo USB mientras su rojo no toque el de las placas. No los
juntes.

### Paso B. La toma aparte

<!-- gen:toma -->
| En la toma | Color | En la principal |
|---|---|---|
| **5V** | rojo | **VSYS** (derecha, 2.º desde arriba), con el hilo del paso A |
| **GND** | negro | **GND** (derecha, 3.º desde arriba), con el hilo del paso A |
| **D−** | blanco | **24** (izquierda, 19.º desde arriba) |
| **D+** | verde | **25** (izquierda, 20.º desde arriba) |
| **CC1** | | nada: una resistencia de 5,1 kΩ entre esta patilla y el GND de la toma |
| **CC2** | | nada: una resistencia de 5,1 kΩ entre esta patilla y el GND de la toma |
<!-- /gen -->

- **Las dos resistencias hacen falta.** Sin ellas, un cargador con un cable de USB-C a USB-C no da corriente. Hay tomas que ya
  las traen: se sabe midiendo (punto 1).
- **Los hilos.** Los cuatro de un cable USB de datos caben en los agujeros. Lo normal es rojo para 5 V, negro para `GND`,
  blanco para `D−` y verde para `D+`, pero cambian de un cable a otro: **compruébalos uno por uno.** El rojo y el negro tienen
  que ser de 22 a 24 AWG. Suele ponerlo en la funda: `24AWG/2C` son los dos de corriente. Si son más finos, usa ese cable solo
  para los datos.
- **Los datos, solo a la principal, al 24 y al 25.** Los de la seguidora se quedan vacíos. Y **no al conector blanco `USB`,**
  aunque en él ponga lo mismo (`D- D+`): son otros.

1. **La toma sola, sin soldarla a las placas y sin enchufar.** Mide en ohmios: de `CC1` a `GND`, unos 5100; de `CC2` a `GND`, unos
   5100; y de `CC1` a `CC2`, unos 10 000.
   - Si no marca nada, tu toma no las trae: suelda una en cada CC, hasta `GND`, y mide otra vez.
   - Si entre las dos CC da casi 0, están unidas: cada una necesita su resistencia. Sepáralas y mide otra vez; si no puedes
     separarlas, usa otra toma.
2. Enchufa el cargador a la toma, con un cable de USB-C a USB-C. Entre `5V` y `GND` tiene que haber **entre 4,75 y 5,30 V**, sin
   signo menos. Dale la vuelta al enchufe y mide otra vez. Desenchufa. **Si no da eso en los dos sentidos, no la sueldes a las
   placas:** repasa las dos resistencias y, si sigue, pregunta.
3. **Todo desenchufado:** la toma, los USB-C y el cargador de los ventiladores. Suelda los cuatro hilos como dice la tabla. Los
   de datos, cortos y juntos. En `VSYS` y `GND` ya está el hilo del paso A: si el nuevo no cabe, no lo fuerces. Corta el del
   paso A y une ahí los tres, con estaño y funda.
4. **Los ventiladores.** Quita su cable USB cortado. El rojo que iba a él va ahora al rojo de la toma, y el negro, al negro.
5. Mide otra vez, sin enchufar nada:

| Entre | Tiene que dar |
|---|---|
| `5V` de la toma y `VSYS` de cada placa | pita |
| `GND` de la toma y `GND` de cada placa | pita |
| `D−` y el 24 de la principal | pita |
| `D+` y el 25 de la principal | pita |
| `D−` y `D+` | no pita |
| `D−` o `D+`, con `5V`, con `GND` y con `3V3` | no pita |
| `5V` y cada CC | no pita |
| `5V` y `GND` | no pita seguido |
| `5V` y `3V3` de cada placa | no pita seguido |
| `5V` (punta roja) y `VBUS` de cada placa (punta negra) | no pita |

En todas, si una de las dos es `5V`, la punta roja va ahí.

**Si una sola no sale, no enchufes nada.** Busca la soldadura que falla y mide otra vez. Si no la encuentras, haz una foto y
pregunta.

**Aísla cada soldadura de la toma por separado,** con funda. `D−` y `D+` aguantan 3,3 V: si uno toca los 5 V, la placa se puede
estropear.

6. **Los USB-C de las dos placas, vacíos.** Enchufa el cargador a la toma. **Si algo se calienta o huele, desenchufa ya.** Repite
   la medida del punto 6 del paso A: si no da eso, desenchufa y pregunta.
7. Desenchufa el cargador, enchufa el ordenador a la toma y abre el panel con «Añadir por cable». En la lista del navegador
   suele llamarse «USB JTAG/serial debug unit». Si no sale ninguna placa, o el panel no la encuentra, desenchufa y mira que
   `D−` y `D+` no estén cambiados.

### Cuánta corriente

- **Hasta 1,8 A con las dos pantallas, y 2,1 A con los ventiladores.** Es una cuenta, sin medir: 2 × 0,9 = 1,8, y con
  2 × 0,15 de los ventiladores, 2,1. La [WiFi](../../firmware-p4/README.md#paso-12-sin-cable) pide más, y tampoco está medido.
- **Una batería o un cargador que dé 5 V y 3 A por una sola salida,** con un cable que los aguante.
- **Un ordenador o un móvil pueden quedarse cortos.** Un puerto USB 3 de los anchos da 0,9 A. Si la placa se reinicia y dice
  `bajón de tensión`, es eso: baja el brillo en el panel o usa un concentrador con su propio enchufe.

### Instalar el programa con las placas ya unidas

Enchufa **solo el USB-C de la placa que toque**: da corriente a las dos. La seguidora no se puede actualizar por la toma. La
principal, desde un ordenador, quizá sí, pero está sin probar en una placa: usa su USB-C.

## 5. Lo que todavía no se suelda

- **Los LEDs infrarrojos**, hasta que hayas comprobado la cámara: con la BerryBase, que no lleva filtro, basta con ver su imagen;
  con una que lo lleve, primero con el filtro y después sin él ([paso 8](../../firmware-p4/README.md#paso-8-la-cámara)). Van muy
  cerca del ojo y su luz no se ve:
  - A **3 cm o más del ojo**. **2 LEDs por cámara para empezar, y 4 como mucho.**
  - Solo de 850 nm, SMD 1206, sin lente: las cuentas son para ese LED y están en la
    [guía de las demás máscaras](../README.es.md), en «Luz infrarroja para la cámara». **Si el tuyo es otro, no lo pongas
    cerca del ojo y pregunta.** Sobre todo si es de los de 5 mm con lente.
  - A 3V3 y con una resistencia de 1 kΩ cada uno: nunca a 5 V, y nunca focos de visión nocturna.
  - Antes de acercar uno al ojo, mide su corriente: unos 2 mA.
- **Los pines 4 y 5 de la principal**: déjalos libres, son para el mando.

## Qué hace el programa de hoy

Con el cable y el puente puestos, la principal manda y la seguidora mueve su ojo a la vez que ella. Las dos placas ya se han
visto hablarse. Cómo encender las dos y qué tiene que decir cada una:
[paso 10 de la guía del primer día](../../firmware-p4/README.md#paso-10-la-segunda-placa). Si la línea «# …» de la principal
no dice «otra placa:», lleva un programa de antes, y cada placa mueve su ojo por su cuenta. El cable se puede soldar igual.

La parte de la cámara está escrita, pero sin probar en una placa. Si la línea «# …» de la tuya no dice «cámara:», lleva un
programa de antes.

### Tocar los ojos y el modo foto

No hay nada que soldar ni que enchufar: el táctil va en la propia pantalla, por su cinta. **Sin probar en una placa.** Desde
el programa 0.25.0, en cualquiera de los dos ojos (izquierda y derecha, vistas desde fuera):

- **Deslizar un dedo a la izquierda:** la expresión siguiente, en los dos ojos. **A la derecha:** la anterior.
- **Dejar el dedo o la mano:** ese ojo se cierra, y se abre al soltar.
- **Un toque corto con dos dedos:** entra o sale del **modo foto**: ojos abiertos, sin parpadear y mirando al frente.

Cada gesto se apaga por separado en la app, pestaña «Movimiento» → «Tocar los ojos». El modo foto también tiene su botón en
«Ojos». El táctil nota la piel, no una pata de peluche. Cómo probarlo y qué hacer si algo falla:
[paso 14 de la guía del primer día](../../firmware-p4/README.md#paso-14-tocar-los-ojos-y-el-modo-foto). Si la línea «# …» de la
tuya no dice «táctil:», lleva un programa de antes.

Los datos por la toma aparte y la WiFi están desde la versión 0.24.1. Los datos por la toma, vistos en una
placa de verdad con un ordenador (30-12-2026). Con una versión anterior, la toma da corriente, pero no datos.

Con una VPN en el móvil (Tailscale, por ejemplo), la app puede no llegar a la máscara por la WiFi: apágala, o deja Chameleon Eyes
fuera de ella. En Tailscale: toca tu foto → «App split tunneling» → modo excluir → marca Chameleon Eyes. Comprobado en un
móvil: así conecta con Tailscale encendido.

## De dónde salen los pines

Del [esquema eléctrico de Waveshare](https://files.waveshare.com/wiki/ESP32-P4-WIFI6/ESP32-P4-WIFI6.pdf) (regleta U10 y
conectores J1, J2 y P1), leído el 2026-12-27. Los dibujos y las tablas se generan de [`conexiones.json`](conexiones.json),
que se compara con el programa.
