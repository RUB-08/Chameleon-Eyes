# firmware-p4/ — la máscara grande (ESP32-P4)

Es el programa de la máscara grande: una placa **Waveshare ESP32-P4-WIFI6** por ojo, cada una con su
pantalla redonda de 4" (**Waveshare 4-DSI-TOUCH-C**).

> **Nada de esto se ha probado todavía en una placa.** Compila, y lo que se puede probar en un ordenador
> está probado en un ordenador. Lo que aquí pone «tiene que salir» es lo que dice el programa que hará, no
> algo que ya se haya visto.

**Hace falta la versión de la web que ya conoce esta placa:** si en
[«Instalar en la placa»](https://chameleoneyes.com/editor/instalar.html#p4) no está el botón «Ojos grandes
(ESP32-P4)», todavía no se ha publicado.

Lo que lleva esta parte (la A): **una** placa con su pantalla, el panel por USB, lo guardado, los dos
ventiladores y el sensor de aire. Lo que **no** lleva todavía: la cámara, la segunda placa, los mandos, la
WiFi y la pantalla táctil.

- [Parte 1. El primer día](#parte-1-el-primer-día): para quien monta. No hace falta saber programar.
- [Parte 2. Para quien programa](#parte-2-para-quien-programa): compilar, la tabla de fallos y lo que hay que
  medir.

---

# Parte 1. El primer día

Ve en orden y de paso en paso. No pases al siguiente hasta que el de ahora salga bien: así, si algo falla,
sabes qué ha sido. **Si ves algo que no está aquí, desenchufa, haz una foto o copia el texto, y pregunta.**

## Antes de tocar nada

1. **Desenchúfalo todo para conectar o quitar un cable.** El USB y cualquier otra fuente. La luz de encendido
   de la placa tiene que estar apagada.
2. **Mandan las letras impresas en la placa.** Dónde está cada pin lo enseñan
   [los dibujos de la guía de montaje](../hardware/p4/README.es.md), sacados del esquema oficial. Si en tu placa una letra
   no coincide con el dibujo, para y pregunta.
3. **Los 5 V de la placa, solo a la pantalla.** Los ventiladores llevan los suyos, de otra fuente.
4. **El sensor de aire, solo a 3,3 V.** Aguanta 3,6 V como mucho: con 5 V se estropea, y puede estropear la
   placa.
5. **Un ventilador nunca va directo a un pin.** Cada uno, con su transistor.
6. **Nunca juntes los 5 V de dos fuentes.** Las masas (GND), sí: todas unidas.
7. Trabaja sobre algo que no conduzca. La tapa de atrás de la pantalla es de aluminio: que no toque la placa.
8. Si algo quema, huele o suena raro, desenchufa primero y mira después.

## Qué hace falta

- La placa, la pantalla con su cinta y su cable de alimentación, el sensor BME680 y los dos ventiladores. Si la placa
  o el sensor traen los pines sin soldar, suéldalos antes de empezar.
- Un ordenador con Chrome o Edge y un cable USB-C **de datos**. No hay que instalar ningún programa.
- Un puerto USB 3 (dan hasta 0,9 A; los antiguos, 0,5) o un concentrador con su propio enchufe.
- Para **cada** ventilador: un transistor AO3400A, una plaquita adaptadora SOT-23 (el transistor mide 3 mm), un
  diodo (1N5819 o 1N4148), una resistencia de 100 Ω y otra de 10 kΩ.
- Para darles corriente: un cargador USB de los de enchufe ancho (USB-A) y un cable viejo de ese enchufe, que vas
  a cortar.
- Soldador, estaño, cables Dupont hembra, cinta aislante y dos clemas o dos trocitos de placa perforada.
- Un multímetro con continuidad (el pitido), voltios de continua y prueba de diodos.

## Paso 1. Instalar el programa

La placa sola: ni la pantalla, ni el sensor, ni los ventiladores.

1. Enchufa la placa por su USB-C. Se enciende su luz.
2. En Chrome o Edge, abre <https://chameleoneyes.com/editor/instalar.html#p4>. Tiene que estar elegido «Ojos
   grandes (ESP32-P4)».
3. Pulsa «Conectar e instalar» y elige la placa en la lista. Suele llevar «CH343» o «Serial» en el nombre.
4. Espera sin desenchufar. Tarda menos de un minuto y tiene que acabar en «Instalado».
5. Apunta lo que pone en «Tu placa: ESP32-P4 v…». Es la versión del chip.

La página mira el chip, elige el archivo, comprueba lo que ha escrito y no toca lo guardado. **Instala así cada
placa que tengas:** pueden no llevar la misma versión.

| Si… | Haz |
|---|---|
| No se enciende la luz, o la placa no sale en la lista | Prueba otro cable (muchos solo cargan) y otro enchufe. Si sigue sin salir, instala el controlador de WCH, [`CH343SER.EXE`](https://www.wch-ic.com/downloads/CH343SER_EXE.html). |
| Dice «La placa no responde» | Mantén pulsado el botón BOOT, pulsa otra vez «Conectar e instalar» y no lo sueltes hasta que salga el porcentaje. |
| Dice que no trae un firmware para tu versión del chip, o que la memoria de la placa no contesta | No se ha instalado nada. Para y pregunta. |
| Dice otra cosa | Haz lo que diga la página. |

## Paso 2. La línea «# …»

La placa cuenta cómo está en una línea que escribe cada 5 segundos. Se lee con una página de Google, en inglés:
aquí, **el visor**.

1. Cierra la página de instalar. El cable solo lo puede usar una página a la vez.
2. Abre <https://googlechromelabs.github.io/serial-terminal/>.
3. En «Baud rate» elige «Custom» y, en la casilla que sale al lado, escribe `2000000` (un 2 y seis ceros).
4. Marca «Convert EOL».
5. Pulsa «Connect» y elige la placa, la del «CH343».
6. Pulsa RESET en la placa. Tiene que salir el saludo:

   ```
   # Chameleon Eyes 0.21.0 en p4-a1b2c3 · chip v3.2 · arranque: corriente
   ```

   Antes puede salir `<ERROR: …>` o letras sin sentido: es el chip, que al encenderse habla a otra velocidad.
7. Espera 15 segundos. Con la placa sola, la línea es así (los números de la tuya serán otros):

   ```
   # p4-a1b2c3 · chip v3.2 · 0.0 fps · ojo 0.0 ms (RAM), ampliar 0.0, espera 32.9 · pantalla: no contesta (0x45) · aire: no contesta (0x76 ni 0x77) · placa: 45 °C · ventiladores: 100 % · guardado: bien · panel: no · RAM libre 60 KB, PSRAM 20000 KB · pila libre 20 KB
   ```

   Mira solo que «pantalla:», «aire:», «ventiladores:» y «guardado:» digan lo mismo que aquí. Los 10 primeros
   segundos, los ventiladores ponen `sin tomar`: también quiere decir a tope.
8. Pulsa «Disconnect».

| Si… | Haz |
|---|---|
| Dice `Failed to open` | La tiene otra página, la de instalar o el panel. Ciérrala y prueba otra vez. |
| No sale nada, o solo letras sin sentido | Mira que hayas puesto `2000000`. Si está bien, repite el paso 1. |
| Salen sin parar líneas que empiezan por `{` | Son para el panel, que se cerró sin soltar la placa. Pulsa RESET. |
| El saludo sale una y otra vez, o acaba en `(… seguidos…)` | Ve a [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |
| «guardado:» dice otra cosa | Míralo en la tabla del [paso 8](#paso-8-apagar-y-encender). |
| Dice `# Chameleon Eyes no puede arrancar` | Copia la línea entera y pregunta. |

Para preguntar, «Download output» guarda en un archivo todo lo que ha salido.

## Paso 3. El panel

1. En Chrome o Edge, abre <https://chameleoneyes.com/editor/mascaras.html>.
2. Pulsa «Añadir por cable» y elige la placa. No pide PIN: por el cable no hace falta.
3. Tienen que salir los dos ojos en «Vista previa». Es el dibujo del panel, no lo que hay en la placa.
4. Abre la pestaña «Ventilación». «Placa» tiene que dar una temperatura, y arriba tiene que poner «A tope: el
   sensor de aire no responde.» Todavía no hay sensor: es lo normal.

**Para pasar del panel al visor:** en «Mis dispositivos», pulsa «Máscara simulada». Así el panel suelta la
placa. Si cierras la pestaña sin más, la placa sigue mandándole cosas y la línea no se puede leer.

**Para volver al panel:** pulsa «Disconnect» en el visor y, en el panel, otra vez «Añadir por cable». Lo mismo si has
desenchufado la placa.

| Si dice… | Haz |
|---|---|
| «El puerto de la placa no se abre» | El visor o la página de instalar siguen con ella. Ciérralos. |
| «Esa placa no contesta como la de los ojos» | Repite el paso 1. Si sigue, copia lo que ponga debajo, en «Lo que ha dicho la placa», y pregunta. |
| «la máscara no ha contestado: prueba otra vez» | Hazlo. Si se repite, desenchufa la placa y vuelve a enchufarla. |
| «la placa se ha reiniciado (o el cable ha fallado)» | «Añadir por cable». Si se repite, ve a [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |

Deja siempre puesta «Vista previa». Con «Pantallas de la máscara», el cable va lleno y la línea «# …» no sale.

## Paso 4. Encontrar los pines

La placa sola. Aquí solo se mide.

Para no unir dos pines con la punta, pon un cable Dupont hembra en el pin (con la placa desenchufada) y mide en
su otra punta, sin que toque nada más.

1. **Masa.** Desenchufa la placa. Multímetro en continuidad. Busca dos pines con las letras `GND`, lejos uno
   de otro. Entre ellos tiene que pitar.
2. **5 V.** Enchufa la placa. Multímetro en voltios de continua. Punta negra en ese `GND`; punta roja en el
   pin `VSYS`, que es el de los 5 V. Tiene que dar **entre 4,75 y 5,30 V**, sin signo menos. Son
   los límites de la pantalla. Si da un poco menos, prueba otro cable USB u otro puerto.
3. **3,3 V.** Punta roja en el pin que pone `3V3`. Tiene que dar **entre 3,1 y 3,5 V**. Solo hay uno, y a su lado está
   `EN`, que **no** vale.
4. **Los demás.** Busca por sus letras los pines `20`, `21`, `22`, `23` y `31`. Mide el 20 y el 21: unos 3,3 V.
5. Desenchufa la placa. Marca con cinta de colores los pines de masa y de 3,3 V.
6. **Haz dos empalmes.** Del único pin de 3,3 V tienen que salir cuatro cables. Lleva un cable del pin a una clema
   o a un trocito de placa perforada, con sitio para esos cuatro. Haz otro igual desde un `GND`.
7. Mide en continuidad entre los dos empalmes: no tiene que pitar seguido. (Un pitido corto al tocar es normal.)
8. Enchufa la placa y mide los voltios entre los dos empalmes: entre 3,1 y 3,5. Desenchufa.

El pin 31 se queda vacío. Unido a masa le dice a la placa que es el otro ojo, y entonces no lleva ni los
ventiladores ni el sensor.

**Si una medida no sale, no conectes nada en ese pin.** Y si te faltan huecos de 3,3 V, no uses los pines de al
lado: arregla el empalme.

## Paso 5. El sensor de aire (BME680)

1. **Todo desenchufado.**
2. Conecta los cables por las letras de los dos lados:

   | Sensor | Placa |
   |---|---|
   | `VCC` (o `VIN`, `3V3`) | empalme de 3,3 V. **Nunca 5 V.** |
   | `GND` | empalme de `GND` |
   | `SDA` | pin 20 |
   | `SCL` | pin 21 |
   | `CS` (si lo tiene) | empalme de 3,3 V |
   | `SDO` (si lo tiene) | empalme de `GND` |

3. Mide en continuidad entre los dos empalmes: no tiene que pitar seguido.
4. Enchufa el USB. En el panel, «Añadir por cable» y pestaña «Ventilación»: a los pocos segundos, «Dentro» y «Humedad» tienen que dar
   números.
5. Échale el aliento. La humedad tiene que subir.

**Si sigue poniendo «el sensor de aire no responde»:** desenchufa y mira que `SDA` y `SCL` no estén cambiados, que
no haya cables sueltos y que `CS` vaya a 3,3 V.

**Si el sensor se calienta:** desenchufa ya. `VCC` y `GND` están cambiados, o le llegan 5 V.

Cuando lo montes en la máscara, ponlo cerca de la cara y lejos de las placas y las pantallas. Si no, mide el
calor de ellas.

## Paso 6. La pantalla

**Todo desenchufado.** Este es el paso en el que más se puede romper. Ve despacio.

### La cinta

1. La placa tiene dos conectores para cinta que se parecen: el de la pantalla (`DISPLAY`) y el de la cámara
   (`CAMERA`). Busca las letras. Es el **DISPLAY**.
2. Mide en continuidad entre los empalmes de 3,3 V y `GND`. No tiene que pitar seguido.
3. **El sentido de la cinta no está comprobado en esta placa.** Lo que se sabe:
   - Waveshare usa con esta pantalla una cinta de 22 contactos que llama «opposite direction» (sentido
     contrario). Entendemos que lleva los contactos en caras distintas en cada punta: míralo en la tuya.
   - En la pantalla, Waveshare dice: tira de la pestaña hacia delante, mete la cinta con los contactos hacia
     ti y vuelve a empujar la pestaña.
   - En los dos lados, los contactos de la cinta tienen que tocar los del conector. Mira dentro, con luz, en
     qué cara están.
4. Abre la pestaña de cada conector, mete la cinta recta y hasta el fondo, y cierra la pestaña. **Si no entra
   sola, no la fuerces.** No la dobles.
5. **Mide otra vez entre 3,3 V y `GND`.** Si ahora pita seguido, la cinta está al revés: según el esquema, en
   una punta lleva los 3,3 V y en la otra, masa. Quítala y no enchufes nada.

**Si no tienes claro el sentido, no enchufes.** Haz una foto de cada conector con la cinta puesta y pregunta.

### Los 5 V

6. En la caja de la pantalla viene un cable con un enchufe de 2 y otro de 4. Pon el de 4 en el conector blanco de la
   placa, el que dice `USB` y lleva las letras `V D- D+ G`. **El de 2, de momento suelto.**
7. Mira que el hilo rojo quede en la `V` y el negro en la `G`. Si no es así, para y pregunta.
8. Enchufa el USB y mide en la punta suelta, con la roja en el hilo rojo: **entre 4,75 y 5,30 V**, sin signo menos.
   **Desenchufa el USB** y pon esa punta en la pantalla.
9. Última medida: entre `VSYS` y `GND`. No tiene que pitar seguido.
10. Mira que la tapa de la pantalla no toque la placa.

### Encender

11. Enchufa el USB. En pocos segundos tiene que verse un ojo, el izquierdo. **Si algo se calienta o huele,
    desenchufa ya.**
12. Abre el visor (paso 2, puntos 2 a 5). Tiene que decir `pantalla: bien (ID 93 65 04)`, con otros números o
    letras, o `pantalla: bien (sin ID)`. Y al principio de la línea, unos 33 `fps`.

**Al principio puede apagarse y encenderse sola,** con `se ha soltado` en la línea: un par de veces en 10 segundos,
o cada 5 segundos durante unos 3 minutos. Puede ser un cable flojo, o que esta pantalla no conteste como espera el
programa. Déjala 4 minutos. Si se queda encendida, sigue. Si no para, desenchufa, repasa la cinta y los 5 V y
prueba otra vez; si se repite, copia las líneas y pregunta.

**Si se ve el ojo pero la línea dice otra cosa** (`… 0x95 no es de fiar`, `… no confirma las órdenes`), funciona.
Cópiala y sigue. Si un día se queda a oscuras, desenchufa y vuelve a enchufar: puede que no note sola un corte. Con
`… se prueba cada minuto`, además, se apaga hasta 3 segundos cada minuto.

**Si no se ve nada:**

| «pantalla:» dice | Qué hacer (siempre desenchufando antes) |
|---|---|
| `bien` | Espera unos segundos y vuelve a enchufar. Si sigue igual, mira si el cristal da algo de luz, copia la línea y pregunta. |
| `no contesta (0x45)` | La cinta no hace contacto, está en el conector de la cámara o está al revés. Mira también los 5 V. |
| `no arranca (no atiende las órdenes: ¿le llegan los 5 V?)` | Mira los 5 V: el cable, el pin y la medida. |
| `no contesta a las órdenes; se prueba cada minuto (…)` | Lo mismo. Si los 5 V llegan tarde, puede tardar **alrededor de un minuto** en verse el ojo: espera antes de desenchufar. |
| `se ha soltado`, y no vuelve | La cinta o los 5 V. |
| `apagada tras 3 reinicios seguidos; …` | Ve a [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |
| `a oscuras` o `arrancando`, una línea tras otra, o cualquier otra cosa | Copia tres líneas seguidas y pregunta. |

No la dejes horas encendida si va mal. Waveshare avisa de que estar mucho tiempo sin corriente suficiente
puede estropear la pantalla para siempre.

### Comprobar la imagen

13. Vuelve al panel. Pestaña «Pantallas» → «Enseñar la carta de ajuste».
14. En la pantalla tiene que haber un triángulo **rojo arriba**, uno **verde a la derecha** y la letra **I**.

| Se ve | Qué es |
|---|---|
| El triángulo de arriba, azul | Rojo y azul cambiados. Apúntalo: se arregla en el programa. |
| Todo girado | Gira la imagen en la misma pestaña: «Giro». |
| La imagen se pone azul, parpadea o se desplaza | El chip no llega a tiempo a mandar la imagen. Mira que esté puesta «Vista previa». Si sigue, apunta si pasa siempre o solo a ratos, y qué hacías: se arregla en el programa. |

## Paso 7. Los ventiladores

### La fuente, antes de soldar nada

1. Corta el cable USB viejo y quédate con la mitad del enchufe ancho. Pela un poco el hilo rojo y el negro. Tapa
   los demás con cinta, cada uno por su lado.
2. Pega los dos hilos a la mesa, separados. Enchufa **solo el cargador** y mide entre ellos, en voltios de continua:
   **entre 4,75 y 5,30 V**. Si sale con signo menos, cambia las puntas de sitio.
3. Sin signo menos, el hilo de la punta roja es el **+** y el otro, el **−**. Márcalos y desenchufa el cargador.

**Si no da eso, no lo uses:** prueba con otro cargador u otro cable.

### Los pines, sin ventiladores

4. La placa, por USB. Panel → «Ventilación» → «A mano» → «Velocidad» al 100 %. Entre el pin 22 y `GND` tiene que
   haber entre 3,1 y 3,5 V. En el 23, lo mismo.
5. Velocidad al 0 %: 0 V en los dos.

**Si no cambia, ese no es el pin.** No conectes nada en él.

### Montar uno

Primero uno solo. El segundo, cuando el primero vaya bien.

6. **Todo desenchufado**, también el cargador.
7. Suelda el transistor en su plaquita. Visto desde arriba, con la pata que está sola hacia arriba:

   ```
        D (al ventilador)
      ┌─┴─┐
      └┬─┬┘
       G S (a masa)
   ```

   Con la continuidad, mira a qué agujero de la plaquita va cada pata.
8. Prueba el diodo antes de soldarlo. Multímetro en diodos, punta negra en el lado de la **raya** y roja en el otro:
   entre 0,1 y 0,8 (o entre 100 y 800, según el multímetro). Con las puntas al revés, nada (`OL` o `1`).
9. Suelda:

   | De | A |
   |---|---|
   | Rojo (+) del ventilador | **+** del cargador. No a la placa. |
   | Negro (−) del ventilador | `D` del transistor |
   | `S` del transistor | **−** del cargador |
   | ese mismo **−** | empalme de `GND` de la placa |
   | resistencia de 10 kΩ | de `G` al empalme de **3,3 V**. Nunca a 5 V. |
   | resistencia de 100 Ω | de `G` a un cable que **de momento se queda suelto** |
   | diodo | entre los dos cables del ventilador, con la **raya en el lado del +** |

   Mira dos veces la raya del diodo: al revés, hace un cortocircuito en cuanto el ventilador se enciende.
10. Mide en continuidad. El **+** no tiene que pitar seguido con nada: ni con el **−**, ni con el cable suelto, ni con
    el empalme de 3,3 V. Los dos empalmes, tampoco entre sí.

### Probarlo con el cable suelto

11. Enchufa el USB de la placa y después el cargador. El ventilador tiene que ir **a tope**. Es lo que se busca:
    si el pin se queda suelto, gira.
12. Mide entre el cable suelto y `GND`: **entre 3,1 y 3,5 V**.

**Si no gira, o si no da eso, ni más ni menos, no conectes el cable suelto a la placa.** Desenchufa las dos cosas y
repasa:

| Pasa | Mira |
|---|---|
| Más de 3,5 V | `G` toca el **+** del cargador, o la resistencia de 10 kΩ va ahí en vez de a los 3,3 V. |
| Cerca de 0 V | La resistencia de 10 kΩ no llega a los 3,3 V, o `G` toca `S`. |
| 3,3 V, pero no gira | El rojo y el negro del ventilador, `D`, `S` y el cable del **−** a `GND`. |
| El diodo o el transistor queman | La raya del diodo. |

### Conectarlo al pin

13. Desenchufa todo. El cable suelto, al pin 22.
14. Enchufa el USB y después el cargador. Panel → «Ventilación» → «A mano» → «Velocidad» al 100 %: va a tope.
15. Baja la velocidad poco a poco hasta el 0 %. Tiene que frenar y pararse. Apunta a cuánto deja de girar o empieza a
    zumbar.
16. Repite del 6 al 15 con el segundo ventilador, en el pin 23. Los dos van a la misma velocidad.

**Si no baja o no se para:** desenchufa. `D` y `S` están cambiadas, o el cable no está en el pin 22.

Esto es normal:

- Cada vez que enchufas la placa van a tope un momento.
- En «Automático», con menos de 28 °C dentro, se paran. Y si giran, nunca por debajo del 35 %: es una cifra puesta a
  ojo, que puedes cambiar en «Velocidad mínima».
- Con la placa sin corriente se paran, aunque el cargador siga puesto.

### Que giren cuando algo va mal

17. «A mano» → 0 %. Se paran.
18. Mantén pulsado RESET: tienen que ir a tope mientras lo tengas pulsado. Al soltarlo, la placa arranca en
    automático y el panel dice que se ha reiniciado.
19. Desenchufa todo, quita el cable `SDA` del sensor y vuelve a enchufar. Tienen que ir a tope y **no parar**.
    Desenchufa y vuelve a poner el cable.

**Si en el 18 no van a tope,** la resistencia de 10 kΩ no llega a los 3,3 V: no uses la máscara así. **Si en el 19 se
paran,** apúntalo y pregunta.

**Esto no prueba un cuelgue.** Si el programa se cuelga, hasta que la placa se reinicia sola (5 segundos) los
ventiladores siguen como estuvieran. Queda por probar (parte 2).

## Paso 8. Apagar y encender

1. En el panel, pestaña «Ojos» → «Brillo» → «Menos», dos veces.
2. Espera 10 segundos y pasa al visor (paso 3, «Para pasar del panel al visor»). Tiene que decir `guardado: bien`.
3. Desenchufa la placa, espera unos segundos y vuelve a enchufarla.
4. Vuelve al panel. El brillo tiene que seguir como lo dejaste.

Al subir un paquete, no la desenchufes hasta que el panel diga «Guardado: ya puedes desenchufarla» o la línea, `guardado: bien`.

| La línea dice | Qué hacer |
|---|---|
| `guardando…` | Está escribiendo. Espera. |
| `… (al arrancar no se podía leer y se ha borrado)` | Normal la primera vez, si la placa traía otro programa. Cualquier otro día, lo que hubiera se ha perdido: apúntalo. |
| `… (al arrancar, «…» no ha cabido o no se puede leer)` | Ese archivo no se ha cargado, pero no se ha borrado. Apunta cuál es y pregunta. |
| `sin guardar:` y el nombre de un archivo | No ha podido escribirlo. Lo intenta a los 10 segundos, a los 20, a los 40… Si sigue así al minuto, copia la línea y pregunta. |
| `sin guardar: la flash no se puede usar, …` | Desenchufa y vuelve a enchufar. Si se repite, [borra lo guardado](#borrar-lo-guardado). |
| `guardado: sin cargar tras 5 reinicios seguidos; …` | Sigue aquí abajo. |
| Otra cosa | Copia la línea y pregunta. |

## Si la placa se reinicia sola

Se nota en que el saludo vuelve a salir en el visor. Mira qué pone detrás de `arranque:`.

| Dice | Qué es |
|---|---|
| `corriente` | Se ha enchufado o se ha pulsado RESET. Puede que salga también al abrir o cerrar el visor o el panel: no se sabe. Si sale sin tocar nada, falla el cable o el enchufe. |
| `bajón de tensión` | No le llega bastante corriente. Prueba otro cable, y un puerto USB 3 o un concentrador con su enchufe. |
| `vigilante` o `fallo` | El programa se ha colgado o se ha roto. Copia el saludo y todo lo que haya justo antes. |

Si se cuelga varias veces seguidas, la placa deja de usar cosas para poder salir, y lo dice:

- **`3 seguidos`: la pantalla se queda apagada.** Desenchufa, repasa la cinta y los 5 V y prueba otra vez. Si se
  repite, desenchufa, quita la cinta y los 5 V de la pantalla y prueba sin ella. Si así va bien, pregunta.
- **`5 seguidos`: tampoco carga lo guardado,** ni guarda nada nuevo. No ha borrado nada. Desenchufa, quita la pantalla
  si aún está y prueba otra vez.
  - Si vuelve a llegar a 5 **y ahí deja de reiniciarse**, lo más probable es que la cuelgue algo que está guardado.
    Desenchufar no lo arregla, y volver a instalar tampoco: hay que borrarlo. Si has subido o cambiado un paquete hace
    poco, bórralo desde el panel: en «Paquetes» salen los que hay guardados sin cargar. Ese borrado sí se queda.
    Después, desenchufa y vuelve a enchufar. Si no es por un paquete, borra lo guardado, aquí abajo.
  - Si pasa de 5 y sigue, no es eso: pregunta. (A los 8 ni siquiera abre la flash, y desde el panel no se puede borrar. El
    panel lo dice: «ha arrancado sin poder abrir lo que tiene guardado».)

### Borrar lo guardado

Es el último recurso. Borra **los paquetes y todos los ajustes**, sin vuelta atrás. El programa se queda.

La web todavía no tiene un botón para esto: hay que hacerlo con Python. Si no lo ves claro, deja la placa
desenchufada y pregunta: no se estropea por esperar. En Windows:

1. Instala [Python](https://www.python.org/downloads/). Al instalarlo, marca «Add python.exe to PATH».
2. Cierra el visor y el panel, y enchufa la placa.
3. En el menú Inicio, escribe `powershell` y pulsa Intro. En esa ventana, escribe esto y pulsa Intro:

   ```
   python -m pip install "esptool==4.14.0"
   ```

4. Mira qué nombre tiene la placa. Busca el que diga `CH343` o `1A86`: será `COM5` o parecido.

   ```
   python -m serial.tools.list_ports -v
   ```

5. Borra, cambiando `COM5` por el tuyo. **Copia los números tal cual:** dicen qué trozo de la memoria se borra.

   ```
   python -m esptool --chip esp32p4 --port COM5 erase_region 0x420000 0x1000000
   ```

   Tiene que acabar en `Erase completed successfully`.
6. Desenchufa la placa y vuelve a enchufarla. Empieza como recién instalada.

**Si dice `Failed to connect`:** mantén pulsado BOOT, pulsa y suelta RESET, suelta BOOT y repite la orden.

## Lo que nos ayuda saber (si quieres)

Nada de esto hace falta para que la máscara funcione. Apunta lo que puedas:

- La versión del chip de cada placa, y la línea «# …» entera con todo conectado.
- La temperatura de «Placa» (pestaña «Ventilación») a los 10 minutos, sin ventiladores y con ellos. Los
  ventiladores empiezan a 60 °C: si en reposo los pasa, no pararían nunca.
- A qué velocidad se para o zumba cada ventilador.
- **Los 4 primeros minutos de la pantalla:** déjalos en el visor, pulsa «Download output» y guarda el archivo.
- **Si soltar la placa la reinicia:** con el ojo encendido, cierra la pestaña del panel. ¿Se apaga el ojo un momento
  y vuelve? ¿Y con «Disconnect», en el visor?
- **Lo que gasta,** si tienes un medidor USB para poner entre el ordenador y la placa: la placa sola, y con la
  pantalla y el brillo al 100 %.
- **Qué pasa sin los 5 V de la pantalla.** Es la **única** vez que se quita un cable con todo encendido: hazlo solo si
  lo ves claro.
  1. Con el ojo encendido y el visor abierto, saca del conector blanco de la placa el cable de corriente de la pantalla.
     Tira recto, sin tocar nada más. No quites la cinta.
  2. Mira dos líneas (unos 10 segundos) y apunta qué dice «pantalla:». Puede que siga diciendo `bien`: también es un
     dato.
  3. **Desenchufa el USB** y solo entonces vuelve a poner el cable. No la dejes así más tiempo.

## Para más adelante

Los LEDs infrarrojos son de la cámara (parte B). **No los conectes todavía.** Cuando toque: a 3,3 V, cada uno con su
resistencia de 1 kΩ. Nunca a 5 V: van junto al ojo, y la cuenta de que su luz no hace daño está hecha para 3,3 V.

---

# Parte 2. Para quien programa

En el repositorio público solo está esta guía: el código va en el zip de cada versión.

## Compilar

```sh
PROYECTO=firmware-p4 ./dev-idf ./compilar.sh
```

Usa ESP-IDF 5.5.7 (los demás firmwares siguen con la 5.4.2, que no vale para los chips v3.x). Compila las dos
versiones, mira la pila de cada tarea con `tools/check_pila.py`, comprueba que el arranque suelta los
ventiladores y que el `.bin` no llega a lo guardado, y deja:

| Archivo, en `firmware-p4/build/` | Chip |
|---|---|
| `chameleon-eyes-p4-v1.bin` | v1.0 a v1.99 |
| `chameleon-eyes-p4-v3.bin` | v3.0 a v3.99 |

No hay un archivo que valga para los dos chips. Para los dos ojos sí: el programa es el mismo, y un puente entre
GPIO31 y masa dice cuál es la seguidora (el ojo derecho).

`tools/editor.sh` deja la web en `editor/dist`, con los dos archivos al lado (y los de las otras placas: si alguno no sale
del código de ahora, se para y dice qué compilar). Las pruebas de PC
(`firmware-p4/tests/`) van con las demás: `./dev ctest --preset pc`.

## Instalar y mirar sin la web publicada

La web, desde este ordenador (el navegador solo deja usar el USB en `https://` o en `localhost`):

```sh
python3 -m http.server -d editor/dist 8000    # http://localhost:8000/instalar.html#p4 y /mascaras.html
```

Sin navegador (en Linux la placa sale como `/dev/ttyACM0` o parecido):

```sh
esptool.py --chip esp32p4 chip_id                                             # primero, la versión
esptool.py --chip esp32p4 write_flash 0x0 chameleon-eyes-p4-v3.bin            # el de ESA versión
python3 -m serial.tools.miniterm /dev/ttyACM0 2000000                         # la línea «# …»
```

**esptool no protege de equivocarse de archivo.** Solo se niega si la imagen incompatible va en `0x2000`, la
dirección del arranque. Nuestro `.bin` se escribe en `0x0` y empieza con relleno: no lo reconoce como imagen
y no dice nada (comprobado con esptool 4.14.0 y un chip de mentira, con los dos archivos y las dos versiones).
Escribiendo los trozos por separado (`build/v3/flash_args`) sí se niega. `--force`, nunca. La página sí mira la
versión antes de escribir.

Ninguna de las dos formas toca lo guardado: la partición `guardado`, 16 MB desde `0x420000` (`partitions.csv`). La
orden para borrarla está en la parte 1, [«Borrar lo guardado»](#borrar-lo-guardado). Si la partición está estropeada,
el programa no la formatea por su cuenta cuando no ha podido leerla.

## Pines

Los de `boards/p4_round4c_x2.h`:

| Para qué | GPIO |
|---|---|
| Luz de la pantalla (y, en la parte B, órdenes de la cámara): I²C 0 | 7 (SDA), 8 (SCL). Van por la cinta. |
| Sensor de aire: I²C 1 | 20 (SDA), 21 (SCL) |
| Ventiladores | 22 y 23 |
| Cable entre placas (sin usar) | 28 (TX), 29 (RX) |
| Puente de la seguidora, a masa | 31 |
| Panel, por el CH343: UART0 a 2 000 000 baudios | 37 (TX), 38 (RX) |

## Lo que dice al arrancar

El saludo acaba en `arranque:` y la causa. Después, si algo ha ido mal, una línea por cada cosa.

| Dice | Qué es |
|---|---|
| `arranque: corriente` | Se ha enchufado **o se ha pulsado RST**. Este chip no los distingue: `arranque: botón` no puede salir. |
| `arranque: vigilante` | Un cuelgue: la tarea principal ha estado 5 s sin dar una vuelta. |
| `arranque: fallo` | El programa se ha roto. Lo que lo explica sale justo antes por el mismo cable: cópialo. |
| `arranque: bajón de tensión` | La fuente o el cable no dan bastante. No suma en la cuenta de reinicios ni la borra. |
| `arranque: programa`, `otra` | Un reinicio pedido por el programa, o algo sin clasificar. |
| `(2 seguidos)`, `(3 seguidos: …)`, `(5 seguidos: …)` | Reinicios seguidos por «vigilante» o «fallo» (`firmware/shared/eyes_saved/restarts.h`). Desde 3 no se enciende la pantalla; desde 5 no se toca su bus ni se carga lo guardado, pero se abre para poder borrar un paquete desde el panel; desde 8, ni se abre. Vuelve a cero con un minuto de vueltas buenas, al enchufarla y con RST. |
| `# Chameleon Eyes no puede arrancar: … (…)` | Falta algo imprescindible. Lo repite cada segundo y no sigue. Si pregunta por la PSRAM, `CONFIG_SPIRAM_SPEED_80M` sirve para descartar que sea su velocidad (va a 200 MHz). |
| `# vigilante: no arranca (…)` | Sin vigilante: si se cuelga, no se reinicia sola. |
| `# memoria: no se ha podido apartar la RAM interna de reserva (…)` | Sigue, pero encender otra vez la pantalla puede fallar. |
| `# pantalla: no se puede preparar (…)` | Falla el I²C, el regulador del DSI o el ampliador. No se vuelve a probar hasta reiniciar. |
| `# flash: lo guardado no se podía leer y se ha borrado` | Normal la primera vez si la placa traía otro programa. |
| `# flash: no se puede usar; lo que cambies se perderá al apagar` | No se ha podido leer ni preparar. Ver «Borrar lo guardado». |
| `# flash: no hay memoria para la tarea que guarda; …` | Se ha cargado, pero nada de esa sesión se guarda. |
| `# flash: lo guardado se queda sin cargar tras 5 reinicios seguidos; …` | No se ha cargado nada. Desde el panel se puede borrar un paquete, si no son ya 8. |
| `# flash: «…» no ha cabido o no se puede leer` | Se salta ese archivo y no se borra. En memoria caben 4 MB. |
| `# sensores: no arrancan; los ventiladores irán a tope` | No hay memoria para su tarea. |

Tras un mal reinicio, la primera línea «# …» sale al segundo y la pantalla espera a que haya salido.

## Tabla de fallos

| Qué pasa | Qué mirar |
|---|---|
| `pantalla: no contesta (0x45)` | No llega el I²C de la cinta (cinta, conector o sentido), o esa parte de la pantalla no tiene corriente. Se pregunta cada 5 s. |
| `pantalla: arrancando` | Los pasos de encenderla, algo menos de 1,5 s. Si sale siempre, algo la hace volver a empezar. |
| `pantalla: a oscuras (…)` y no pasa de ahí | Hay barridos (sin ellos pasaría a «sin vídeo»), pero no llega el primer ojo o falla la orden de la luz (0x96). |
| `pantalla: no arranca (…)` | El paréntesis dice el paso. `DSI: …`, el controlador; `no atiende las órdenes: ¿le llegan los 5 V?`, el cristal no confirma; `no salen las órdenes`, la cola del DSI atascada; `vídeo: …`, al empezar los barridos. Se repite cada 5 s. |
| `pantalla: no contesta a las órdenes; se prueba cada minuto (…)` | Nunca ha confirmado nada ni ha dado su identificador. O funciona así, o le faltan los 5 V. Cada minuto se apaga menos de 3 s para probar otra vez: si los 5 V llegan tarde, tarda hasta eso en encenderse. |
| `pantalla: encendida, pero no confirma las órdenes (ID …)` | Da su identificador y no confirma. Si se ve bien, déjalo. |
| `pantalla: se ha soltado` | Ha dejado de contestar, o 0x95 ya no dice 0x17: cinta, corte de corriente, o que ese registro cambia solo con la luz dada. Vuelve a encenderla a los 5 s de la vez anterior. |
| `… pero sin vigilar su corriente: 0x95 no es de fiar` | Ese registro no sirve para notar un corte, y se ha dejado de mirar hasta apagar la placa: tras 2 arranques malos si nunca dijo 0x17, tras 40 (unos 3 minutos) si alguna vez lo dijo. |
| `se ha soltado` cada 5 s, sin parar nunca | 0x95 dice 0x17 al dar la luz y cambia pasado casi medio segundo (`screen_boot.h`, `Proof`). Es el caso que no se corta solo. |
| `pantalla: se ha quedado sin vídeo` | Un segundo sin barridos. Vuelve a empezar sola. |
| `pantalla: apagada tras 3 reinicios seguidos; …` | Ver «Lo que dice al arrancar». |
| `pantalla: aún sin encender` | Solo en la primera línea tras un mal reinicio. |
| `(sin ID)` | No ha dado su identificador (orden 0x04). No impide nada. |
| Hay luz, pero no se ve nada | `kDpiMhz = 80`, el reloj de Waveshare. 40 no está probado en esta pantalla. |
| Imagen azul, desplazada o que parpadea | Al DSI no le llegan los píxeles a tiempo desde la PSRAM. Prueba en este orden: «Vista previa» en el panel; `kDpiMhz = 30` (49 Hz; tiene que dividir a 240); y, solo en los chips v3.x, `CONFIG_SPIRAM_SPEED_250M`. |
| Rojo y azul cambiados | `kBgr = true`. |
| Imagen girada | Pestaña «Pantallas» del panel. No se toca el código. |
| Menos de 30 `fps` | Lo esperado son 32,9: un ojo cada dos barridos de 65,8 Hz. Si «ojo» más «ampliar» pasan de 30 ms, ahí está. Si no, algo entretiene el bucle. |
| `(PSRAM)` en vez de `(RAM)` | El dibujo no ha cabido en la RAM interna y va más lento. No debería pasar en ninguna de las dos versiones. |
| `aire: no contesta (0x76 ni 0x77)` | Cables, 3V3, `CS` a 3V3. Si no, «Lo que hay que mirar», más abajo. |
| `placa: sin medida` | El sensor de dentro del chip. A los 10 s, los ventiladores a tope. |
| `ventiladores: sin tomar` | Los pines siguen sueltos, a tope. Es lo normal hasta que hay medidas (10 s si no contesta el sensor de aire) y siempre en la seguidora. Si sigue, no se ha podido poner el PWM: se vuelve a probar en cada vuelta. |
| Los ventiladores no paran nunca | ¿Contesta el sensor de aire? ¿Pasa «placa:» de 60 °C? |
| `guardando…` | Se está escribiendo un paquete, o un ajuste que lleva más de 2 s. Un apagón a medias no rompe el archivo anterior, pero el cambio se pierde. |
| `sin guardar: …` y un archivo | Ese no se ha podido escribir. Se repite cada 10 s. |
| `sin guardar: la flash no se puede usar, …` | Ver «Borrar lo guardado». |
| La línea «# …» no sale | Con «Pantallas de la máscara» no cabe entre mensaje y mensaje. Cerrar la pestaña del panel no la suelta: hay que elegir otra máscara, o RST. |
| El panel dice que la placa no contesta | Un panel de antes de esta versión (abre a 115 200), otro CH34x, o el archivo del otro chip. |
| El panel dice que el puerto no se abre | Lo tiene otra página u otro programa. |
| El panel dice «la máscara no ha contestado» | 20 s sin respuesta. También puede salir al bajar un paquete de más de 3 MB, sin que pase nada. |
| El panel dice que la placa se ha reiniciado | Mira `arranque:` en el saludo siguiente. |

## Lo que hay que mirar en cuanto haya una placa

Nada de esto tiene una orden en el programa. Lo marcado con (P) necesita una compilación de prueba.

1. **El instalador:** que entre en modo de descarga por el CH343 y vuelva solo, que encienda la flash de los chips
   v3.1 y v3.2, y el nombre que le da Windows al puerto.
2. **La versión del chip,** y que el saludo diga la misma que la página.
3. **La memoria:** «RAM libre» en el primer arranque. Tiene que pasar de los 32 KB de la reserva.
4. **Que no se pierdan mensajes** a 2 000 000 baudios: cambiar de paquete y subir uno grande, con la pantalla
   encendida.
5. **Los tiempos** («ojo», «ampliar», fps), en reposo y al guardar, y la temperatura del chip.
6. **0x95 (P).** Leerlo con la luz apagada y a los 0, 0,5, 1, 5 y 10 s de darla. Si siempre dice 0x17, la vigilancia
   vale como está. Si no, hay que cambiarla.
7. **Quitarle solo los 5 V a la pantalla** en marcha (parte 1, «Lo que nos ayuda saber»): ¿cambia la línea? Por la
   cinta también van 3,3 V: puede que 0x45 siga contestando sin los 5 V, y no se sabe.
8. **El cuelgue y los ventiladores (P).** «A mano» al 0 %, un bucle sin fin en la tarea principal, y ver que a
   los 5 s la placa se reinicia (`arranque: vigilante`) y los ventiladores van a tope **desde que empieza el
   arranque**. El botón RST no lo prueba: reinicia el chip entero y suelta los pines él solo. El vigilante, no:
   los suelta el programa (`bootloader_components/fan_pins`).
9. **La cuenta de reinicios (P).** Dos cuelgues seguidos: el segundo saludo tiene que decir `(2 seguidos)`. ESP-IDF
   no prueba esa memoria en la P4. Con tres, la pantalla se queda apagada hasta desenchufar o RST. Y tras uno, que
   la pantalla vuelva a encenderse.
10. **Si abrir o cerrar el puerto reinicia la placa:** según el esquema, las líneas RTS y DTR del CH343 llegan al
    reinicio y a BOOT.
11. **BME680, el aviso de medida nueva (P).** Leer 0x1D justo después de mandarle medir: ¿se borra el bit 7? Si
    se borra, no hay que hacer nada. Si no, un sensor que contesta pero ya no mide daría siempre lo mismo sin
    que se note.
12. **Los ventiladores a 25 kHz:** si se regulan mal, probar frecuencias más bajas (`kHz` en `main/fans.cpp`). Y
    cuánto tardan en dejar de ir a tope al enchufar, con el sensor puesto.
13. **El consumo,** antes de elegir fusible y batería. Lo que se sabe, a 5 V:

    | Pieza | Corriente | De dónde sale |
    |---|---|---|
    | Pantalla | 0,3 A como mínimo | Waveshare. No dice el máximo. |
    | Dos ventiladores | 0,3 A (0,15 cada uno) | Lo que anuncia el vendedor. Al arrancar puede ser más. |
    | Placa | **no se sabe** | Hay que medirla. |
