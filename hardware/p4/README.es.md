# Ojos grandes: cómo montar y soldar las dos placas

[English](README.md) · [Guía de las demás máscaras](../README.es.md)

Para la máscara de dos ojos grandes: 2 × **Waveshare ESP32-P4-WIFI6** y 2 × pantalla redonda de 4"
**Waveshare 4-DSI-TOUCH-C**. Una placa es la **principal** (el ojo izquierdo, visto desde fuera, mirando a la
máscara de frente) y la otra, la **seguidora** (el ojo derecho). Las dos llevan el mismo programa.

> **Aún sin probar en una placa.** Los pines salen del esquema eléctrico oficial, comparado con la foto de Waveshare y
> con el programa. Si en tu placa una letra no coincide con el dibujo, manda la placa: para y pregunta.

## Antes de soldar: prueba cada placa

Una placa soldada no se suele poder devolver. Con cada una, y sin soldar nada:

1. Enchúfala sola y pulsa «Conectar e instalar» en
   [«Instalar en la placa»](https://chameleoneyes.com/editor/instalar.html#p4). Apunta la versión del chip que diga.
2. Desenchúfala, ponle su pantalla ([punto 2](#2-la-pantalla-y-la-cámara)) y vuelve a enchufarla. Tiene que verse un ojo.
3. Desenchúfala y repite con la otra.

Si algo falla, está explicado paso a paso en [la guía del primer día](../../firmware-p4/README.md).

## Qué se suelda y qué no

| Qué | Dónde | ¿Se suelda? |
|---|---|---|
| Puente entre 31 y GND | solo en la seguidora | sí |
| Cable de 3 hilos entre las placas | 28, 29 y GND de las dos | sí |
| Sensor de aire y ventiladores | solo en la principal, seis pines seguidos | sí |
| Pantallas y cámaras | los conectores de cada placa | no, se enchufan |
| Corriente | el USB-C de cada placa | no, se enchufa |

Hace falta: cable fino y flexible de varios colores (26 o 28 AWG), 2 resistencias de 1 kΩ, funda termorretráctil, un
multímetro y, para **cada** ventilador, un transistor AO3400A en una plaquita SOT-23, un diodo 1N5819 o 1N4148, una
resistencia de 100 Ω y otra de 10 kΩ.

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

1. **Todo desenchufado.** Pon las dos placas con el USB arriba y los conectores mirando hacia ti.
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
| 28 y 29, 28 y GND, 29 y GND, en cada placa | no pita |

## 2. La pantalla y la cámara

![La cinta de la pantalla, su cable de corriente y la cinta de la cámara](img/es/enchufes.svg)

Igual en las dos placas. Nada se suelda: la cinta de 22 pines y el cable de corriente vienen en la caja de la pantalla.

1. **El cable de corriente, primero solo en la placa.** Mira que el rojo quede en la **V** y el negro en la **G**. Enchufa
   el USB y mide en la otra punta: entre 4,75 y 5,30 V, sin signo menos. Desenchufa el USB y ponlo en la pantalla.
2. **La cinta, en `DISPLAY`.** Su sentido se comprueba con el multímetro antes de enchufar nada:
   [así](../../firmware-p4/README.md#la-cinta).
3. La tapa de la pantalla es de aluminio. Pon algo que no conduzca entre ella y la placa.

La cámara puede esperar: su programa está en camino. No le quites todavía el filtro infrarrojo.

## 3. El sensor y los ventiladores

![Los seis pines de la principal, los dos empalmes, el sensor y los dos ventiladores](img/es/tira.svg)

<!-- gen:tira -->
| Pin de la principal | Dónde está | Color | Adónde va |
|---|---|---|---|
| **3V3** | derecha, 5.º desde arriba | rojo | empalme de 3,3 V: `VCC` y `CS` del sensor, y las dos resistencias de 10 kΩ |
| **20** | derecha, 6.º desde arriba | morado | `SDA` del sensor |
| **21** | derecha, 7.º desde arriba | turquesa | `SCL` del sensor |
| **GND** | derecha, 8.º desde arriba | negro | empalme de GND: `GND` y `SDO` del sensor, los dos transistores y el negro de la batería |
| **22** | derecha, 9.º desde arriba | naranja | circuito del ventilador 1 |
| **23** | derecha, 10.º desde arriba | azul | circuito del ventilador 2 |
<!-- /gen -->

Haz los dos empalmes (3,3 V y GND) en un trocito de placa perforada. El sensor, **solo a 3,3 V**: con 5 V se rompe.

![El circuito de un ventilador](img/es/ventilador.svg)

Monta y prueba un ventilador antes de hacer el segundo:
[paso a paso, con lo que hay que medir](../../firmware-p4/README.md#paso-7-los-ventiladores).

## 4. La corriente

- **Cada placa, por su USB-C**, a una salida de la batería externa. Los ventiladores, a otra salida, con un cable USB
  cortado.
- **No sueldes 5 V a las placas** (`VBUS` y `VSYS` se quedan vacíos). Así nunca se juntan dos fuentes.
- Para usar el panel con el ordenador: saca de la batería el USB-C de la principal y enchúfalo al ordenador. Lo demás se
  queda como está.
- **Una batería que dé 3 A en total.** La cuenta, sin medir todavía: hasta 0,9 A por ojo y 0,15 A por ventilador, 2 × 0,9 +
  2 × 0,15 = 2,1 A.

## 5. Lo que todavía no se suelda

- **Los LEDs infrarrojos**, hasta que esté el programa de la cámara. Irán a 3V3 con una resistencia de 1 kΩ cada uno,
  nunca a 5 V.
- **Los pines 4 y 5 de la principal**: déjalos libres, son para el mando.

## Qué hace el programa de hoy

Cada placa mueve su ojo por su cuenta. El programa que las une por el cable está en camino, y será una actualización: el
cable ya se puede soldar.

## De dónde salen los pines

Del [esquema eléctrico de Waveshare](https://files.waveshare.com/wiki/ESP32-P4-WIFI6/ESP32-P4-WIFI6.pdf) (regleta U10 y
conectores J1, J2 y P1), leído el 2026-12-27. Los dibujos y las tablas se generan de [`conexiones.json`](conexiones.json),
que se compara con el programa.
