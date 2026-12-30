# firmware-p4/ — la máscara grande (ESP32-P4)

Es el programa de la máscara grande: una placa **Waveshare ESP32-P4-WIFI6** por ojo, cada una con su
pantalla redonda de 4" (**Waveshare 4-DSI-TOUCH-C**).

> **Ya visto en placas de verdad:** instalar el programa desde un ordenador y desde la app, el panel por el cable, las dos
> pantallas, las dos placas hablándose, y manejar la máscara con un móvil y la app, por el cable y por la WiFi (29-12-2026, con el
> programa que trae de fábrica la radio).
>
> **Sin probar en una placa:** el sensor de aire, los ventiladores, las cámaras, el táctil, el giroscopio, el enchufe único y que una
> placa actualice a la otra. En esos pasos, «tiene que salir» es lo que dice el programa que hará, no algo que ya se haya visto.

**Esta guía es para el programa 0.25.0 o posterior.** Tu versión sale en el saludo de la placa ([paso 2](#paso-2-la-línea--)).
Con uno anterior vale todo menos el [paso 13](#paso-13-el-giroscopio) y el [paso 14](#paso-14-tocar-los-ojos-y-el-modo-foto).
Para instalar desde el móvil hace falta la app 0.25.0 o posterior para poner la 0.25.0 (con la 0.24.3, «El último» es la 0.24.2, que no tiene los interruptores de los gestos): se instala primero la app y después las placas.

Lo que lleva: las **dos** placas, cada una con su pantalla y su cámara, unidas por un cable; el panel por USB, por la placa o por
una toma aparte; una red WiFi propia para el móvil; lo guardado, los dos ventiladores, el sensor de aire, el giroscopio, los gestos
en las pantallas (deslizar, dejar el dedo y tocar con dos) y el modo foto. Lo que **no** lleva todavía: los mandos.

- [Parte 1. El primer día](#parte-1-el-primer-día): para quien monta. No hace falta saber programar.
- [Parte 2. Para quien programa](#parte-2-para-quien-programa): compilar, la tabla de fallos y lo que hay que
  medir.

---

# Parte 1. El primer día

Ve en orden y de paso en paso. No pases al siguiente hasta que el de ahora salga bien: así, si algo falla,
sabes qué ha sido. **Si ves algo que no está aquí, desenchufa, haz una foto o copia el texto, y pregunta.**

## Antes de tocar nada

1. **Desenchúfalo todo para conectar o quitar un cable.** El USB-C y cualquier otra fuente. La luz de encendido
   de la placa tiene que estar apagada.
2. **Mandan las letras impresas en la placa.** Con el USB-C arriba, cada letra nombra **el agujero que tiene justo debajo**.
   Dónde está cada pin lo enseñan [los dibujos de la guía de montaje](../hardware/p4/README.es.md), sacados del esquema
   oficial. Si en tu placa una letra no coincide con el dibujo, para y pregunta.
3. **Los 5 V de la placa, solo a la pantalla.** Los ventiladores llevan los suyos, de otra fuente, hasta que montes la toma
   aparte ([paso 11](#paso-11-un-solo-enchufe)).
4. **El sensor de aire y el giroscopio, solo a 3,3 V.** Aguantan 3,6 V como mucho: con 5 V se estropean, y pueden estropear la
   placa.
5. **Un ventilador nunca va directo a un pin.** Cada uno, con su transistor.
6. **Nunca juntes los 5 V de dos fuentes.** Las masas (GND), sí: todas unidas. Por eso, cuando las dos placas compartan los
   5 V, se enchufa **un solo USB a la vez**.
7. Trabaja sobre algo que no conduzca. La tapa de atrás de la pantalla es de aluminio: que no toque la placa.
8. **Los LEDs infrarrojos de la cámara, lo último de todo,** y como dice el [paso 8](#paso-8-la-cámara). Van junto al
   ojo y su luz no se ve.
9. Si algo quema, huele o suena raro, desenchufa primero y mira después.

## Qué hace falta

- La placa, la pantalla con su cinta y su cable de alimentación, el sensor BME680, los dos ventiladores y, si lo vas a poner, el
  módulo BMI160 del giroscopio (paso 13). Si la placa
  o el sensor traen los pines sin soldar, suéldalos antes de empezar.
- Un ordenador con Chrome o Edge y un cable USB-C **de datos**. No hay que instalar ningún programa. Para instalar también
  vale un móvil Android con [la app](https://chameleoneyes.com/app/chameleon-eyes.apk), pero algunos pasos de esta guía piden
  el ordenador.
- Un puerto USB 3 (dan hasta 0,9 A; los antiguos, 0,5) o un concentrador con su propio enchufe.
- Para **cada** ventilador: un transistor AO3400A, una plaquita adaptadora SOT-23 (el transistor mide 3 mm), un
  diodo (1N5819 o 1N4148), una resistencia de 100 Ω y otra de 10 kΩ.
- Para darles corriente: un cargador USB de los de enchufe ancho (USB-A) y un cable viejo de ese enchufe, que vas
  a cortar.
- Para el enchufe único: hilo rojo y negro de 22 a 24 AWG, un cargador USB-C de 5 V y 3 A y, si quieres la toma aparte, lo que
  dice [la guía de montaje](../hardware/p4/README.es.md#qué-se-suelda-y-qué-no).
- Soldador, estaño, cables Dupont hembra, cinta aislante y dos clemas o dos trocitos de placa perforada.
- Un multímetro con continuidad (el pitido), voltios de continua y prueba de diodos. Para los LEDs de la cámara, también
  ohmios y miliamperios (`mA`) de continua.
- Para la cámara: la **BerryBase RPIZ-CAM-NO** (una OV5647 sin filtro de infrarrojos, de 6 cm en total, con su cinta de 22 contactos, que va
  directa a `CAMERA`) o, si es otra OV5647 con filtro, la cinta de cámara de la Raspberry Pi 5 (de 22 a 15 pines). Y un mando de la tele. Y para el
  final, LEDs infrarrojos de 850 nm, SMD 1206 y sin lente, con una resistencia de 1 kΩ para cada uno.

## Paso 1. Instalar el programa

La placa sola: ni la pantalla, ni la cámara, ni el sensor, ni los ventiladores.

La página mira el chip, elige el archivo, comprueba lo que ha escrito y no toca lo guardado. **Instala así cada
placa que tengas:** pueden no llevar la misma versión del chip.

**Si vuelves aquí con la máscara ya montada y con un solo enchufe,** quita antes la batería o el cable de la toma: un solo USB a la
vez.

### Con un ordenador

1. Enchufa la placa por su USB-C. Se enciende su luz.
2. En Chrome o Edge, abre <https://chameleoneyes.com/editor/instalar.html#p4>. Tiene que estar elegido «Ojos
   grandes (ESP32-P4)».
3. Pulsa «Conectar e instalar» y elige la placa en la lista. Suele llevar «CH343» o «Serial» en el nombre.
4. Espera sin desenchufar. Tarda uno o dos minutos y tiene que acabar en «Instalado».
5. Apunta lo que pone en «Tu placa: ESP32-P4 v…». Es la versión del chip.

| Si… | Haz |
|---|---|
| No se enciende la luz, o la placa no sale en la lista | Prueba otro cable (muchos solo cargan) y otro enchufe. Si sigue sin salir, instala el controlador de WCH, [`CH343SER.EXE`](https://www.wch-ic.com/downloads/CH343SER_EXE.html). |
| Dice «La placa no responde» | Mantén pulsado el botón BOOT, pulsa otra vez «Conectar e instalar» y no lo sueltes hasta que salga el porcentaje. |
| Dice que no trae un firmware para tu versión del chip, o que la memoria de la placa no contesta | No se ha instalado nada. Para y pregunta. |
| Dice otra cosa | Haz lo que diga la página. |

### Con el móvil

> **Funciona en placas de verdad** (29-12-2026): las dos, instaladas desde un móvil con la app 0.24.2.

Hace falta un móvil Android que admita aparatos por USB (OTG), la app 0.25.0 o posterior (para poner la 0.25.0; con la 0.24.3, «El último» es la 0.24.2 y no tiene los interruptores de los gestos; se instala primero la app) y un cable USB-C de datos. Se hace con
la app: el navegador del móvil solo llega a la placa en algunos.

1. Enchufa el móvil al **USB-C de la propia placa**, no a la toma aparte.
2. Si Android pregunta si se abre con Chameleon Eyes, acepta. La app va a «Máscaras».
3. Toca «Instalar o actualizar una placa». Está debajo de la lista o, si se ha abierto tu máscara, abajo en la pestaña
   «Máscara».
4. Toca «Ojos grandes (ESP32-P4)» y deja «El último». Si te han dado un archivo para probar, «Un archivo mío».
5. Toca «Conectar e instalar». Si Android pide permiso para usar la placa, acéptalo.
6. **Solo si te lo pide la pantalla:** mantén pulsado BOOT, pulsa y suelta RESET, y suelta BOOT. No toques nada en el móvil:
   sigue sola.
7. Espera a que ponga «Instalado»: uno o dos minutos. No salgas de la app ni desenchufes. Hasta que acabe, «Atrás» y los botones
   de arriba no responden: es a propósito.
8. Desenchufa, enchufa la otra placa y repite desde el punto 3.

| Si… | Haz |
|---|---|
| No ve ninguna placa | Prueba otro cable: muchos solo cargan. Hay móviles con los aparatos por USB (OTG) apagados en los ajustes. |
| Se corta a mitad, o el porcentaje se queda parado | No se ha estropeado. Desenchufa, vuelve a enchufar y toca otra vez «Conectar e instalar». Si se repite, el móvil no da bastante corriente: usa un adaptador con entrada de carga y su cargador puesto, o un ordenador. |
| Después de usar BOOT y RESET la placa se queda a oscuras | Desenchúfala y vuelve a enchufarla. |
| Dice que por esa toma no se puede | Estás en la toma aparte. Pasa el cable al USB-C de la placa y deja la toma vacía. |
| Quieres volver a una versión anterior | **Antes, deja los gestos y el modo foto como venían, y quita los botones con acción:** si los has cambiado, la 0.24.2 no entiende esos ajustes y arranca con los de serie (parpadeo, brillo, mirada, botones). Los diseños no se pierden. En el navegador del móvil, abre <https://chameleoneyes.com/editor/instalar.html#p4> y toca «Otra versión». Más abajo, en «Sin el navegador», descarga el archivo de tu chip (v1.x o v3.x). Luego, en la app, «Un archivo mío». |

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
   # Chameleon Eyes 0.25.0 en p4-a1b2c3 · chip v3.2 · arranque: corriente
   ```

   Antes puede salir `<ERROR: …>` o letras sin sentido: es el chip, que al encenderse habla a otra velocidad.
7. Espera 15 segundos. Con la placa sola, la línea es así (los números de la tuya serán otros):

   ```
   # p4-a1b2c3 · chip v3.2 · 0.0 fps · ojo 0.0 ms (RAM), ampliar 0.0, espera 32.9 · pantalla: no contesta (0x45) · cámara: no contesta (0x36) · táctil: no contesta · otra placa: no contesta · aire: no contesta (0x76 ni 0x77) · giroscopio: no contesta · placa: 45 °C · ventiladores: 100 % · guardado: bien · panel: no · RAM libre 60 KB, PSRAM 20000 KB · pila libre 20 KB
   ```

   Mira solo que «pantalla:», «cámara:», «táctil:», «otra placa:», «aire:», «giroscopio:», «ventiladores:» y «guardado:» digan
   lo mismo que aquí (sin la pantalla puesta, «táctil:» puede decir `sin mirar` unos segundos). Los
   10 primeros segundos, los ventiladores ponen `sin tomar`: también quiere decir a tope. Si no sale «cámara:», la placa
   lleva un programa de antes de la cámara: vale para todos los pasos menos el 8 y el 10. Si solo falta «otra placa:», para
   todos menos el 10. Si faltan «táctil:» y «giroscopio:», para todos menos el 13 y el 14.
8. Pulsa «Disconnect».

| Si… | Haz |
|---|---|
| Dice `Failed to open` | La tiene otra página, la de instalar o el panel. Ciérrala y prueba otra vez. |
| No sale nada, o solo letras sin sentido | Mira que hayas puesto `2000000`. Si está bien, repite el paso 1. |
| Salen sin parar líneas que empiezan por `{` | Son para el panel, que se cerró sin soltar la placa. Pulsa RESET. |
| El saludo sale una y otra vez, o acaba en `(… seguidos…)` | Ve a [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |
| «guardado:» dice otra cosa | Míralo en la tabla del [paso 9](#paso-9-apagar-y-encender). |
| Dice `# Chameleon Eyes no puede arrancar` | Copia la línea entera y pregunta. |

Para preguntar, «Download output» guarda en un archivo todo lo que ha salido.

**También se lee en el panel, y en el móvil es la única manera:** con la placa ya conectada por el cable (paso 3), pestaña
«Máscara» → «Datos de la placa». Salen la última línea y las de cuando algo falla, con un botón «Copiar». El saludo no sale
ahí, pero si la placa se ha reiniciado sola, la línea lo dice detrás del chip hasta que la desenchufas: `arranque: bajón de
tensión`.

## Paso 3. El panel

1. En Chrome o Edge, abre <https://chameleoneyes.com/editor/mascaras.html>.
2. Pulsa «Añadir por cable» y elige la placa. No pide PIN: por el cable no hace falta.
3. Tienen que salir los dos ojos en «Vista previa». Es el dibujo del panel, no lo que hay en la placa.
4. Abre la pestaña «Ventilación». «Placa» tiene que dar una temperatura, y arriba tiene que poner «A tope: el
   sensor de aire no responde.» Todavía no hay sensor: es lo normal.

Con una sola placa, el panel dice también «Otra placa: no está conectada» y, bajo la vista previa, «La placa del ojo derecho
no está conectada: aquí ves cómo se vería.» **Las dos cosas son normales** hasta el [paso 10](#paso-10-la-segunda-placa).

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

La placa sola. Aquí solo se mide. Con el USB-C arriba, **cada letra nombra el agujero que tiene justo debajo**.

Para no unir dos pines con la punta, pon un cable Dupont hembra en el pin (con la placa desenchufada) y mide en
su otra punta, sin que toque nada más.

1. **Masa.** Desenchufa la placa. Multímetro en continuidad. Busca dos pines con las letras `GND`, lejos uno
   de otro. Entre ellos tiene que pitar.
2. **5 V.** Enchufa la placa. Multímetro en voltios de continua. Punta negra en ese `GND`; punta roja en el
   pin `VSYS`, que es el de los 5 V. Tiene que dar **entre 4,75 y 5,30 V**, sin signo menos. Son
   los límites de la pantalla. Si da un poco menos, prueba otro cable USB-C u otro puerto.
3. **3,3 V.** Punta roja en el pin que pone `3V3`. Tiene que dar **entre 3,1 y 3,5 V**. Solo hay uno, y a su lado está
   `EN`, que **no** vale.
4. **Los demás.** Busca por sus letras los pines `20`, `21`, `22`, `23` y `31`. Mide el 20 y el 21: unos 3,3 V.
5. Desenchufa la placa. Marca con cinta de colores los pines de masa y de 3,3 V.
6. **Haz dos empalmes.** Del único pin de 3,3 V tienen que salir hasta seis cables: dos del sensor de aire, dos de las
   resistencias de los ventiladores y dos del giroscopio. Lleva un cable del pin a una clema
   o a un trocito de placa perforada, con sitio para esos seis y uno más: el de los LEDs de la cámara. Haz otro igual
   desde un `GND`.
7. Mide en continuidad entre los dos empalmes: no tiene que pitar seguido. (Un pitido corto al tocar es normal.)
8. Enchufa la placa y mide los voltios entre los dos empalmes: entre 3,1 y 3,5. Desenchufa.

El pin 31 se queda vacío. Unido a masa le dice a la placa que es la del ojo derecho, y entonces no lleva ni los
ventiladores ni el sensor. Eso se hace en el [paso 10](#paso-10-la-segunda-placa), y solo en esa.

**Si una medida no sale, no conectes nada en ese pin.** Y si te faltan huecos de 3,3 V, no uses los pines de al
lado: arregla el empalme.

## Paso 5. El sensor de aire (BME680)

> **Sin probar en una placa.**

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
4. Enchufa el USB-C. En el panel, «Añadir por cable» y pestaña «Ventilación»: a los pocos segundos, «Dentro» y «Humedad» tienen que dar
   números.
5. Échale el aliento. La humedad tiene que subir.

**Si sigue poniendo «el sensor de aire no responde»:** desenchufa y mira que `SDA` y `SCL` no estén cambiados, que
no haya cables sueltos y que `CS` vaya a 3,3 V.

**Si el sensor se calienta:** desenchufa ya. `VCC` y `GND` están cambiados, o le llegan 5 V.

Cuando lo montes en la máscara, ponlo cerca de la cara y lejos de las placas y las pantallas. Si no, mide el
calor de ellas.

El giroscopio comparte los hilos de este sensor y se monta después: [paso 13](#paso-13-el-giroscopio).

## Paso 6. La pantalla

**Todo desenchufado.** Este es el paso en el que más se puede romper. Ve despacio.

### La cinta

1. La placa tiene dos conectores para cinta que se parecen: el de la pantalla (`DISPLAY`) y el de la cámara
   (`CAMERA`). Busca las letras. Es el **DISPLAY**.
2. Mide en continuidad entre los empalmes de 3,3 V y `GND` (en una placa sin empalmes, entre sus pines `3V3` y `GND`).
   No tiene que pitar seguido.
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

La placa tiene dos conectores que se llaman USB. El **USB-C** es el de instalar el programa. El **blanco y pequeño**, que
dice `USB`, aquí solo da los 5 V a la pantalla. El cable de la pantalla **se enchufa** en el blanco: no se suelda.

6. En la caja de la pantalla viene un cable con un enchufe de 2 y otro de 4. Pon el de 4 en el conector blanco de la
   placa, el que dice `USB` y lleva las letras `V D- D+ G`. **El de 2, de momento suelto.**
7. Mira que el hilo rojo quede en la `V` y el negro en la `G`. Si no es así, para y pregunta.
8. Enchufa el USB-C y mide en la punta suelta, con la roja en el hilo rojo: **entre 4,75 y 5,30 V**, sin signo menos.
   **Desenchufa el USB-C** y pon esa punta en la pantalla.
9. Última medida: entre `VSYS` y `GND`. No tiene que pitar seguido.
10. Mira que la tapa de la pantalla no toque la placa.

### Encender

11. Enchufa el USB-C. En pocos segundos tiene que verse un ojo, el izquierdo. **Si algo se calienta o huele,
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

**Si se ve el ojo pero la línea dice** `bien, pero el I²C está atascado: ¿la cinta de la pantalla o la de la cámara?`, la placa no puede
hablar con la pantalla para saber cómo está ni para cambiarle el brillo. No se apaga por eso. Desenchufa y mira, por este
orden: el cable de los 5 V de la pantalla, su cinta y, si has puesto una cámara, la cinta de la cámara.

**Si no se ve nada:**

| «pantalla:» dice | Qué hacer (siempre desenchufando antes) |
|---|---|
| `bien` | Espera unos segundos y vuelve a enchufar. Si sigue igual, mira si el cristal da algo de luz, copia la línea y pregunta. |
| `no contesta (0x45)` | La cinta no hace contacto, está en el conector de la cámara o está al revés. Mira también los 5 V. |
| `no se puede preguntar: el I²C está atascado` | Mira, por este orden: el cable de los 5 V de la pantalla (el pin y la medida); su cinta, que esté recta y metida hasta el fondo; y, si has puesto una cámara, la cinta de la cámara. Si al quitar la cámara se arregla, era ella. |
| `a oscuras: el I²C está atascado, ¿la cinta de la pantalla o la de la cámara?` | Lo mismo, y en el mismo orden. |
| `bien, pero el I²C está atascado: ¿la cinta de la pantalla o la de la cámara?`, y no se ve el ojo | Lo mismo. Lo más probable es que a la pantalla no le lleguen los 5 V. |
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

> **Sin probar en una placa.** Aquí llevan sus 5 V de un cargador aparte. Cuando montes la toma ([paso 11](#paso-11-un-solo-enchufe)),
> los tomarán de ella.
>
> **¿Ya has montado la toma?** Entonces no uses el cargador aparte. Donde pone **+** y **−** del cargador, son el rojo y el negro
> de la toma, y se enchufa solo ella.

### La fuente, antes de soldar nada

1. Corta el cable USB viejo y quédate con la mitad del enchufe ancho. Pela un poco el hilo rojo y el negro. Tapa
   los demás con cinta, cada uno por su lado.
2. Pega los dos hilos a la mesa, separados. Enchufa **solo el cargador** y mide entre ellos, en voltios de continua:
   **entre 4,75 y 5,30 V**. Si sale con signo menos, cambia las puntas de sitio.
3. Sin signo menos, el hilo de la punta roja es el **+** y el otro, el **−**. Márcalos y desenchufa el cargador.

**Si no da eso, no lo uses:** prueba con otro cargador u otro cable.

### Los pines, sin ventiladores

4. La placa, por USB-C. Panel → «Ventilación» → «A mano» → «Velocidad» al 100 %. Entre el pin 22 y `GND` tiene que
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

11. Enchufa el USB-C de la placa y después el cargador. El ventilador tiene que ir **a tope**. Es lo que se busca:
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
14. Enchufa el USB-C y después el cargador. Panel → «Ventilación» → «A mano» → «Velocidad» al 100 %: va a tope.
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

## Paso 8. La cámara

> **Sin probar en una placa.** «Tiene que salir» es lo que hará el programa si todo va como esperamos. Si ves otra cosa, copia
> la línea y pregunta.

Empieza cuando la pantalla ya vaya bien. La cámara mira el ojo que tienes detrás de esa pantalla. Con ella, el ojo de la
máscara mira adonde miras tú.

> **¿Tu cámara lleva filtro?** La **BerryBase RPIZ-CAM-NO** es una OV5647 **sin filtro de infrarrojos**. Mide 6 cm en total y trae su cinta,
> con 22 contactos, que va directa de la cámara a `CAMERA`. Con ella:
> - **No hay nada que quitar:** sáltate el apartado «Quitar el filtro».
> - **No hace falta la cinta de la Raspberry Pi 5,** ni lo de sus dos extremos (el punto 4).
> - **Se sigue comprobando el sentido de los contactos antes de enchufar** (el punto 5).
> - **Va a 4 o 5 cm del ojo.** Su enfoque es fijo: la lente no se gira.
>
> Cualquier otra OV5647 lleva filtro y sigue todo lo de aquí.

Con una cámara con filtro, hazlo en este orden: **la cámara con su filtro, después sin él, y los LEDs al final.** Con la BerryBase,
**la cámara, y los LEDs al final.** Así, si algo falla, sabes qué es.

En la otra placa se hace igual, con su cámara y con el USB-C puesto en ella. Pero **antes de unirlas** (paso 10), porque
después el panel ya no abre la derecha, y solo hasta el punto 26. Ahora ajusta y calibra solo la izquierda. La derecha se
ajusta y se calibra con las dos unidas: lo que le pongas antes se pierde. Cómo se hace está en
[«La cámara derecha»](#la-cámara-derecha), en el paso 10.

La imagen de tu ojo solo va al panel, por los cables y mientras la miras. Ninguna placa la guarda.

### Enchufarla

Sin LEDs. Si la cámara trae filtro, **déjaselo puesto.**

1. **Todo desenchufado:** el USB-C y el cargador de los ventiladores. La cinta nunca se pone ni se quita con corriente.
2. Mide en continuidad entre los empalmes de 3,3 V y `GND` (en una placa sin empalmes, entre sus pines `3V3` y `GND`).
   No tiene que pitar seguido.
3. Busca el conector que dice **`CAMERA`**. El otro, `DISPLAY`, es el de la pantalla.
4. **BerryBase RPIZ-CAM-NO:** su cinta, de 22 contactos, va de la cámara a `CAMERA`, sin nada en medio. **Otra cámara:**
   la cinta es la de la Raspberry Pi 5. El extremo estrecho, de 22 contactos, va a la placa; el ancho, de 15, a la cámara.
5. **Mira los contactos,** las rayitas de metal de cada punta. Solo están en una cara, y esa cara tiene que tocar los
   contactos del conector. Mira dentro, con luz, en qué lado están: en esta placa no lo hemos comprobado, tampoco con la BerryBase.
6. Abre la pestaña de cada conector, mete la cinta recta y hasta el fondo, y cierra la pestaña. **Si no entra sola, no la
   fuerces.** No la dobles.
7. **Mide otra vez entre 3,3 V y `GND`.** No tiene que pitar seguido. Si pita, los 3,3 V dan a masa: quita la cinta, vuelve a
   ponerla recta y hasta el fondo, y mide otra vez. No le des la vuelta para probar. **Si vuelve a pitar, no enchufes nada:**
   haz una foto de cada conector con la cinta puesta y pregunta.

**Que no pite no demuestra que la cinta esté del lado bueno.** Solo dice que los 3,3 V no dan a masa. Si no tienes claro el
sentido, no enchufes: haz las fotos y pregunta.

### La línea

8. Enchufa el USB-C. El ojo de la pantalla tiene que salir como siempre. **Si algo se calienta o huele, desenchufa ya.**
   Si el ojo se mueve o se cierra solo, es normal hasta que calibres: con la cámara encima de la mesa, puede tomar por
   pupila cualquier mancha oscura.
9. Abre el visor (paso 2, puntos 2 a 5) y espera 15 segundos. Detrás de «pantalla:» tiene que decir algo así:

   ```
   cámara: bien (OV5647, 30.0 imágenes/s, 10.0 ms, ojo visto el 0 %)
   ```

   Las imágenes por segundo tienen que estar entre 28 y 32. Los otros dos números, de momento, dan igual.

| «cámara:» dice | Qué hacer (siempre desenchufando antes de tocar nada) |
|---|---|
| No sale «cámara:» en la línea | La placa lleva un programa de antes. Repite el [paso 1](#paso-1-instalar-el-programa). Si sigue sin salir, el de la cámara aún no se ha publicado. |
| `esperando a la pantalla` | Normal los 10 primeros segundos. Si sigue, copia la línea y pregunta. |
| `arrancando` | Normal en una línea. Si sale una tras otra, copia tres y pregunta. |
| `no contesta (0x36)` | La cinta. Mira que esté en `CAMERA`, recta, hasta el fondo en las dos puntas y con los contactos hacia su lado. |
| `contesta otra cosa (0x…)` | Hay algo enchufado que no es una OV5647. Copia el número y pregunta. |
| `contesta, pero no llegan imágenes` | La cinta, en las dos puntas. Si se repite, no es cosa tuya: copia la línea y pregunta. Se arregla en el programa. |
| `el I²C está atascado` | Mira, por este orden: el cable de los 5 V de la pantalla, su cinta y la cinta de la cámara. Si al quitar la cámara se arregla, era ella. |
| `colgada; desenchufa la placa` | Desenchufa y vuelve a enchufar. Si se repite, copia la línea y pregunta. |
| `apagada` | Desenchufa y vuelve a enchufar. Si sigue, pulsa RESET y busca, después del saludo, una línea que empiece por `# cámara:`. Es una de las tres de aquí abajo. |
| `bien`, pero con menos de 28 imágenes por segundo o más de 32 | Apúntalo y sigue. Se arregla en el programa. |

| Después del saludo dice | Qué hacer |
|---|---|
| `# cámara: apagada esta vez, por los reinicios seguidos; desenchufa la placa para volver a probarla` | Haz eso. Si se repite, ve a [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |
| `# cámara: no se usa, porque el I²C de la placa no ha arrancado` | Copia también la línea de antes y pregunta. |
| `# cámara: no hay memoria` | Copia la línea y pregunta. |

**La pantalla tiene que seguir funcionando aunque la cámara falle.** Si con la cámara puesta deja de verse el ojo o salen
franjas, desenchufa, quita la cinta de la cámara y prueba sin ella. Apunta qué ha pasado y pregunta.

### Ver la imagen

Con la luz normal de la habitación, y la cámara en la mesa. Si tu cámara lleva filtro, con el filtro puesto.

10. Vuelve al panel (paso 3, «Para volver al panel») y abre la pestaña «Seguimiento».
11. En «De dónde sale la imagen» tiene que estar elegida «La cámara de la máscara». Si pone «Cámaras de la
    máscara», púlsalo y espera unos segundos: el nombre cambia cuando la encuentra.
12. Tiene que salir una imagen en gris, pequeña, que cambia unas 4 veces por segundo.
13. Pasa la mano por delante: se tiene que ver. Tapa la lente: la imagen se tiene que poner negra.
14. Pon un papel con letras a la distancia a la que va a quedar tu ojo. **Con la BerryBase, a 4 o 5 cm:** su enfoque es fijo y no
    se gira la lente. Si salen borrosas, acércala o aléjala un poco, dentro de esos 4 o 5 cm, y apunta a qué distancia se ven mejor.
    **Otra cámara:** si salen borrosas, enfoca: la lente va a rosca. Gírala con los dedos, muy poco cada vez, mirando la imagen.
    Si no gira, no la fuerces y pregunta. Si no consigues que se lean, apunta a qué distancia se ven mejor y pregunta antes de
    quitar el filtro.
15. Apunta a la cámara con el mando de la tele y pulsa un botón. Con filtro, su luz **casi no se ve**. Con la BerryBase, que no
    lo lleva, ya se tiene que ver **un punto blanco muy claro**.

**«No veo la pupila» es normal todavía.** Sin LEDs, y con el filtro puesto si la cámara lo lleva, no dice nada de si la cámara va
bien.

| Si… | Haz |
|---|---|
| En lugar de la imagen sale un aviso | Haz lo que diga, y mira «cámara:» en la línea. |
| Solo pone que las medidas llegan por el cable de sus cámaras | El panel no ha encontrado la cámara. Mira «cámara:» en la línea. |
| La imagen sale a franjas o cortada | Pulsa «Guardar esta imagen», apunta cuándo pasa y pregunta. |
| Al pulsar el mando ya se ve un punto blanco muy claro | Tu cámara no lleva filtro, como la BerryBase. Sáltate el apartado siguiente. |

### Quitar el filtro

**Solo para las cámaras que lo llevan.** La BerryBase RPIZ-CAM-NO no lo lleva: sáltate este apartado y sigue en «Los LEDs
infrarrojos». Para las demás, solo cuando todo lo anterior haya salido bien. Puede que no se pueda volver a poner, y una cámara abierta no se suele poder
devolver.

16. **Todo desenchufado.** El filtro es un cristalito que suele ir detrás de la lente. Cómo se quita depende de la cámara,
    y con esta no lo hemos hecho todavía. **Si no lo ves claro, no fuerces nada:** haz una foto y pregunta.
17. No toques con los dedos el sensor, el rectángulo que queda debajo de la lente, y que no le entre polvo.
18. Vuelve a montar la lente, enchufa el USB-C y repite el punto 15. Ahora, al pulsar el mando, se tiene que ver **un punto
    blanco muy claro**. Si sigue sin verse, el filtro sigue ahí.
19. Repite el punto 14: sin el filtro, puede que haya que enfocar otra vez.

### Los LEDs infrarrojos

> **Van muy cerca del ojo, y su luz no se ve.** El ojo no la nota: no parpadea ni se aparta aunque sea demasiada.
>
> - A **3 cm o más del ojo**. **2 LEDs por cámara para empezar, y 4 como mucho.**
> - Solo LEDs de **850 nm, SMD 1206, sin lente**. Las cuentas están hechas para ese. **Si el tuyo es otro, no lo pongas cerca
>   del ojo y pregunta.** Sobre todo si es de los de 5 mm con lente: juntan la luz y hay que rehacer las cuentas.
> - Cada uno con **su resistencia de 1 kΩ**. Nunca una menor.
> - Solo a **3,3 V**. **Nunca a 5 V.**
> - **Nunca focos ni placas de visión nocturna,** ni aros de LEDs de cámaras de vigilancia.

Cómo se hace cada pieza (un LED con su resistencia) y dónde se pone está en
[la guía de las demás máscaras](../hardware/README.es.md). Abre «Seguimiento de ojos: las cámaras que miran tus ojos» y baja
hasta «Luz infrarroja para la cámara». Haz lo que dice, con dos cambios:

- **Su punto 5, «Comprueba la cadena», déjalo para después.** Manda encender los LEDs, y antes hay que medir cada pieza: son
  los puntos 20 a 24 de aquí.
- **La corriente sale de otro sitio:** de los empalmes de 3,3 V y de `GND`. En la otra placa, que no lleva empalmes, de sus
  pines `3V3` y `GND`.

La prueba del mando ya la has hecho. **Si en tu máscara los LEDs no caben a 3 cm del ojo o más, no los pongas y pregunta.**

Todo esto se hace en la mesa, **sin la máscara puesta**:

20. **Mide cada resistencia antes de soldarla,** en ohmios: entre 950 y 1050 Ω.
21. **Mide la corriente de cada pieza antes de acercarla a un ojo.** Todo desenchufado. Pon el multímetro en miliamperios de
    continua (`mA`) y cambia el cable rojo al agujero `mA`.
22. Punta roja en el empalme de 3,3 V. Punta negra en el + de la pieza. El − de la pieza, al empalme de `GND`. Así la
    corriente pasa por el multímetro. Sujétalo todo con pinzas o cinta. **Nunca toques a la vez, con las dos puntas, el
    empalme de 3,3 V y el de `GND`:** con el cable rojo en `mA`, eso es un cortocircuito.
23. Enchufa el USB-C. Tiene que dar **unos 2 mA**. Desenchufa.
24. **Devuelve el cable rojo a su agujero de voltios.** Si se te olvida, la próxima vez que midas voltios harás un
    cortocircuito.

| Da | Qué es |
|---|---|
| Entre 1,5 y 2,5 mA | Bien. |
| Más de 2,5 mA | Mide otra vez. Si sigue, **no uses esa pieza:** o la resistencia no es de 1 kΩ, o no está a 3,3 V. |
| Nada | El LED está al revés (no se rompe), o el cable rojo del multímetro no está en `mA`. |

25. Con todo desenchufado, conecta las piezas a los dos empalmes. Gira la rueda del multímetro a continuidad y mide entre
    3,3 V y `GND`: no tiene que pitar seguido. Si pita, no enchufes: busca los dos hilos o soldaduras que se tocan.
26. Enchufa y pon cada LED delante de la cámara. En el panel se tiene que ver un punto blanco. No acerques el ojo para ver
    si se encienden: no se ve nada.

**Si un LED no se ve en el panel,** desenchufa y mira, por este orden:

- Su conector: que no esté al revés y que esté metido hasta el fondo.
- El LED, por si está al revés: mide otra vez su corriente (puntos 21 a 24).
- Si no se ve ninguno, y tu cámara lleva filtro, puede que siga ahí. Vuelve al punto 18.

### Ajustar y calibrar

27. Desenchufa. Fija la cámara y los LEDs en la máscara, que no se muevan ni te toquen. Póntela, enchufa el USB-C al
    ordenador y abre «Seguimiento». Si algo se suelta, se calienta o molesta, desenchufa y quítate la máscara.
28. **Gira la imagen** hasta ver tu ojo con un párpado arriba y el otro abajo. Los botones son «Un cuarto de vuelta»,
    «Del revés» y «En espejo».
29. **Lleva el recuadro** hasta dejar el ojo dentro. Tira de su esquina para cambiarle el tamaño.
30. **Ajusta la luz.** Deja «Luz» en «Automática» y mueve «Brillo» hasta que la pupila se vea negra y lo demás, más claro.
    «No veo la pupila» se tiene que quitar.
31. Ponte de frente a la pantalla del ordenador y pulsa «Calibrar: 5 puntos». Mira cada punto sin mover la cabeza. Son unos
    10 segundos. Al acabar tiene que poner «Calibración guardada en la máscara.»
32. Mira a los lados, arriba y abajo: el ojo de la máscara tiene que ir detrás.

| Si… | Haz |
|---|---|
| Sigue «No veo la pupila» | Más «Brillo», y el recuadro más ajustado al ojo. Si la imagen sigue oscura, no cambies las resistencias: pon más LEDs, hasta 4 por cámara y a 3 cm o más del ojo. |
| La pupila se ve clara en vez de negra | Los LEDs están demasiado pegados a la lente. La otra guía dice a cuánto van. |
| El ojo sale borroso al moverse | «Luz» → «A mano»: baja «Exposición» y sube «Ganancia». |
| Dice que no ha visto bien el ojo, o que casi no se ha movido | No ha guardado nada. Ajusta el recuadro y repite. |
| Los ojos miran un poco desviados | Mira al frente y pulsa «Centrar». |

Si giras la imagen o mueves la cámara, calibra otra vez.

## Paso 9. Apagar y encender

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

## Paso 10. La segunda placa

> Las dos placas hablándose, con sus dos pantallas, ya se han visto. **Sin probar en una placa:** apagar una con la otra en marcha
> y la cámara derecha. Si ves algo distinto de lo que pone aquí, copia la línea y pregunta.

Izquierda y derecha son siempre **vistas desde fuera, mirando a la máscara de frente.**

- **La izquierda es la principal.** En ella van el panel, el sensor de aire y los ventiladores.
- **La derecha es la seguidora.** Copia de la otra el diseño y los ajustes, y mueve su ojo a la vez. Sabe que lo es por un
  puente de hilo entre su pin 31 y `GND`.

Entre las dos van tres hilos.

### Antes de soldar

Una placa soldada no se suele poder devolver. Prueba antes las dos.

1. **Instala el programa en las dos, de una en una,** como en el [paso 1](#paso-1-instalar-el-programa). Tienen que llevar la
   misma versión: es el número que sale en el saludo, detrás de «Chameleon Eyes» (paso 2). Después, desde la 0.25.0, basta con
   instalar en la izquierda: ver [«Actualizar las dos»](#actualizar-las-dos).
2. Decide cuál va a ser la derecha y ponle una etiqueta. **El sensor y los ventiladores van en la otra.**
3. **Prueba cada una sola,** sin puente ni hilos. En las dos tiene que verse un ojo (paso 6). Si ya tienes las cámaras, haz
   también el [paso 8](#paso-8-la-cámara): entero en la izquierda, y en la derecha **solo hasta el punto 26**. Sin el puente,
   las dos se creen la izquierda: es normal.

**Si las dos llevan cámara:** hasta el punto 24, la de la derecha aún no cuenta para la mirada. Su párpado sí la sigue, y
puede cerrarse cuando no toca hasta que esté fija y ajustada.

### Soldar

4. **Desenchúfalo todo:** el USB-C de las dos placas y el cargador de los ventiladores. La luz de las dos tiene que estar
   apagada.
5. Suelda el puente y los tres hilos como dice
   [la guía de montaje](../hardware/p4/README.es.md#1-el-puente-y-el-cable-entre-las-placas). El puente, **solo en la derecha**.
   **No te saltes las dos resistencias de 1 kΩ:** protegen a la placa que esté apagada mientras la otra está encendida.
6. **Haz todas las medidas de la tabla con la que acaba ese apartado,** sin enchufar nada. Si una no sale, no enchufes: busca
   la soldadura que falla y mide otra vez.

### Encender las dos

**En este paso, cada placa recibe la corriente por su propio USB-C.** Entre ellas van solo los tres hilos, ninguno de 5 V. Si ya
has soldado el rojo de `VSYS` a `VSYS`, no sigas por aquí: ve al [paso 11](#paso-11-un-solo-enchufe) y **enchufa un solo USB**.

7. Enchufa el USB-C de la derecha a la batería externa y el de la izquierda, al ordenador. Da igual cuál va antes. **Si algo
   se calienta o huele, desenchufa ya las dos.**
8. Espera unos 10 segundos. Tienen que verse los dos ojos, con el mismo diseño, y parpadear a la vez. La primera vez, el
   derecho tarda un poco más: está copiando el diseño.
9. Abre el visor (paso 2, puntos 2 a 5) con la izquierda y espera 15 segundos. En la línea tiene que decir algo así:

   ```
   otra placa: bien, 45,0 °C, pantalla bien
   ```

   Los grados son los de la placa derecha.
10. Ahora, la derecha. Pulsa «Disconnect». Saca su USB-C de la batería y enchúfalo también al ordenador.
11. Arriba a la izquierda, en «Port:», elige «Click 'Connect' to add a port...». Si no, el visor vuelve a abrir la
    izquierda sin preguntar.
12. Pulsa «Connect». En la lista salen dos placas con el mismo nombre: elige una y mira la línea. La derecha dice
    `principal:`. Si dice `otra placa:`, es la izquierda: pulsa «Disconnect», repite el punto 11, pulsa «Connect» y elige
    la que no has probado.
13. En la derecha tiene que poner estas tres cosas:

    ```
    principal: bien · aire: no lo lleva · … · ventiladores: los lleva la principal
    ```

14. **El panel, siempre con la izquierda.** Pulsa «Disconnect» y vuelve al panel (paso 3). Desde ella se manejan los dos ojos.
    Si están las dos enchufadas al ordenador, en la lista salen dos con el mismo nombre. Si eliges la derecha, el panel te
    pide la otra: pulsa otra vez «Añadir por cable» y elígela. **Si te pide la otra con las dos,** a la izquierda le sobra el
    puente entre 31 y `GND`, o los une una gota de estaño. Desenchufa las dos, quítalo y repite las medidas del punto 6.
15. Pon otro diseño, en la pestaña «Paquetes». El ojo izquierdo cambia ya. El derecho sigue con el de antes unos segundos,
    mientras lo copia, y cambia después.

### Apagar una

Solo se puede hacer antes del [paso 11](#paso-11-un-solo-enchufe): después, las dos se encienden y se apagan juntas.

Con los ventiladores puestos (paso 7) y en «Automático». **Se quita la corriente de una placa, por su USB-C. Los tres hilos no
se tocan nunca con algo enchufado.**

16. Saca el USB-C de la derecha. Su ojo y su luz tienen que apagarse **del todo**. El izquierdo sigue. A los 10 segundos, los
    ventiladores van a tope: es a propósito, porque ya no se sabe si la otra se calienta.
17. Vuelve a enchufarla. En unos segundos, todo como antes.
18. Haz lo mismo con la izquierda. El ojo derecho sigue solo: mira al frente y parpadea por su cuenta. Si lleva cámara y ve
    tu ojo, lo sigue a él. Los ventiladores se paran, porque los mueve la izquierda. Al volver a enchufarla, los dos ojos se
    juntan otra vez.

**Si la luz de la placa que has desenchufado no se apaga del todo, aunque sea un poco,** le llega corriente por los hilos.
Desenchufa las dos, mira que estén puestas las dos resistencias de 1 kΩ y pregunta.

### La cámara derecha

Solo si las dos placas llevan cámara. Antes tienen que estar hechas dos cosas del paso 8: la cámara derecha probada con su
placa sola, hasta el punto 26, y la izquierda calibrada.

La cámara derecha, vista desde fuera, mira **tu ojo izquierdo**.

> **¿Ya has hecho el [paso 11](#paso-11-un-solo-enchufe)? Entonces, un solo USB:** el de la toma o el de la izquierda, al
> ordenador. Para leer la línea de la derecha, quita el cable y enchufa solo el suyo.

19. Desenchúfalo todo. Fija la cámara derecha y sus LEDs en la máscara, que no se muevan ni te toquen. Los LEDs, a
    **3 cm o más del ojo**.
20. Ponte la máscara y enchúfala: antes del paso 11, las dos placas, como en el punto 7; después, un solo USB. **Si algo se
    suelta, se calienta o molesta, desenchúfalo todo y quítate la máscara.**
21. Abre el panel con la izquierda (punto 14) y ve a la pestaña «Seguimiento».
22. Espera unos segundos. Encima de la imagen, en «Cámara», tienen que salir «Izquierda» y «Derecha». Pulsa «Derecha».
23. Tiene que salir tu otro ojo. La imagen cambia unas 2 veces por segundo, más despacio que la izquierda. Es normal: llega
    por el cable que une las placas.
24. Haz con ella los puntos 28 a 32 del [paso 8](#paso-8-la-cámara). Cada cámara tiene sus ajustes y su calibración: lo que
    cambies en la derecha no toca la izquierda.
25. Haz **un guiño rápido** con tu ojo izquierdo. En la máscara tiene que cerrarse solo el derecho, y volver a abrirse. Si
    dejas el tuyo cerrado, el de la máscara se abre solo en menos de medio segundo: es normal.

Con las dos calibradas, la mirada de la máscara es la de tus dos ojos a la vez. Si una cámara deja de ver el suyo, los dos
siguen a la otra.

Antes de mirar un cable, quítate la máscara y desenchúfalo todo.

**Para leer la línea,** pasa del panel al visor (paso 3) y ábrelo con la izquierda (punto 9). Para leer la de la derecha, antes
del paso 11 sigue con los puntos 10 a 13. Después del paso 11, quita el cable, enchufa solo el de la derecha y abre el visor.

| Si… | Haz |
|---|---|
| No salen «Izquierda» y «Derecha» | El panel solo ha encontrado una cámara. Lee la línea de la izquierda: «otra placa:» tiene que decir `bien`. Si lo dice, lee la de la derecha y busca lo que pone en «cámara:» en la tabla del [paso 8](#paso-8-la-cámara). Si también dice `bien`, instala la misma versión en las dos. |
| Con «Derecha», en lugar de la imagen sale un aviso | Pasa al visor, lee «cámara:» en la línea de la derecha y búscalo en la tabla del paso 8. |
| La imagen se para a menudo, o pone «No llega la imagen de la cámara» | Lee la línea de la izquierda. Si salen `mensajes rotos` y el número sube, es el cable entre las placas: mira la última tabla de este paso. Si no salen, copia la línea y pregunta. |
| El punto 25 sale de otra manera | Apunta qué ojo se cierra y pregunta. |

### Lo que dice la línea

Antes de tocar un hilo o una soldadura, **desenchúfalo todo**. Las medidas son las de la guía de montaje (punto 6).

> **¿Ya has hecho el [paso 11](#paso-11-un-solo-enchufe)? Entonces, un solo USB.** Para leer la derecha, quita el cable y enchufa
> solo el suyo: da corriente a las dos. Los puntos 10 a 13 son para antes, con un USB en cada placa.

| En la izquierda, «otra placa:» dice | Qué hacer |
|---|---|
| `bien, … °C, pantalla bien` | Nada. Todo va bien. |
| `no contesta` | No la ha oído desde que se encendió. Con una sola placa es lo normal. ¿Tiene corriente la derecha? Si la tiene, lee su línea (puntos 10 a 13, o como dice aquí arriba). Si dice `principal: bien`, solo falla el hilo azul, el que va del 28 de la derecha al 29 de la izquierda. Si dice otra cosa, repite todas las medidas. |
| `ha dejado de contestar` | La oía, y ya no. Mira que la derecha tenga corriente. Si la tiene, repite las medidas. Puede salir un momento al cambiar de diseño. |
| `no oye a esta; mira el hilo del 28 de esta al 29 de la otra` | La izquierda oye a la derecha, pero al revés no. Es el hilo naranja: del 28 de la izquierda al 29 de la derecha. Puede salir un momento al encender. |
| `las dos son principales: falta el puente 31–GND en una` | A la derecha le falta el puente, o está mal soldado. |
| `se oye a sí misma: 28 y 29 unidos` | Los hilos naranja y azul se tocan, o sus soldaduras. |
| `lleva otro firmware (…) y no se entienden` | Hasta que lleven la misma versión, cada ojo va por su cuenta. A los 10 segundos la izquierda le pone la suya: ver [«Actualizar las dos»](#actualizar-las-dos). |
| `…, lleva` y un número de versión | Se entienden, pero no llevan la misma. A los 10 segundos la izquierda le pone la suya. |
| `… · actualizándola: 40 %`, `comprobando`, `reiniciando` o `a prueba con el nuevo` | Espera unos dos minutos sin desenchufar nada. |
| `… · sin actualizar:` y un motivo | Búscalo en [«Actualizar las dos»](#actualizar-las-dos). |
| `…, copiando el diseño 43 %` | Espera. Si pasa un minuto y el número no sube, copia tres líneas y pregunta. |
| `…, pantalla arrancando` | Normal unos segundos. Si sigue, lee la línea de la derecha. |
| `contesta, …, su pantalla no contesta` o `su pantalla falla` | Es la pantalla derecha. Lee la línea de esa placa y busca lo que dice en el [paso 6](#paso-6-la-pantalla). |
| `contesta, …, su pantalla está apagada` | La derecha se ha reiniciado varias veces. Ve a [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |
| `contesta, …, no puede usar el diseño` | El ojo derecho sigue con el de antes. Pon otro diseño. Copia la línea y pregunta. |
| `contesta, …, no puede usar los ajustes` | Mira que lleven la misma versión. Si la llevan, copia la línea y pregunta. |
| `contesta, …, no puede guardar` | El ojo derecho va bien, pero al apagarla se le olvida. Lee «guardado:» en la línea de la derecha y búscalo en el [paso 9](#paso-9-apagar-y-encender). |
| `contesta, …, se reinicia sola y no copia nada` | Lo mismo que `su pantalla está apagada`. |

| En la derecha, «principal:» dice | Qué hacer |
|---|---|
| `bien` | Nada. Todo va bien. |
| `bien, lleva` y un número de versión | Se entienden, pero no llevan la misma versión. Instala la misma en las dos. |
| `no contesta (va sola)` | No oye a la izquierda. Mira que tenga corriente. Si la tiene, repite las medidas: lo primero, el hilo naranja. Puede salir un momento al cambiar de diseño. |
| `las dos son seguidoras: sobra un puente 31–GND` | La izquierda también tiene el 31 unido a `GND`. Quita ese puente. |
| `se oye a sí misma: 28 y 29 unidos` | Lo mismo que en la izquierda. |
| `lleva otro firmware (…) y no se entienden` | Lo mismo que en la izquierda. |
| `bien · recibiendo su programa`, `comprobando su programa` o `a prueba con su programa` | La izquierda la está actualizando. Espera. |

**Si cada una dice que la otra no contesta, y las dos tienen corriente,** lo más probable es que el cable esté sin cruzar: el 28
de cada placa va al 29 de la otra. En el panel se ve igual que si la segunda no estuviera: «Otra placa: no está conectada».

| En cualquiera de las dos | Qué hacer |
|---|---|
| Acaba en `(1 mensaje roto)` o `(12 mensajes rotos)` | Uno o dos al encender son normales, y alguno suelto más tarde no es una avería. Si el número sube en cada línea, el cable falla: repasa las soldaduras, sobre todo la de `GND`, y hazlo más corto si puedes. |
| Después del saludo sale `# cable: no arranca (…); esta placa va sola` | El fallo es de la placa, no de los hilos. Desenchúfala y vuelve a enchufarla. Si se repite, copia la línea y pregunta. |

### Actualizar las dos

> **Sin probar en una placa.** Solo se ha visto con dos placas de mentira en un ordenador.

**Desde la 0.25.0 se instala solo en la izquierda,** la principal, sin soltar los hilos. Ella le pone el mismo programa a la derecha
por el cable. **Al poner la 0.25.0 hay que instalar todavía en las dos,** de una en una: la derecha no sabe recibirlo hasta que lo
lleva. Enchufa solo el USB-C de la que toque: en la lista, las dos se llaman igual, y después del paso 11 no puede haber dos USB
puestos.

Tarda unos dos minutos, y las dos siguen moviendo los ojos:

- A los 10 segundos de encenderse, la izquierda empieza a copiar. En el panel, en «Otra placa», sale el porcentaje.
- Al acabar, el ojo derecho se apaga unos segundos: esa placa se reinicia con el programa nuevo.
- Lo tiene un minuto a prueba. Si algo va mal, vuelve sola al de antes.

**No desenchufes la máscara mientras tanto.** Si lo haces no se estropea: sigue con el programa de antes, y al encenderla empieza otra
vez.

Manda siempre la izquierda. Si instalas otra versión solo en la derecha, a los 10 segundos le vuelve a poner la suya.

| Si la línea de la izquierda dice `sin actualizar:` | Qué hacer |
|---|---|
| `aún no sabe por el cable (una vez con su USB-C)` | La derecha lleva un programa de antes de la 0.25.0. Instálalo una vez con su USB-C. |
| `lleva otro chip (con su USB-C)` | Una es v1.x y la otra v3.x, y llevan programas distintos. Hay que instalar cada una con su USB-C, siempre. |
| `tres intentos y no ha salido` | Mira que no salgan `mensajes rotos`. En el panel, en «Máscara», pulsa «Intentarlo otra vez». Si sigue igual, copia la línea y pregunta. |
| `no se puede guardar` | Desenchúfala, vuelve a enchufarla y pulsa «Intentarlo otra vez». Si sigue igual, copia las líneas de las dos y pregunta. |
| `un mal arranque, o apagada cinco veces a medias` | Desenchúfala y vuelve a enchufarla. Si no empieza sola en 20 segundos, pulsa «Intentarlo otra vez». |

## Paso 11. Un solo enchufe

> **La toma aparte funciona en una placa de verdad** (30-12-2026), con un ordenador. Con el móvil y con una batería, sin probar.

Hasta aquí cada placa iba por su USB-C. Ahora la máscara se queda con un solo enchufe. Hay dos maneras, y la primera ya vale sola:

- **A. El USB-C de la placa izquierda.** Dos hilos entre las placas, rojo y negro, y ya da corriente a las dos.
- **B. Una toma USB-C aparte,** donde quieras ponerla. Lleva la corriente y los datos.

El dibujo, las tablas de los hilos y **todas las medidas** están en
[el punto 4 de la guía de montaje](../hardware/p4/README.es.md#4-la-corriente-un-solo-enchufe). No te saltes ninguna: un hilo
de 5 V en otro agujero puede estropear la placa.

> **Desde ahora, un solo USB a la vez:** el de la toma o el de una placa. Nunca dos.

### A. Dos hilos entre las placas

1. **Desenchúfalo todo:** los USB-C y el cargador de los ventiladores. Suelda y mide como dice allí: rojo de `VSYS` a `VSYS` y
   negro de `GND` a `GND`. **Si una sola medida no sale, no enchufes nada.** Busca la soldadura que falla y mide otra vez. Si no
   la encuentras, haz una foto y pregunta.
2. **La primera vez, con un cargador de 5 V y 3 A,** en el USB-C de la izquierda. La derecha, sin enchufar. Tienen que verse los
   dos ojos. **Si algo se calienta o huele, desenchufa ya.** Mide los voltios que dice allí: si no dan, desenchufa y pregunta.
3. Desenchufa el cargador y enchufa el ordenador en su sitio. El panel se abre como siempre (paso 3) y se manejan los dos ojos.

### B. La toma aparte

4. Prueba la toma sola. Después, **con todo desenchufado,** suéldala y mide, como dice allí. **Si una sola medida no sale, no
   enchufes nada:** lo mismo que en el punto 1.
5. Otra vez, primero el cargador, ahora en la toma. Los USB-C de las dos placas, vacíos. Tienen que verse los dos ojos. **Si algo
   se calienta o huele, desenchufa ya.** Mide otra vez los voltios: si no dan, desenchufa y pregunta.
6. Desenchufa el cargador y enchufa el ordenador a la toma. En el panel, «Añadir por cable». La placa sale en la lista con otro
   nombre, «USB JTAG/serial debug unit» o parecido. En la app, si hay varias enchufadas, es «Placa (USB del chip)».
7. Quita el ordenador y pon una batería en la toma. Los ojos tienen que ir igual.

La línea «# …» también sale por la toma. En el visor, elige la placa con ese otro nombre; la velocidad da igual.

### Lo que cambia

- **En los pasos de antes,** donde diga «enchufa el USB-C», es el enchufe que uses ahora. Donde diga «desenchúfalo todo», también
  la toma.
- **Para leer la línea de la derecha o instalar en ella,** quita el cable de donde esté y enchufa solo el USB-C de la derecha. Da
  corriente a las dos. Por la toma se maneja la máscara entera, pero no se actualiza la segunda placa.
- **Para instalar en la izquierda,** usa su USB-C. Por la toma, desde un ordenador, sin probar en una placa.
- **Por el cable, la placa atiende a un solo aparato: el último que se conecta.** Al otro no le avisa. Si vuelves al primero,
  elige otra vez la máscara en su panel.
- **La corriente:** hasta 1,8 A con las dos pantallas y 2,1 A con los ventiladores. Es una cuenta, sin medir. La batería o el
  cargador tienen que dar 5 V y 3 A por una sola salida. Un ordenador o un móvil pueden quedarse cortos.

| Si… | Haz |
|---|---|
| Con un cable de USB-C a USB-C no se enciende nada, y con uno de enchufe ancho (USB-A), sí | Faltan las dos resistencias de 5,1 kΩ de la toma, o una está mal soldada. |
| Windows dice que no reconoce el dispositivo USB | `D−` y `D+` están cambiados, o uno toca otro hilo. **Desenchufa ya y mide:** si uno toca los 5 V, la placa se puede estropear. `D−` va al 24 y `D+` al 25; aísla cada uno con funda. |
| Se enciende, pero el ordenador no ve ninguna placa | Prueba otro cable: muchos solo cargan. Si sigue, desenchufa y mira que `D−` y `D+` no estén cambiados: `D−` al 24 y `D+` al 25. |
| Se enciende solo un ojo | Desenchufa y repite las medidas del paso A. |
| El saludo dice `arranque: bajón de tensión` | No le llega corriente. Otro cable u otro cargador; o menos brillo. |
| Después del saludo sale `# toma USB: no arranca (…); el panel, por el USB-C de la placa` | Desenchufa y vuelve a enchufar. Si se repite, usa el USB-C de la placa, copia la línea y pregunta. |
| En el visor falta el principio, saludo incluido | Es normal por la toma: hasta que el ordenador la reconoce, la placa no escribe nada. |
| En «Seguimiento» → «Placa por USB», el panel dice que esa placa lleva otro firmware, o ninguno | Puede que hayas elegido la toma de la máscara, que también sale en la lista. Esa es la de los ojos: elige la cámara. |

## Paso 12. Sin cable

> **Funciona en una placa de verdad** (29-12-2026), con el programa que trae de fábrica la radio. Si ves otra cosa, copia la línea y
> pregunta.

La placa izquierda puede poner **su propia red WiFi**. El móvil entra en ella y maneja la máscara con la app de Android, sin
cable, sin internet y sin la WiFi de tu casa. En un ordenador, el panel va siempre por el cable.

- **Viene apagada.** Enciéndela solo si la vas a usar.
- **Al encenderla o apagarla, los ojos se paran unos segundos.** Es normal.
- **Pide más corriente.** Cuánta, no está medido. Usa una batería o un cargador que dé 3 A.
- **Caben dos móviles a la vez.**
- **La clave solo se dice y se cambia por el cable.** Por la red, la máscara no la da.
- La derecha no pone red: sigue a la izquierda por su cable, como siempre.

### Preparar el móvil

Se hace una vez. Si el móvil puede con las dos pantallas, es lo más corto:

1. Enchufa el móvil a la máscara: a la toma o, si no la tienes, al USB-C de la izquierda. Ábrela en la app, en «Máscaras».
2. Pestaña «Máscara» → «Sin cable» → «Usar sin cable». Los ojos se paran un momento.
3. **No desenchufes hasta que ponga «Listo».** Antes, la máscara aún lo está guardando.
4. Pon la máscara en su batería y espera unos 15 segundos: la red se enciende después que la pantalla y la cámara.
5. Toca la máscara en la lista de la app. Si Android pregunta si se conecta a su red, acepta.

**Si el móvil lleva una VPN,** puede entrar en la red y aun así no dejar que la app hable con la máscara. Desde la 0.24.3, la app
avisa de que hay una VPN encendida. Apaga la VPN o deja Chameleon Eyes fuera de ella. En Tailscale: toca tu foto → «App split tunneling» → modo excluir → marca
Chameleon Eyes. Comprobado en un móvil: así conecta con Tailscale encendido.

Si la máscara se apaga al enchufarla al móvil, es que no le da bastante corriente. Prepárala con un ordenador y, si tampoco
puede, pon en medio un concentrador USB con su propio enchufe.

**Si se reinicia al tocar «Usar sin cable» y luego sale «Apagada», también es corriente:** se ha caído al encender la radio, antes
de guardar que la querías. En «Datos de la placa», la línea dice `arranque: bajón de tensión`; si se apagó del todo, no dice nada.
No insistas con el mismo cable y el mismo móvil: usa un ordenador o el concentrador, y enciéndela otra vez.

Con un ordenador, se prepara así:

1. En el panel, pestaña «Máscara» → «Sin cable» → «Encendida». Salen el nombre de la red, que empieza por `chameleon-`, y la
   clave.
2. En la app, «Máscaras» → «Añadir por WiFi». Escribe los dos.
3. Pide el PIN: son 4 cifras que salen en las pantallas de la máscara. Escríbelas en la app.

**Si apagas la red desde el móvil,** para volver a encenderla hace falta el cable. **Si cambias la clave,** los móviles de antes
dejan de entrar y hay que prepararlos otra vez.

### Cuando no se enciende sola

La red se enciende sola cada vez que das corriente a la máscara. Hay dos casos en los que no, a propósito:

- **Después de un bajón de tensión.** Encender la radio pide corriente y podría volver a tirarla. Pon otro cargador u otra
  batería.
- **Después de dos fallos seguidos** del programa.

En los dos, desenchufa y vuelve a enchufar para que lo intente otra vez. O, con el cable puesto, pulsa «Encendida» en el panel.

**Si la máscara se reinicia una y otra vez desde que encendiste la red, y el saludo dice `corriente`,** el cargador se queda tan
corto que se apaga del todo, y la placa no puede saberlo. Pon un cargador de 5 V y 3 A. El ordenador no lo arregla: suele dar
menos.

### Lo que dice la línea de la red

El panel solo dice que no ha podido encenderla. **El porqué está en la línea «# …» de la izquierda,** al final, detrás de «red:».
Se lee con el cable puesto: pestaña «Máscara» → «Datos de la placa», o en el visor.

Si va bien, dice algo así. Con la red apagada no sale «red:», y en la derecha, nunca.

```
red: 1 móvil, interna 23 KB (mínimo 14), pila 1,9 KB, radio: 2.13.1
```

Lo del final es el programa que trae ese chip. Si pone `radio: no dice cuál`, es de los primeros, que no saben decirlo: no es un
fallo.

| «red:» dice | Qué es | Qué hacer |
|---|---|---|
| `aún sin encender` | Van antes la pantalla y la cámara. | Espera: 15 segundos como mucho. |
| `apagada esta vez, por un bajón de tensión: prueba con otro cable u otro cargador` | No le llegaba bastante corriente y se ha reiniciado. | Eso. Cámbialo antes de volver a encenderla. |
| `apagada esta vez, por los reinicios seguidos` | El programa ha fallado dos veces o más. | Ve a [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |
| `no hay memoria para la red` | Los diseños guardados ocupan el sitio. | Borra alguno en «Paquetes» y pulsa «Encendida». |
| `no hay memoria para la radio`, `no hay memoria para el servidor de la red` | Falta otra memoria, la de dentro del chip. Borrar diseños no la libera. | Desenchufa y vuelve a enchufar. Si se repite, copia la línea y pregunta. |
| `la radio no contesta` | El chip de la WiFi, que va aparte en la placa, no responde. Si detrás pone algo entre paréntesis, es que ha dejado de hacerlo. | Si había contestado antes, la placa lo intenta sola a los 10 segundos, dos veces. Si sigue, desenchufa y vuelve a enchufar. Si se repite, copia la línea y pregunta. |
| `la radio tarda demasiado en poner la red (…)` | Contesta, pero no le da tiempo. | Lo mismo. |
| `la radio no ha querido poner la red (…)` | Ha contestado que no. | Pulsa «Encendida» otra vez. Si se repite, desenchufa y vuelve a enchufar; si sigue, copia la línea y pregunta. |
| `la radio lleva un programa que no vale (…)` | Ese chip trae de fábrica su propio programa, y el de tu placa, el del paréntesis, no sabe poner esta red. | Instalar otra vez el nuestro no lo cambia. Usa la máscara por el cable, copia la línea y pregunta. |
| `el servidor no arranca` | La red salía, pero la parte que atiende a los móviles no. | Desenchufa y vuelve a enchufar. Si se repite, copia la línea y pregunta. |
| `apagada esta vez: no salen números al azar para su clave` | La placa no puede inventar una clave segura, y sin ella no pone la red. En el panel no sale «Sin cable». | Lo mismo. |

Lo que va entre paréntesis es para quien lo arregle: en qué paso se ha quedado, con qué error, a los cuántos milisegundos y qué
programa lleva la radio. Por ejemplo, `(start, 4150 ms; programa: 2.13.1)`. Por eso hay que copiar la línea entera.

Cada vez que la placa lo intenta, los ojos se paran unos segundos. Si tampoco sale con los dos intentos de más, lo deja, y el
panel dice que no ha podido encenderla.

## Paso 13. El giroscopio

> **Sin probar en una placa.** «Tiene que salir» es lo que hará el programa si todo va como esperamos. Si ves otra cosa, copia la
> línea y pregunta.

Es un módulo BMI160, que mide los giros y los movimientos de la cabeza. Con él, los ojos compensan lo que gira la cabeza. Va
**solo en la principal** y comparte los hilos del sensor de aire. Hace falta el programa 0.25.0 o posterior: si la línea «# …» no
dice «giroscopio:», lleva uno de antes.

Hazlo cuando el sensor de aire ya funcione (paso 5): si falla uno de los dos, el otro puede fallar por los mismos hilos.

### Conectarlo

Solo a 3,3 V. Con 5 V se rompe, y puede romper también la placa.

1. **Todo desenchufado.** Conecta los cables por las letras de los dos lados. Si el módulo trae `3V3` y `VIN`, usa `3V3`.

   | Giroscopio | Placa |
   |---|---|
   | `3V3` (o `VIN`, si solo trae ese) | empalme de 3,3 V. **Nunca 5 V.** |
   | `CS` | empalme de 3,3 V |
   | `GND` | empalme de `GND` |
   | `SAO` | empalme de `GND` |
   | `SDA` | unido al hilo del sensor de aire que va al pin 20 |
   | `SCL` | unido al hilo del sensor de aire que va al pin 21 |
   | los demás pines | nada |

   `CS` a 3,3 V y `SAO` a `GND` no se dejan sueltos. El dibujo está en
   [la guía de montaje](../hardware/p4/README.es.md#el-giroscopio-bmi160).
2. Mide en continuidad, sin enchufar nada. Un pitido corto al tocar es normal; lo que no puede es pitar seguido:

   | Entre | Tiene que dar |
   |---|---|
   | `3V3` y `GND`, en la placa | no pita seguido |
   | `3V3` y `VSYS`, en la placa | no pita seguido |
   | los pines 20 y 21 | no pita seguido |
   | el 20 y el 21, cada uno con `3V3` | no pita seguido |
   | el 20 y el 21, cada uno con `GND` | no pita seguido |

   **Si una sola no sale, no enchufes nada.** Busca la soldadura que falla y mide otra vez.
3. Enchufa el USB-C. **Si algo se calienta o huele, desenchufa ya.** Con la punta negra en `GND`, mide en voltios el 20 y el 21:
   unos 3,3 V cada uno. **Si alguno pasa de 3,6 V, desenchufa y no sigas.**

### La línea

4. Abre el visor (paso 2, puntos 2 a 5) y espera 15 segundos. Detrás de «aire:» tiene que decir:

   ```
   giroscopio: bien (BMI160)
   ```

| «giroscopio:» dice | Qué hacer (siempre desenchufando antes de tocar nada) |
|---|---|
| No sale «giroscopio:» | La placa lleva un programa de antes de la 0.25.0, o es la seguidora, que no lo lleva. |
| `sin mirar` | Normal los primeros segundos. Si sigue, copia la línea y pregunta. |
| `bien (BMI160)` | Mide. |
| `no contesta` | No está, o un cable. Se busca cada 2 segundos. Mira que `SDA` y `SCL` no estén cambiados ni sueltos, que le llegue el 3,3 V y que `CS` esté a 3,3 V y `SAO` a `GND`. Sin giroscopio sale así, y el sensor de aire y los ventiladores siguen como siempre. |
| `contesta otra cosa (0x…)` | El módulo trae otro chip, que no se usa. Apunta el número y pregunta. |
| `contesta, pero falla` | Es un BMI160, pero no se le puede creer: se olvida de sus ajustes, pierde la corriente un momento, da siempre lo mismo o tiene un eje clavado. Se arranca otra vez cada 2 segundos. Mira `3V3` y `GND` por si hay un contacto flojo. Si sigue, copia la línea y pregunta. |

Deja la máscara quieta un rato y vuelve a mirar: tiene que seguir en `bien (BMI160)`.

### Enseñarle cómo está puesto

Mientras no sepa cómo está pegado, **el giroscopio no mueve los ojos.** Se le enseña en dos pasos, con la máscara puesta y el
panel conectado (paso 3) o la app:

5. Pestaña «Movimiento» → sección «Giroscopio» → «Cómo está puesto» → «Empezar».
6. «Quédate quieto mirando al frente»: dos segundos sin mover la cabeza.
7. «Sube la cabeza y vuelve».
8. Al acabar dice «Hecho. Mueve la cabeza: si los ojos van al revés, repítelo». Muévela y mira los ojos.

| Dice | Qué hacer |
|---|---|
| «Te has movido. Repítelo sin mover la cabeza.» | Eso. |
| «Está pegado muy torcido. Ponlo recto y repítelo.» | Despégalo y pégalo más recto. |
| «No se ha movido bastante. Repítelo subiendo más la cabeza.» | Eso. |
| «La cabeza ha girado hacia un lado. Repítelo subiéndola recta.» | Eso. |
| «El giroscopio no da medidas. Mira cómo está conectado.» | Mira la línea «# …» y la tabla de arriba. |

«Giroscopio» → «Activo» lo enciende y lo apaga. Si cambias el giroscopio de sitio, repite «Cómo está puesto».

### Dónde ponerlo en la máscara

- **Plano.**
- **Pegado a algo rígido** que se mueva con tu cabeza. Si baila, las medidas salen falsas.
- **Lejos de los ventiladores:** vibran.

## Paso 14. Tocar los ojos y el modo foto

> **Sin probar en una placa.** «Tiene que salir» es lo que hará el programa si todo va como esperamos. Si ves otra cosa, copia la
> línea y pregunta.

No hay nada que soldar ni que enchufar: el táctil va en la propia pantalla, por su cinta, y cada placa lee el de la suya. Hace
falta el programa 0.25.0 o posterior: si la línea «# …» no dice «táctil:», lleva uno de antes.

### Los tres gestos

Valen en cualquiera de los dos ojos. Izquierda y derecha, vistas desde fuera.

| Gesto | Qué pasa |
|---|---|
| Deslizar un dedo a la izquierda | La expresión siguiente, en los dos ojos. |
| Deslizar un dedo a la derecha | La expresión anterior, en los dos ojos. |
| Dejar el dedo o la mano puesto | Ese ojo se cierra, y se abre al soltar. |
| Un toque corto con dos dedos | Entra o sale del **modo foto**. |

- **Las expresiones** van en el orden del diseño, con la normal incluida. Al acabar, vuelve a empezar.
- **Deslizar:** con un solo dedo, de lado y rápido (menos de medio segundo), como una quinta parte del ancho de la pantalla.
- **Espera un poco entre un deslizamiento y otro,** unos 0,7 segundos. Si haces dos seguidos, el segundo no cuenta.
- **Cerrar el ojo:** deja el dedo quieto un instante (poco más de una décima de segundo). Una mano que se posa resbalando cierra
  cuando se para. Si dejas algo tocando el ojo 30 segundos, el ojo se abre solo y no vuelve a cerrarse hasta que lo sueltes del todo.
- **Dos dedos:** exactamente dos, a la vez, y un toque corto, sin moverlos.
- **El táctil nota la piel,** no una pata de peluche. Si el agua lo confunde, no se sabe todavía.

### El modo foto

Para hacer fotos del traje sin que salga parpadeando o mirando a otro lado.

- **Ojos abiertos, sin parpadeo automático y mirando al frente.** Se queda la expresión que haya.
- **El brillo pasa al del modo foto.** De serie es el 100 %.
- **Se quita solo a los 2 minutos.** En «Movimiento» → «Modo foto» se cambia el tiempo, o se elige «Hasta que lo quites».
- **Al entrar y al salir, los ojos parpadean una vez,** para que quien esté fuera lo sepa. El ojo que estás tocando, no: ese se
  abre o se cierra sin más.
- **También se entra desde la app:** el botón «Modo foto», la primera fila de «Ojos». Y con un mando.
- **Mientras dura, solo vale el toque de dos dedos:** ni deslizar ni cerrar el ojo. La mirada automática (las cámaras, el
  giroscopio, el reposo) no mueve los ojos. La mirada que diriges a mano desde la app, sí, para posar.
- Los ventiladores y las animaciones del diseño siguen igual.
- **No se guarda:** al apagar y encender, la máscara arranca normal.

### Cada función se apaga por separado

En la app, pestaña «Movimiento». Se guardan en la máscara. Las tres primeras están en la sección «Tocar los ojos».

| Interruptor | De serie |
|---|---|
| «Deslizar para cambiar de expresión» | encendido |
| «Cerrar el ojo al tocarlo» | encendido |
| «Modo foto con dos dedos» | encendido |
| «Giroscopio» → «Activo» | encendido |

Con los tres primeros apagados, la placa deja de leer el táctil y la línea dice `táctil: apagado`. Apagar «Modo foto con dos
dedos» quita el gesto, no el botón «Modo foto» de la app.

> **Si un ojo se apaga unos 5 segundos después de encender la placa:** en la app, apaga los tres gestos («Movimiento» →
> «Tocar los ojos») y desenchufa. Si el táctil no contesta, la placa prueba sola, a los 4 o 6 segundos de encenderse la pantalla,
> a darle corriente con una orden al chip de la pantalla. Eso no se ha visto todavía en una placa de verdad. Después, vuelve a
> enchufarla y cuenta qué ha pasado.

### La línea

1. Abre el visor (paso 2, puntos 2 a 5) y espera 15 segundos. Detrás de «cámara:» tiene que decir `táctil: bien (GT928)`.
2. Toca la pantalla con un dedo, cerca del borde, a las once del reloj. Espera unos segundos: la línea tiene que cambiar a algo
   parecido a `táctil: bien (GT928), dedo 0,29 0,14`. Son dónde está el dedo, mirando a la máscara: `0,00 0,00` es arriba a la
   izquierda y `1,00 1,00`, abajo a la derecha. Hazlo en las dos pantallas.

| «táctil:» dice | Qué hacer |
|---|---|
| No sale «táctil:» | La placa lleva un programa de antes de la 0.25.0. |
| `sin mirar` | Normal los primeros 10 segundos. Si sigue, copia la línea y pregunta. |
| `apagado` | Los tres gestos están apagados en la app, o van 2 o más reinicios seguidos. Mira [«Si la placa se reinicia sola»](#si-la-placa-se-reinicia-sola). |
| `no contesta` | Mira la cinta de la pantalla: en `DISPLAY`, recta y hasta el fondo. A los 4 o 6 segundos de encenderse la pantalla, la placa prueba sola a darle corriente. |
| `bien (GT928, encendido por 0x94)` | No contestaba, y lo ha hecho cuando la placa le ha dado corriente. Vale. Apunta que ha salido así. |
| `no contesta (tampoco con 0x94)` o cualquier otra cosa entre paréntesis detrás de «no contesta» | Copia la línea y pregunta. La tabla de fallos de la parte 2 dice qué es cada una. |
| `contesta otra cosa (…)` | Hay un chip distinto del esperado. Apunta el número y pregunta. |
| `dedo …` sin que nadie toque | Mira que no haya agua ni nada pegado al cristal. A los 30 segundos ese ojo se abre. |
| El dedo sale en otro sitio (cambiado de lado, o arriba y abajo al revés) | No se puede arreglar desde la app. Apunta dónde has tocado y qué dice la línea, y pregunta. |

### Probar los gestos

3. **Dejar el dedo:** ese ojo se cierra y, al soltar, se abre. Con la mano entera, también.
4. **Deslizar** un dedo a la izquierda: cambia la expresión de los dos ojos. A la derecha, vuelve. Espera un poco entre un
   deslizamiento y otro.
5. **Dos dedos,** un toque corto: los ojos parpadean una vez y se quedan abiertos y quietos, mirando al frente. En el panel, en «Ojos»,
   la fila «Modo foto» pone «Quitarlo». Otro toque de dos dedos: parpadean otra vez y vuelve todo.
6. **En modo foto,** prueba a deslizar y a dejar el dedo: no tiene que pasar nada.
7. **Apaga cada interruptor** de «Movimiento» → «Tocar los ojos» y comprueba que ese gesto ya no hace nada y los demás siguen.
8. **Mira que la pantalla no lo note:** los fotogramas por segundo y la luz, tocando con la mano entera y sin tocar. Si algo va
   raro (parpadea, se oscurece, se atasca), apaga los tres gestos y mira si deja de pasar. Así se sabe si era el táctil.

## Si la placa se reinicia sola

Se nota en que el saludo vuelve a salir en el visor. Mira qué pone detrás de `arranque:`. En el panel y en la app el saludo no se
ve, pero si se ha reiniciado sola lo dice la línea de «Datos de la placa», hasta que la desenchufas.

| Dice | Qué es |
|---|---|
| `corriente` | Se ha enchufado o se ha pulsado RESET. Puede que salga también al abrir o cerrar el visor o el panel: no se sabe. Si sale sin tocar nada, falla el cable o el enchufe. |
| `USB` | Lo ha pedido el ordenador por la toma aparte: al instalar, y puede que al abrir o cerrar el panel. No es un fallo. |
| `bajón de tensión` | No le llega bastante corriente. Prueba otro cable, y un puerto USB 3 o un concentrador con su enchufe. Con las dos placas en un solo enchufe, un cargador de 3 A. Esa vez, la red WiFi no se enciende sola. |
| `vigilante` o `fallo` | El programa se ha colgado o se ha roto. Copia el saludo y todo lo que haya justo antes. |
| `programa` u `otra` | No debería salir. Copia la línea y pregunta. |

Si se cuelga varias veces seguidas, la placa deja de usar cosas para poder salir, y lo dice:

- **`2 seguidos`: la cámara se queda apagada,** y la red WiFi no se enciende sola. Desenchufa, repasa la cinta de la cámara y
  prueba otra vez. Si se repite, desenchufa, quita la cámara y prueba sin ella. Si así va bien, pregunta. Si no llevas cámara
  y empezó al encender la red, apágala en el panel (paso 12) y pregunta.
- **`3 seguidos`: la pantalla se queda apagada, y la cámara también.** Desenchufa, repasa la cinta y los 5 V y prueba otra
  vez. Si se repite, desenchufa, quita la cinta y los 5 V de la pantalla y prueba sin ella. Si así va bien, pregunta.
- **`5 seguidos`: tampoco carga lo guardado,** ni guarda nada nuevo. No ha borrado nada. Desenchufa, quita la pantalla
  y la cámara si aún están y prueba otra vez.
  - Si vuelve a llegar a 5 **y ahí deja de reiniciarse**, lo más probable es que la cuelgue algo que está guardado.
    Desenchufar no lo arregla, y volver a instalar tampoco: hay que borrarlo. Si has subido o cambiado un paquete hace
    poco, bórralo desde el panel: en «Paquetes» salen los que hay guardados sin cargar. Ese borrado sí se queda.
    Después, desenchufa y vuelve a enchufar. Si no es por un paquete, borra lo guardado, aquí abajo.
  - Si pasa de 5 y sigue, no es eso: pregunta. (A los 8 ni siquiera abre la flash, y desde el panel no se puede borrar. El
    panel lo dice: «ha arrancado sin poder abrir lo que tiene guardado».)

### Borrar lo guardado

Es el último recurso. Borra **los paquetes y todos los ajustes**, sin vuelta atrás. También la red WiFi y su clave: hay que
preparar otra vez los móviles. El programa se queda.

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
- **La cámara:** las imágenes por segundo y los ms que dice la línea, con el filtro y sin él. Y cómo se quita el filtro.
- **La pantalla con la cámara en marcha, 10 minutos:** si salen franjas, destellos azules o saltos, y si los `fps` bajan
  de 32,9.
- **Las dos placas juntas:** la línea de cada una a los 10 minutos, y cuánto tarda el ojo derecho en cambiar de diseño. Y un
  vídeo a cámara lenta de los dos ojos parpadeando.
- **Si soltar la placa la reinicia:** con el ojo encendido, cierra la pestaña del panel. ¿Se apaga el ojo un momento
  y vuelve? ¿Y con «Disconnect», en el visor?
- **Lo que gasta,** si tienes un medidor USB para poner entre el ordenador y la placa: la placa sola, con la
  pantalla y el brillo al 100 %, y además con la cámara y los LEDs. Con un solo enchufe, la máscara entera: sin la red WiFi, con
  ella y con los ventiladores a tope. Los 2,1 A de esta guía son una cuenta.
- **Con la red WiFi encendida y un móvil mirando:** la línea entera, y si los `fps` son los mismos que con la red apagada.
- **Qué pasa sin los 5 V de la pantalla.** Es la **única** vez que se quita un cable con todo encendido: hazlo solo si
  lo ves claro.
  1. Con el ojo encendido y el visor abierto, saca del conector blanco de la placa el cable de corriente de la pantalla.
     Tira recto, sin tocar nada más. No quites la cinta.
  2. Mira dos líneas (unos 10 segundos) y apunta qué dice «pantalla:». Puede que siga diciendo `bien`: también es un
     dato.
  3. **Desenchufa el USB-C** y solo entonces vuelve a poner el cable. No la dejes así más tiempo.

---

# Parte 2. Para quien programa

En el repositorio público solo está esta guía: el código va en el zip de cada versión.

## Compilar

```sh
PROYECTO=firmware-p4 ./dev-idf ./compilar.sh
```

Usa ESP-IDF 5.5.7 (los demás firmwares siguen con la 5.4.2, que no vale para los chips v3.x). Compila las dos
versiones, mira la pila de cada tarea con `tools/check_pila.py`, comprueba que el arranque suelta los
ventiladores y mira el `.bin` con `tools/check_reparto.py` (que no toque lo guardado, que arranque lo instalado y que quepa en los 2 MB que
tiene cada programa), y deja:

| Archivo, en `firmware-p4/build/` | Chip |
|---|---|
| `chameleon-eyes-p4-v1.bin` | v1.0 a v1.99 |
| `chameleon-eyes-p4-v3.bin` | v3.0 a v3.99 |

No hay un archivo que valga para los dos chips. Para los dos ojos sí: el programa es el mismo, y un puente entre
GPIO31 y masa dice cuál es la seguidora (el ojo derecho).

`tools/editor.sh` deja la web en `editor/dist`, con los dos archivos al lado (y los de las otras placas: si alguno no sale
del código de ahora, se para y dice qué compilar). Las pruebas de PC
(`firmware-p4/tests/`) van con las demás: `./dev ctest --preset pc`. La de actualizar la otra placa va aparte, y tarda unos 15 minutos:

```sh
PROYECTO=firmware-p4 ./dev-idf python3 tests/qemu_programa/prueba.py
```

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
| Luz de la pantalla (0x45, 0x96) y órdenes de la cámara (0x36): I²C 0 | 7 (SDA), 8 (SCL). Los mismos, por las dos cintas. |
| Sensor de aire (0x76 o 0x77) y, solo en la principal, giroscopio (0x68): I²C 1 | 20 (SDA), 21 (SCL). Los mismos hilos para los dos. |
| Ventiladores | 22 y 23 |
| Cable entre las dos placas: UART1 a 2 000 000 baudios | 28 (TX), 29 (RX). El 28 de cada una, al 29 de la otra. |
| Puente de la seguidora, a masa | 31. Se mira al arrancar. |
| Panel, por el CH343: UART0 a 2 000 000 baudios | 37 (TX), 38 (RX) |
| Panel, por la toma aparte: el USB propio del chip (`0x303A`). Solo en la principal | 24 (D−), 25 (D+) |
| La radio, un ESP32-C6 en la misma placa: ranura 1 de la SDIO | 18 (CLK), 19 (CMD), 14 a 17 (D0 a D3) y 54 (su reinicio) |

**La cámara no tiene un pin que la apague:** lleva corriente siempre que la tenga la placa. Por eso su cinta solo se toca
con todo desenchufado, y si deja a masa el GPIO7 o el 8, el programa no puede hacer nada.

Los LEDs infrarrojos van a `3V3` y `GND`, sin pin: el programa no los enciende ni los apaga.

## El cable entre las dos placas

Lo que se dicen está en `core/` (`eyes/link_wire.h` y `eyes/board_link.h`) y se prueba en el PC. `main/link_cable.cpp` solo
mueve bytes.

- **La principal** manda su estado después de cada `tick()` y antes de dibujar. Los trozos de archivo van detrás, y solo si
  no quedaba nada por salir. Con el estado va la petición de la imagen de la cámara derecha (tipo 5), mientras el panel la
  espera.
- **La seguidora** no lleva su propio ritmo: espera a que su pantalla deje pintar y, después, el estado siguiente, 40 ms como
  mucho. A los 1000 ms sin ninguno va sola. En cada vuelta manda cómo está y la última medida de su cámara (tipo 4).
- **La imagen de la cámara derecha** (tipo 6) va detrás, en trozos, solo si se la han pedido y no quedaba nada por salir. Son
  19 200 bytes: 19 trozos, 4 por vuelta, 5 vueltas, unos 150 ms. Si se pierde un trozo, esa imagen no sale.
- **Los campos y las reglas,** en
  [`protocol/README.md`](../protocol/README.md#el-cable-entre-las-dos-placas-de-los-ojos-versión-1).
- **Nada espera al escribir.** Si no cabe, ese mensaje se pierde y el siguiente lo arregla.
- **Los búferes:** 16 KB de entrada y 8 de salida en la principal; 64 y 8 en la seguidora, que no lee mientras abre un diseño.
  Con la imagen, la seguidora manda 4363 bytes por vuelta como mucho: en los 16 KB caben tres vueltas (unos 90 ms) sin que la
  principal lea. Van en la PSRAM, como los del panel, así que no cambian la «RAM libre». También la copia de la imagen que
  lleva cada punta.

## El programa de la otra placa

Quién ofrece, quién pide y cuándo se da por bueno está en `core/` (`eyes/board_update.h`), con sus pruebas. `main/firmware_store.cpp` lee y
escribe la flash. El porqué de cada cosa, en
`docs/superpowers/specs/2026-12-29-actualizar-la-otra-placa-design.md`.

- **La flash** (`partitions.csv`): dos sitios de 2 MB, `ota_0` y `ota_1`. Por el USB se instala en `ota_0` y se vacía `otadata`, que es lo que
  dice cuál arranca. Por el cable se escribe el que no se esté usando.
- **La tabla y el arranque no cambian por el cable.** La derecha se queda con los que le dejó su USB: toda versión tiene que valer con ellos.
- **El programa nuevo arranca a prueba.** Si en 60 s oye a la principal, se da por bueno; si no, a los 120 s vuelve el de antes. Lo vigila
  también un temporizador que no depende del bucle principal.
- **La tarea que escribe** solo existe mientras tiene trabajo. Su pila (6 KB) va en la RAM interna: ESP-IDF apaga la caché un momento para
  comprobar un programa, y con la pila en la PSRAM la placa se reiniciaría. Mientras copia, la seguidora tiene unos 7 KB menos (sin PSRAM, medido; en la P4 pueden ser unos 11 al comprobar la imagen: es una cuenta, no una medida) de «RAM
  libre»; en reposo, menos de 1 KB en las dos.
- **La cuenta de los intentos** va en la NVS de la principal (`programa`/`cuenta`). Si no hay memoria para la tarea que la apunta, la
  principal lo vuelve a pedir en cada vuelta: no gasta ningún intento, y entretanto los diseños se copian.
- **Mientras la principal guarda un diseño no manda trozos:** los lee de la misma flash, y cada lectura esperaría a que acabara un borrado.
  Ese rato no cuenta como «sin avanzar».
- **Un programa a prueba no puede escribir en `guardado` algo que el de antes no entienda:** si vuelve atrás, lo tiene que poder leer.
- **Antes de publicar una versión:** ponerla por el cable en dos placas de verdad y después poner otra encima, también por el cable.

## Lo que comparten la pantalla, su táctil y la cámara

Ante la duda, gana la pantalla: un fallo de la cámara o del táctil no la apaga ni la reinicia.

| Qué | Quién manda | Cómo se reparte |
|---|---|---|
| I²C 0 (0x45, 0x36 y el táctil, 0x5D o 0x14) | `BoardBus` | Un turno por mensaje. Mirar las líneas y reiniciar el bus, también dentro del turno. |
| Corriente del DSI y el CSI (LDO 3, 2500 mV) | nadie | Cada una la coge por su cuenta y ninguna la suelta. |
| DW-GDMA | la pantalla (`DmaGate`) | La misma interrupción para las dos, en el núcleo 1. Antes de cerrarse la pantalla, la cámara suelta su canal; se la espera 200 ms como mucho. |
| Caché, a lo grande | quien tenga `CacheTurn` | La principal, mientras amplía el ojo; la cámara, de 32 000 en 32 000 bytes. |
| Núcleo 1 | las dos UART y los barridos | Después, los sensores y los recados; al final, la cámara, el táctil y guardar. |

- La cámara y el táctil empiezan cuando la pantalla ya está encendida o ha fallado, o a los 10 s.
- El táctil se lee cada 20 ms: 0,5 ms de bus sin tocar, 3,5 con la mano entera (calculado). De una mano se leen 3 dedos. Si no contesta, se busca cada 2 s. Con
  los tres gestos apagados no se lee.
- Si se reinicia la pantalla, la cámara se aparta y vuelve sola. Si se reinicia la cámara, la pantalla no se entera.
- Con 2 reinicios seguidos por un cuelgue ya no se enciende la cámara ni se lee el táctil; con 3, tampoco la pantalla.
- Los ajustes de la cámara van en `calibration.json`, en `tracker.cameras`, uno por ojo.

## Los dos puertos del panel

Quién manda lo decide `main/panel_ports.h`, que se prueba en el PC; `main/serial_link.{h,cpp}` solo mueve bytes. El USB del chip es
el mismo código que en la XIAO (`firmware/shared/eyes_usb`).

- **El panel está en el último puerto por el que ha llegado un `hello`.** Lo que llegue por el otro sin saludar se tira sin
  contestar. Al que pierde el puerto no se le avisa.
- **Las líneas `# …` salen por los dos.** Si el panel de la toma deja de leer, a los 5 s salen solo por el puente.
- **Lo que entra por la toma cuenta como cable:** da la clave de la red y prepara móviles.
- **Si el programa se rompe,** el aviso del chip sale solo por el CH343. Por la toma se ve la causa en el saludo siguiente.
- **La seguidora no arranca ese USB:** su 24 y su 25 quedan sueltos.
- `CONFIG_ESP_CONSOLE_SECONDARY_NONE` y `CONFIG_USJ_ENABLE_USB_SERIAL_JTAG` tienen que seguir en `y`. `compilar.sh` se para si no.

## La red

La red es la de la XIAO (`firmware/shared/eyes_net`). Lo suyo de esta placa es la radio (`main/radio_c6.{h,cpp}`, con `esp_hosted` y
`esp_wifi_remote`) y juntar las dos cosas (`main/mask_net.{h,cpp}`). Los textos de la línea están en `main/radio_text.h`.

- **Con la red apagada no se arranca nada.** `esp_hosted` se arrancaría solo antes de `app_main`: lo impide una envoltura de
  `esp_hosted_init`, y `compilar.sh` mira que esté.
- **Encenderla o apagarla para la tarea principal,** 3,8 s como mucho cada vez.
- **Los topes están en `main/net_room.h`, y son cuentas, no medidas:** 40 KB de RAM interna libre (19 de la radio, 12 del
  servidor y 9 de margen) y 1061 KB de PSRAM. El dibujo del ojo no se mueve de la RAM interna para hacerle sitio.
- **Reiniciar la P4 no reinicia al C6.** Por eso `resetRadio()` va en cada arranque: si no, seguiría en el aire la red de antes.
- **Qué programa del C6 vale:** de la 1.0.2 a la 2.x, menos de la 2.1.0 a la 2.1.10. No lo cambiamos nosotros.
- **La clave** sale de `main/secret_random.cpp`, sembrado con el ruido del conversor analógico. Sin semilla, esa vez no hay WiFi
  ni se empareja a nadie.
- **Los mandos no van por aquí:** `esp_hosted` no deja pasar ESP-NOW.
- **Sin remedio:** si el C6 se cae justo mientras se inicia la SDIO, ESP-IDF reinicia la placa. Cuenta como un fallo.

## Lo que dice al arrancar

El saludo acaba en `arranque:` y la causa. Si no es `corriente` ni `USB`, la línea «# …» la repite toda la sesión, detrás del chip:
el saludo sale una sola vez, y el panel no lo enseña. Después, si algo ha ido mal, una línea por cada cosa.

| Dice | Qué es |
|---|---|
| `arranque: corriente` | Se ha enchufado **o se ha pulsado RST**. Este chip no los distingue: `arranque: botón` no puede salir. |
| `arranque: USB` | Un reinicio pedido por la toma aparte (el USB del chip), como el del instalador. Vale como RST: borra la cuenta de reinicios. |
| `arranque: vigilante` | Un cuelgue: la tarea principal ha estado 5 s sin dar una vuelta. |
| `arranque: fallo` | El programa se ha roto. Lo que lo explica sale justo antes, solo por el USB-C de la placa: cópialo. |
| `arranque: bajón de tensión` | La fuente o el cable no dan bastante. No suma en la cuenta de reinicios ni la borra. Esa vez la red no se enciende sola, y si el táctil no contesta no se prueba con 0x94. |
| `arranque: programa`, `otra` | Un reinicio pedido por el programa, o algo sin clasificar. |
| `(2 seguidos)`, `(3 seguidos: …)`, `(5 seguidos: …)` | Reinicios seguidos por «vigilante» o «fallo» (`firmware/shared/eyes_saved/restarts.h`). Desde 2 no se enciende la cámara, ni se lee el táctil, ni se enciende la red sola; desde 3, tampoco la pantalla; desde 5 no se toca su bus ni se carga lo guardado, pero se abre para poder borrar un paquete desde el panel; desde 8, ni se abre. Vuelve a cero con un minuto de vueltas buenas, al enchufarla, con RST y si lo piden por la toma. |
| `# Chameleon Eyes no puede arrancar: … (…)` | Falta algo imprescindible. Lo repite cada segundo y no sigue. Si pregunta por la PSRAM, `CONFIG_SPIRAM_SPEED_80M` sirve para descartar que sea su velocidad (va a 200 MHz). |
| `# vigilante: no arranca (…)` | Sin vigilante: si se cuelga, no se reinicia sola. |
| `# memoria: no se ha podido apartar la RAM interna de reserva (…)` | Sigue, pero encender otra vez la pantalla puede fallar. |
| `# toma USB: no arranca (…); el panel, por el USB-C de la placa` | El USB del chip no ha arrancado. Lo demás sigue. No se vuelve a probar hasta reiniciar. |
| `# cable: no arranca (…); esta placa va sola` | No se ha podido poner la UART1: `ESP_ERR_NO_MEM` es, casi seguro, que no hay 8 KB seguidos de RAM interna para la pila de quien la instala; `ESP_FAIL`, que falta memoria para el propio controlador, que va en la PSRAM. Lo demás sigue. No se vuelve a probar hasta reiniciar. |
| `# pantalla: no se puede preparar (…)` | Falla el I²C, el regulador del DSI o el ampliador. No se vuelve a probar hasta reiniciar. |
| `# cámara: apagada esta vez, por los reinicios seguidos; …` | Van 2 o más. La línea «# …» dice `cámara: apagada`. Vuelve a probarse al desenchufar. |
| `# cámara: no se usa, porque el I²C de la placa no ha arrancado` | Antes sale la de la pantalla, con el error. La línea dice `cámara: apagada`. |
| `# cámara: no hay memoria` | No se han podido apartar los 1,7 MB de la PSRAM. Lo mismo. |
| `# táctil: apagado esta vez, por los reinicios seguidos; …` | Van 2 o más. La línea dice `táctil: apagado`. Vuelve a probarse al desenchufar. |
| `# flash: lo guardado no se podía leer y se ha borrado` | Normal la primera vez si la placa traía otro programa. |
| `# flash: no se puede usar; lo que cambies se perderá al apagar` | No se ha podido leer ni preparar. Ver «Borrar lo guardado». |
| `# flash: no hay memoria para la tarea que guarda; …` | Se ha cargado, pero nada de esa sesión se guarda. |
| `# flash: lo guardado se queda sin cargar tras 5 reinicios seguidos; …` | No se ha cargado nada. Desde el panel se puede borrar un paquete, si no son ya 8. |
| `# flash: «…» no ha cabido o no se puede leer` | Se salta ese archivo y no se borra. En memoria caben 4 MB. |
| `# sensores: no arrancan; los ventiladores irán a tope` | No hay memoria para su tarea. |
| `# programa: falta memoria interna para actualizar la otra placa; lo sigue intentando` | Solo en la principal, debajo de cada línea «# …» mientras pase. No hay 6 KB seguidos de RAM interna para la tarea que mira su programa y apunta los intentos. Todo lo demás sigue. |

Tras un mal reinicio, la primera línea «# …» sale al segundo y la pantalla espera a que haya salido.

## Tabla de fallos

| Qué pasa | Qué mirar |
|---|---|
| `pantalla: no contesta (0x45)` | No llega el I²C de la cinta (cinta, conector o sentido), o esa parte de la pantalla no tiene corriente. Se pregunta cada 5 s. |
| `pantalla: no se puede preguntar: el I²C está atascado` | Una de las dos líneas (GPIO7 u 8) está a masa. Primero, la pantalla: sin corriente las puede dejar así (cable de 5 V), o su cinta está mal puesta. Después, si hay cámara, su cinta: va en las mismas líneas. Se prueba cada 5 s. |
| `pantalla: bien, pero el I²C está atascado: ¿la cinta de la pantalla o la de la cámara?` | Lo mismo, con la pantalla ya encendida. Mira primero los 5 V y la cinta de la pantalla: el táctil va por ella. El vídeo no va por esas líneas, así que no se apaga; el brillo se queda como estaba. Al soltarse, sigue o se vuelve a encender sola si ha perdido la corriente. |
| `pantalla: a oscuras: el I²C está atascado, ¿la cinta de la pantalla o la de la cámara?` | Lo mismo, justo antes de dar la luz, que va por ahí. Se enciende sola al soltarse. |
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
| Hay luz, pero no se ve nada | Primero, la cinta y los 5 V: dos pantallas ya se han visto con el reloj de ahora, 40. Si no es eso, `kDpiMhz = 80`, el de Waveshare. |
| Imagen azul, desplazada o que parpadea | Al DSI no le llegan los píxeles a tiempo desde la PSRAM. Prueba en este orden: «Vista previa» en el panel; `kDpiMhz = 30` (49 Hz; tiene que dividir a 240); y, solo en los chips v3.x, `CONFIG_SPIRAM_SPEED_250M`. |
| Rojo y azul cambiados | `kBgr = true`. |
| Imagen girada | Pestaña «Pantallas» del panel. No se toca el código. |
| Menos de 30 `fps` | Lo esperado son 32,9: un ojo cada dos barridos de 65,8 Hz. Si «ojo» más «ampliar» pasan de 30 ms, ahí está. Si no, algo entretiene el bucle. |
| `(PSRAM)` en vez de `(RAM)` | El dibujo no ha cabido en la RAM interna y va más lento. No debería pasar en ninguna de las dos versiones. |
| No sale `cámara:` | Un programa de antes de la parte B. |
| `cámara: esperando a la pantalla` | Aún no ha empezado su tarea: hasta 10 s. Si sigue, no se ha podido crear. |
| `cámara: apagada` | Ver «Lo que dice al arrancar»: reinicios seguidos, sin I²C o sin memoria. |
| `cámara: no contesta (0x36)` | Cinta, conector o sentido. Se pregunta cada 2 s. |
| `cámara: contesta otra cosa (0x…)` | En 0x300A/0x300B no hay `0x5647`: no es una OV5647. |
| `cámara: arrancando` | Ha puesto su tabla y espera la primera imagen, o ha cedido la DMA a la pantalla. |
| `cámara: contesta, pero no llegan imágenes` | El I²C va y el CSI no. Los contactos de la cinta que llevan la imagen, o la velocidad: probar `kCameraLaneMbps` (`boards/p4_round4c_x2.h`) a 200 y a 400. Lo intenta tres veces seguidas y, después, cada 5 s. |
| `cámara: el I²C está atascado` | Una línea a masa: ver las filas de la pantalla. Si la pantalla ya estaba encendida, sigue encendida. |
| `cámara: colgada; desenchufa la placa` | Su tarea ha dejado de dar vueltas. No tiene vigilante: no reinicia la placa ni apaga la pantalla. |
| `cámara: bien (…)`, pero no son 30 ± 2 imágenes por segundo | `kCameraVts` (`main/ov5647.h`). |
| `cámara: bien (…)`, con más de 33 ms | No llega a mirarlas todas: se queda con la última. Los ms cuentan también la espera a la caché. |
| No sale `táctil:` | Un programa de antes de leerlo. |
| `táctil: sin mirar` | Aún no ha empezado su tarea: hasta 10 s. Si sigue, no hay memoria para ella o no va el I²C de la pantalla. |
| `táctil: apagado` | Los tres gestos están apagados en la app, o van 2 o más reinicios seguidos. |
| `táctil: no contesta` | Nadie en 0x5D ni en 0x14, o el I²C está atascado. La pantalla sigue. Con ella encendida, a los 4 o 6 s se prueba sola a darle corriente (la fila de abajo). |
| `táctil: bien (GT928, encendido por 0x94)` | No contestaba, y lo ha hecho al escribir 3 en el registro 0x94 del chip de la pantalla (0x45): en el controlador de Linux de Waveshare es la corriente y el reinicio del táctil. Se prueba una vez por cada encendido de la pantalla, y tres como mucho por arranque. Cuenta también si aparece en los 10 s siguientes y no había contestado nunca. Si luego se pierde y vuelve él solo, dirá `bien (GT928)`. Tras RST puede salir solo `bien (GT928)`: ese chip sigue con corriente y se acuerda. Para verlo, desenchufa. |
| `táctil: no contesta (tampoco con 0x94)` | Desde que se escribió no ha contestado nunca. La cinta, o un táctil que no es ese. |
| `táctil: no contesta (0x94 no se ha podido escribir)` | El chip de la pantalla no ha cogido la orden. |
| `táctil: no contesta (0x94 apaga la pantalla: no se repite)` | La pantalla ha caído menos de 3 s después de escribirlo. Se vuelve a encender sola, y no se escribe más hasta reiniciar la placa. |
| `táctil: no contesta (0x94 sin probar: 0x95 no es de fiar)` | La placa ha dejado de vigilar la corriente de la pantalla (lo dice su parte de la línea). Si 0x94 la apagara no se notaría, y el ojo se quedaría a oscuras: no se escribe. |
| `táctil: no contesta (0x94 sin probar: hubo un bajón de tensión)` | La placa ha arrancado por un bajón, y pudo darlo esa orden. Para que se pruebe otra vez, desenchufa y enchufa. |
| `táctil: contesta otra cosa (…)` | El paréntesis es lo que dice ser. Los GT9xx parecidos (911, 9271) usan los mismos registros: bastaría con dejarlos pasar en `main/touch_panel.h`. |
| `táctil: bien (GT928), dedo 0,52 0,33` | Dónde está el dedo, mirando a la máscara: 0,00 es la izquierda y arriba. Si no cuadra, `kTouchSwapXY`, `kTouchFlipX` y `kTouchFlipY`: en `boards/p4_round4c_x2.h` pone cómo. |
| `… dedo 0,52 0,33 cada 20 ms` | Lo más que ha tardado en llegar un dato nuevo desde que está puesto. Se mira cada 20 ms: menos no puede salir. |
| `táctil: contesta, pero aún no dice su tamaño` | Es él, pero no ha leído su configuración. Se prueba cada 2 s. Si sigue, la ha perdido. |
| Deslizar no cambia la expresión | ¿Está apagado en «Movimiento»? ¿Es modo foto (solo vale el toque de dos dedos)? ¿Han pasado 0,7 s del anterior? ¿Es un solo dedo, y de lado? |
| El ojo no se cierra al dejar el dedo | Mismo orden: el interruptor, el modo foto y si el dedo se movía. Con 2 dedos exactos tarda 0,4 s, y con 3 o más vale 0,15 s aunque se muevan. |
| El modo foto no entra con dos dedos | Han de ser exactamente dos, los dos antes de 150 ms, y quitarlos antes de 400 ms y sin moverlos. Mira el interruptor «Modo foto con dos dedos». |
| Dice `dedo …` sin que nadie lo toque | Agua o algo pegado al cristal. A los 30 s ese ojo se abre, y no vuelve a contar hasta que se suelte del todo. |
| `otra placa: …`, `principal: …` | Texto a texto, en el [paso 10](#lo-que-dice-la-línea). Se da por perdida a los 1000 ms sin su estado, y su versión, a los 3000 sin presentarse. |
| `(… mensajes rotos)` | Los que no cuadran con su CRC-32, desde el arranque. Alguno es normal al encender una placa con la otra en marcha: empieza a escuchar a mitad de un mensaje. Al abrir un diseño no debería salir ninguno: lo que repite la principal cabe en los 64 KB. Si no dejan de subir: cable largo, masa floja, o bajar `kLinkBaud` en las dos. |
| `aire: no lo lleva`, `ventiladores: los lleva la principal` | Lo normal en la seguidora. Si sale en la izquierda, su GPIO31 está a masa. |
| No sale `giroscopio:` | Un programa de antes de la 0.25.0, o la seguidora, que no lo lleva. |
| `giroscopio: sin mirar` | Aún no ha empezado la tarea de los sensores. |
| `giroscopio: bien (BMI160)` | Mide. |
| `giroscopio: no contesta` | No está, o un cable (en 0x68). Se busca cada 2 s. El aire y los ventiladores siguen como siempre. |
| `giroscopio: contesta otra cosa (0x24)` | Otro chip: no se usa ni se le escribe nada. El número es lo que dice ser. |
| `giroscopio: contesta, pero falla` | Es un BMI160, pero no se le puede creer: no se queda con los ajustes, ha perdido la corriente un momento, da siempre lo mismo o tiene un eje en el tope. Se arranca otra vez cada 2 s. Si con la máscara quieta se repite, puede ser un módulo con menos ruido que el de Bosch: `kMostUseless`. |
| `aire: no contesta (0x76 ni 0x77)` | Cables, 3V3, `CS` a 3V3. Si no, el punto 11 de [«Lo que falta por mirar»](#lo-que-falta-por-mirar-en-una-placa). |
| `placa: sin medida` | El sensor de dentro del chip. A los 10 s, los ventiladores a tope. |
| `ventiladores: sin tomar` | Los pines siguen sueltos, a tope. Es lo normal hasta que hay medidas (10 s si no contesta el sensor de aire). Si sigue, no se ha podido poner el PWM: se vuelve a probar en cada vuelta. |
| Los ventiladores no paran nunca | ¿Contesta el sensor de aire? ¿Pasa «placa:» de 60 °C, en cualquiera de las dos? ¿Ha dejado de contestar la otra? |
| `red: …` | Texto a texto, en el [paso 12](#lo-que-dice-la-línea-de-la-red). Los KB de `interna` son los de la RAM que vale para la DMA, no toda. |
| `guardando…` | Se está escribiendo un paquete, o un ajuste que lleva más de 2 s. Un apagón a medias no rompe el archivo anterior, pero el cambio se pierde. |
| `sin guardar: …` y un archivo | Ese no se ha podido escribir. Se repite cada 10 s. |
| `sin guardar: la flash no se puede usar, …` | Ver «Borrar lo guardado». |
| La línea «# …» no sale | Con «Pantallas de la máscara» no cabe entre mensaje y mensaje. Cerrar la pestaña del panel no la suelta: hay que elegir otra máscara, o RST. |
| Un panel se queda parado, y otro va | El otro ha saludado por el otro puerto. En el primero, elegir otra vez la máscara. |
| El panel dice que la placa no contesta | Un panel de antes de esta versión (abre a 115 200), otro CH34x, o el archivo del otro chip. |
| El panel dice que el puerto no se abre | Lo tiene otra página u otro programa. |
| El panel dice «la máscara no ha contestado» | 20 s sin respuesta. También puede salir al bajar un paquete de más de 3 MB, sin que pase nada. |
| El panel dice que la placa se ha reiniciado | Mira `arranque:` en el saludo siguiente. |

## Lo que falta por mirar en una placa

Ya se ha visto en placas de verdad: instalar desde un ordenador, el panel por el cable, las dos pantallas, las dos placas
hablándose y la app por el cable. Lo de aquí abajo pide más que eso. Nada tiene una orden en el programa. Lo marcado con (P)
necesita una compilación de prueba.

1. **El instalador:** que encienda la flash de los chips v3.1 y v3.2, y el nombre que le da Windows al puerto.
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
    | Cámara | **no se sabe** | Hay que medirla. |
    | LEDs infrarrojos | unos 2 mA cada uno | La cuenta con 3,3 V y 1 kΩ. |

### Con la cámara puesta

Lo de la cámara que no se puede probar sin la placa, por orden. Antes, sin cámara: que la pantalla vaya como siempre y la
línea diga `cámara: no contesta (0x36)`.

1. **Que salga imagen:** que conteste en 0x36 y que el CSI reciba a 267 Mbit/s. Si no llega nada, `kCameraLaneMbps` a 200
   (el ejemplo de ESP-IDF) y a 400 (`esp_video`).
2. **Las imágenes por segundo.** Si no son 30 ± 2, corregir `kCameraVts`.
3. **La pantalla con la cámara en marcha,** 10 minutos. ESP-IDF no avisa si le faltan datos: hay que mirarla. Ni franjas, ni
   destellos azules, ni saltos, y los fps no por debajo de 32,9. Son dos cosas distintas las que pueden estropearla:
   - que la cámara invalide la caché, de 32 000 en 32 000 bytes, mientras la pantalla lee;
   - que las dos tengan la misma prioridad en la DMA, y la cámara la deje sin datos.
4. **Los mensajes del panel** con todo a la vez: subir un paquete grande con la cámara y la imagen puestas. Ni uno perdido.
5. **Quitar y poner la cinta de la cámara,** sin corriente cada vez, y arrancar sin ella: la pantalla, igual.
6. **Que se reinicie la pantalla con la cámara en marcha:** que vuelvan las dos. Si una DMA cortada a medias no vuelve hasta
   desenchufar, el remedio es abortar su canal (`dw_gdma_ll_channel_abort`).
7. **Cortar solo la cámara a media imagen,** con la pantalla encendida y sin soltar ningún cable. Con una velocidad que no
   valga en `kCameraLaneMbps` (punto 1) se abre y se cierra sola cada 5 s: la pantalla tiene que seguir igual. Y con la
   buena, una compilación de prueba (P) que la cierre a media imagen: que vuelva sola.
8. **La exposición y la ganancia a mano:** que cambien la imagen y que se queden. Si no, solo automático.
9. **Los tiempos:** los 10 ms por imagen son una estimación. Hasta 33 no se pierde ninguna.
10. **La pupila de verdad,** sin filtro (la BerryBase ya va así) y con LEDs: que se vea y que el detector la siga. Con el filtro no dice nada.
11. **El enfoque** a 4 o 5 cm del ojo (el de la BerryBase es fijo), el calor de la placa cerrada y el consumo con cámara y LEDs.
12. **Las dos cámaras a la vez,** con las placas unidas. Está escrito y probado en el PC; por un cable de verdad, no:
    - que la medida de la derecha llegue y que cada párpado siga a su ojo;
    - que, con solo la izquierda calibrada, la mirada sea la suya y no salte al guiñarlo;
    - que su imagen salga en el panel, entera y unas 2 veces por segundo;
    - que mientras tanto no bajen los fps de ninguna, no salgan mensajes rotos y los dos ojos sigan a la vez;
    - que al soltar un hilo de datos a media imagen el panel deje de enseñarla y, al volver, siga solo.

### Con el táctil

1. **Que conteste,** sin su pin de reinicio, y en qué estado queda tras RST y tras desenchufar: `táctil: bien (GT928)` en las dos. Si
   dice `encendido por 0x94`, que la pantalla ni parpadee en ese momento, y entonces ya se puede escribir siempre al encenderla.
2. **Los ejes:** un dedo a las once del reloj, en cada pantalla (`boards/p4_round4c_x2.h`).
3. **Que la pantalla no lo note:** los fps y la luz, tocando con la mano entera, y con la cámara puesta.
4. **Que al soltar diga siempre 0 dedos,** también con la mano entera. Si no, ese ojo se queda cerrado hasta los 30 s. Para saber si
   se puede notar antes: un dedo quieto 10 s, y mirar el `cada … ms` de la línea. Si ronda los 20, el GT928 repite con el dedo quieto.
5. **La RAM libre** antes y después: tiene que bajar menos de 1 KB.
6. **Los gestos, ojo a ojo,** con los números de la tabla del diseño (`docs/superpowers/specs/2026-12-29-tactil-foto-giroscopio-design.md`):
   que deslizar cambie de expresión en los dos ojos y no dos veces seguidas, que dejar el dedo cierre solo ese ojo, que dos dedos
   entren y salgan del modo foto, y que una mano que se posa resbalando cierre al pararse.
7. **Un dedo que cruza de un ojo al otro** cuenta una sola vez, aunque tarde más de 0,7 s.
8. **Con el dedo puesto en la pantalla derecha,** soltar el cable entre placas: ese ojo se abre.
9. **Si el agua lo confunde,** y si a la cámara o a la luz de la pantalla les molesta compartir el I²C.
10. **Con el brillo del modo foto al 100 %,** cuántas rayas quedan en una foto.
11. **El ojo que se apaga a los 5 segundos** (0x94): si pasa, y si lo arregla apagar los tres gestos. Es la primera vez que se escribe ese registro en una placa de verdad.

### Con el giroscopio

Antes, sin él: que la línea diga `giroscopio: no contesta` y el aire y los ventiladores sigan como siempre.

1. **Que conteste:** `giroscopio: bien (BMI160)` en menos de 3 s. Si dice `contesta otra cosa (0x…)`, el módulo trae otro chip: apuntar el número.
2. **Enchufarlo y desenchufarlo con la máscara encendida:** `no contesta` y otra vez `bien` a los 2 o 3 s, sin que se pierda el aire.
3. **`get_imu` con la máscara quieta en la mesa:** `accel` tiene que pesar entre 0,8 y 1,2 g, y `rate`, menos de 10 °/s por eje. Con los
   ventiladores a tope, que no baile más de 1 °/s ni de 0,05 g: si baila más, el cero no se aprende.
4. **`samples` de `get_imu`:** unas 100 por segundo.
5. **Quieta un rato,** que la línea siga en `bien (BMI160)`. Si pasara a `contesta, pero falla`, ese módulo tiene menos ruido que el de Bosch, y hay que subir `kMostUseless`.
6. **«Cómo está puesto»** con la máscara puesta, y que después los ojos vayan hacia donde se gira la cabeza (y no al revés).
7. **La RAM interna libre y los fps** de la línea, antes y después.

### Con las dos placas

En este orden. El cable va soldado: para el 7 hace falta un conector en los hilos de datos, o un cable de pruebas. **El 2, el 7,
el 9 y el 11 piden un USB en cada placa, o una apagada: solo antes de unir los `VSYS`.** Después, un solo USB a la vez.

1. **Cada una sola con este programa: igual que antes.** La «RAM libre» baja unos 10 u 11 KB respecto a la 0.23.0, también con
   la red apagada, y no es un fallo: 5,8 fijos y 3,9 de `esp_timer` por la WiFi, y 1 por la toma. Con el puente o sin él, lo
   mismo: los búferes del cable van en la PSRAM. Si baja 2 KB más que eso, algo va donde no debe.
2. **Una encendida y la otra apagada, en los dos sentidos** (antes de unir los `VSYS`)**:** la apagada no revive por el cable. Con 1 kΩ le llegan, como
   mucho, 3,3 V ÷ 1000 Ω = 3,3 mA.
3. **Las dos encendidas:** `bien` en las dos líneas y, a los 10 minutos, ningún mensaje roto más que los del arranque.
   Si los hay a 2 000 000 baudios con las resistencias puestas, el cable es demasiado largo o falta la masa.
4. **Vídeo a cámara lenta** de los dos ojos parpadeando: la diferencia, como mucho un barrido (15,2 ms). Y que los `fps`
   de la seguidora sean los de la principal.
5. **Cambiar de diseño** y cronometrar la copia (el camaleón, 1–2 s; uno de 341 KB, unos 3 s). El ojo izquierdo no da
   tirones.
6. **Arrastrar el giro y el brillo del ojo derecho** desde el panel: va cambiando mientras se arrastra.
7. **Soltar un hilo de datos en marcha y volver a ponerlo** (antes de unir los `VSYS`)**.** Al segundo, la seguidora va sola; a los 10 s, ventiladores
   a tope; al volver, todo como antes. Repetirlo a media copia, y reiniciando cada placa. La masa no se suelta nunca con
   corriente.
8. **Con la seguidora más caliente que la principal,** los ventiladores van a la velocidad que le toca a la de la
   seguidora. Los grados de las dos salen en la línea.
9. **Las dos por USB al ordenador** (antes de unir los `VSYS`)**:** el panel abre la del ojo izquierdo. Con solo la derecha, sale el aviso.
10. **Una placa con otra versión** (cambiar `PROJECT_VER` sin commit): el panel y la línea lo dicen, y a los 10 s la principal le pone la
    suya.
11. **Con la otra placa apagada, o un hilo de datos suelto** (antes de unir los `VSYS`)**,** la que queda encendida no pierde fps ni mensajes del
    panel.
12. **Cuánto tarda la seguidora en abrir un diseño.** Lo hace al recibir el último trozo, en la tarea principal: si pasa
    de 1 s, la principal dice `ha dejado de contestar` un momento. No es un fallo, pero hay que saberlo.

### Actualizar la otra placa

En este orden, con las dos ya en la 0.25.0 por su USB-C. Otra versión se hace cambiando `PROJECT_VER`, sin commit.

1. **Instalar la 0.25.0 encima de la 0.24.2,** en las dos: los diseños, los ajustes y el nombre siguen ahí.
2. **La «RAM libre» de las dos,** en reposo: no más de 4 KB menos que con la 0.24.2.
3. **Una versión nueva solo en la principal,** con las líneas de las dos a la vista si se puede: cuánto tarda la copia, que los `fps` no
   bajen en ninguna de las dos mientras copia, y ningún mensaje roto. Es lo que más importa: si borrar la flash para el ojo derecho o pierde
   letras del cable, se ve aquí.
4. **El reinicio de la derecha:** cuántos segundos se queda en negro, que diga `a prueba con su programa` y que al minuto deje de decirlo.
   Al apagar y encender, sigue con el nuevo.
5. **Otra encima,** también por el cable: la segunda vez escribe en el otro sitio.
6. **Quitar la corriente a media copia, y otra vez con el programa a prueba.** Tiene que volver el de antes, y empezar solo al encenderla.
7. **Una versión que no hable por el cable** (quitar `answer()` de `main.cpp`, sin commit): a los dos minutos vuelve la de antes, y a los tres
   intentos la principal lo dice y lo deja. «Intentarlo otra vez» empieza de nuevo.
8. **Instalar por el USB-C de la derecha** estando en el segundo sitio: arranca la que se instala.

### Con un solo enchufe

1. **Los hilos `VSYS`–`VSYS` y `GND`–`GND`,** con un cargador en la principal: los voltios en la seguidora y la corriente total, con el
   brillo al 100 %. Los 1,8 A y los 2,1 A son una cuenta.
2. **Que el ordenador y el móvil vean la placa por la toma,** como `0x303A:0x1001`, y que el panel entre.
3. **Cuánto tarda una pareja de pantallas por ella,** y si mientras tanto se pierden mensajes por el puente o por el cable entre
   placas: son 64 bytes por interrupción, en el núcleo 1.
4. **Con un cargador o una batería en la toma,** que la placa note que no hay nadie y no espere.
5. **Desenchufar a mitad de un mensaje y volver a enchufar.** Y, tras un reinicio, si el ordenador sigue viendo el puerto.
6. **Instalar en la principal por la toma:** desde un ordenador, y desde la app: si la placa se va del USB al
   reiniciarla, la página lo dice y manda al USB-C de la placa.

### Con la red

1. **Si la red sale antes de 3,8 s.** Que el C6 contesta y su programa vale ya se ha visto (2026-12-29).
2. **La RAM interna:** si hay 40 KB libres para encenderla, y cuántos quedan con dos móviles.
3. **Los fps y el «ojo … ms»,** con la red y un móvil mirando: no deben bajar más de un 5 %.
4. **Encenderla y apagarla diez veces,** y que la memoria libre quede igual.
5. **El C6 que se cae con un móvil recibiendo:** que la placa siga en pie y la red vuelva a los 10 s.
6. **La corriente al encenderla,** y qué pasa con un cargador corto: `bajón de tensión`, o apagarse del todo.
7. **La semilla de la clave:** que el ruido dé lo que dice ESP-IDF y no estorbe al sensor de temperatura.
8. **Las dos placas:** cuánto va sola la seguidora mientras la principal se para, y si se juntan bien después.

### Instalar desde la app

Ya se ha instalado así en dos placas (2026-12-29). Falta apuntar:

1. **Si el CH343 entra solo en el modo de instalar, con las señales que manda Android.** De esa vez no se sabe. Si no entra, quedan BOOT
   y RESET.
2. **Cuánto tarda de verdad,** y que la pantalla del móvil no se apague mientras.
3. **Que al acabar la placa se reinicie sola.**
4. **Que el móvil dé corriente bastante** con la pantalla puesta.
