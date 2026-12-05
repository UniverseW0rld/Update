# Respondiendo dudas — proyecto `youtube`

Notas sobre por qué la app va rápida y cómo gestiona memoria, vídeo y transmisión.
Todo sale de leer el código del proyecto (`C:\Users\ALVARO\Documents\GitHub\youtube`)
y los comentarios de medición que ya lleva dentro. **No se midió nada en la box**;
los números citados son los que el propio código anota.

---

## 1. ¿Ocupa memoria al ver muchos vídeos? ¿Limpia caché?

No se acumula, pero no es porque «limpie» nada: es que **reutiliza las mismas
piezas** en vez de crear unas nuevas cada vez.

- **La tubería de vídeo se recicla.** `player/pipeline.ts` mantiene un solo
  `MediaSource` con su búfer de vídeo y su búfer de audio, y lo pasa de un vídeo
  al siguiente. El comentario del archivo dice por qué: destruirla bloquea la app
  unos **950 ms** en la tele con VP9 (unos 270 ms con H.264). Así que no la
  destruye, la vacía y la vuelve a llenar.
- **Los búferes se recortan solos.** En `player/pipeline.ts:389` hay un
  `remove()` que borra lo ya visto del búfer. No guarda el vídeo entero en
  memoria, solo una ventana alrededor de donde vas.
- **Las páginas no se guardan en memoria, se guardan en disco.**
  `api/page-store.ts` deja las últimas páginas de canal en IndexedDB, no en RAM.
  Cada página pesa entre 280 y 410 KB. Guarda un número limitado y tira las
  viejas.
- **El worker se apaga cuando no se usa.** `api/off-thread.ts` arranca el worker
  cuando hay una petición y **lo termina tras un rato sin usarse, justamente para
  liberar su memoria**.

Lo de limpiar caché es otra cosa aparte: es la pantalla **Cleaner**
(`views/cleaner.ts`, con su parte Java en
`android/app/src/main/java/com/bolli/youtube/MainActivity.java:899`). Eso lo
lanzas tú a mano y borra la caché de **otras** apps de la box, con root. No se
ejecuta al ver un vídeo.

---

## 2. ¿Pantalla completa va rápido porque usa el vídeo de Android y no la CPU?

Sí, eso es exactamente. Y el propio código lo explica en `android/native.ts:1-7`:

> *el `<video>` de la WebView lo dibuja la GPU dentro de la imagen de la página:
> 4K y 60 fps dan tirones en la mayoría de teles.*

Lo que hace en vez de eso: el vídeo se reproduce en el **reproductor propio de
Android (Media3)**, en **una capa aparte debajo de la página**, y la página se
vuelve transparente justo en el hueco donde va la imagen. Es el mismo truco que
usa la app oficial.

La diferencia está en que el vídeo nunca pasa por la página. En una WebView, cada
fotograma tiene que acabar metido dentro del dibujo de la página; en una capa
propia, el descodificador escribe directo a la pantalla.

Y sí, es descodificación por **hardware**: en `MainActivity.java:645-660`
consulta `MediaCodecList` para ver qué descodificadores trae el chip, con un
parámetro `hardwareOnly`, y el comentario dice «AV1 solo por hardware».

Un detalle importante: **la app es la misma en los dos casos**. `native.js`
comprueba si el envoltorio de Android trae el reproductor; si no está, el vídeo
cae en el `<video>` de la WebView. Funciona, pero ahí sí notarías los tirones en
4K.

---

## 3. ¿Por qué abre rápido y todo carga rápido?

Por varias cosas sumadas, no una sola:

- **No hay framework.** Es TypeScript que compila a un único archivo JavaScript
  ES5 (`app.js`). Sin React, sin Angular, sin Vue. No hay un árbol de componentes
  que montar antes de pintar nada.
- **Carga desde `file://`, no desde la red.** La app está dentro del APK. No hay
  DNS, ni TLS, ni descarga de la interfaz.
- **El parseo pesado no bloquea la pantalla.** Esto es lo que más se nota al
  navegar. Una página de canal son de 0,5 a 1,4 MB de JSON; procesarla bloquea la
  página entre **0,3 y 0,5 segundos** en la tele. `api/off-thread.ts` lo manda a
  un worker, y hace dos cosas astutas: **arranca el worker cuando hace la
  petición**, no cuando llega la respuesta (así ya está listo), y devuelve el
  resultado **como JSON en vez de como objeto**, porque leer JSON es unos
  **160 ms más rápido** que el clonado estructurado.
- **Las páginas visitadas ya están en disco.** En la tele, abrir IndexedDB tarda
  unos 125 ms la primera vez, y luego **leer una página son unos 12 ms**. Volver
  a un canal es instantáneo.
- **El diseño es un lienzo fijo de 1280×720** que se escala al panel. No hay
  recálculo de diseño responsive.

---

## 4. Los saltos en la línea de tiempo: ¿cómo van tan rápido?

Aquí hay dos cosas distintas, y conviene separarlas.

**Lo que hace que *parezca* instantáneo** (`player/jump-keys.ts`): al pulsar
flecha, **no salta de inmediato**. Suma los saltos: cada pulsación añade 10
segundos, y si mantienes la tecla salta cada vez más lejos. **El salto real solo
se ejecuta cuando dejas de pulsar.** Así, pulsar diez veces es *un* salto de 100
segundos, no diez saltos seguidos. Es lo mismo que hace el reproductor de
YouTube.

**Lo que hace que el salto real sea rápido:** el reproductor habla DASH
(`player/dash.ts`, 93 KB). El vídeo está partido en trozos indexados, así que
para ir al minuto 40 pide por rango de bytes solo el trozo que contiene ese
punto. No descarga nada de en medio.

Y hay otro detalle: cuando saltas, **recorta el búfer**
(`player/pipeline.ts:389`) en vez de tirar la tubería entera. Si la tirara,
serían esos 950 ms de bloqueo en cada salto.

---

## 5. ¿Al elegir un vídeo carga rápido por la tarjeta de vídeo?

**No, eso es otra cosa.** La tarjeta de vídeo descodifica, pero no hace que
*empiece* antes. Que arranque rápido viene de dos trucos que no tienen nada que
ver con el hardware:

- **Lo carga antes de que lo pidas.** En `player/own-player.ts` hay un tipo de
  carga llamado `ahead`, para «un vídeo que ya descansó en su casilla». Es decir:
  **si dejas el cursor quieto sobre un vídeo, empieza a cargarlo antes de que
  pulses OK.** Por eso ese caso tiene un presupuesto de arranque de solo
  **600 ms**, frente a los 1300 de un vídeo normal o los 5000 de uno por SABR.
  Cuando pulsas OK, ya estaba medio cargado. También precarga el siguiente vídeo
  antes de que acabe el actual.
- **Pide los datos en una sola petición.** `api/onesie.ts` es el mecanismo que
  usa la app de YouTube para TV: manda la petición del reproductor **cifrada
  dentro de un solo POST** a `/initplayback` y recibe la respuesta del reproductor
  de vuelta. Una ida y vuelta en lugar de varias.

Lo de la barra de carga también está pensado para eso: en
`player/own-player.ts:226` la barra se llena de forma suavizada para estar «al
90 % cuando el vídeo toca», o sea, calibrada para que la espera se sienta corta.

---

## 6. ¿Qué tecnología usa para transmitir? ¿DIAL, DLNA, Cast?

**DIAL y el Lounge de YouTube. Ni DLNA ni Google Cast.** Son dos piezas con dos
trabajos distintos:

**DIAL** (`android/app/src/main/java/com/bolli/youtube/DialServer.java`) solo
sirve para *encontrar y abrir*. Es un servidor pequeño en la box que responde al
descubrimiento del móvil, hace que la app aparezca en la lista de transmitir,
abre la app y le pasa el código de emparejamiento. Es lo que escribe
`<friendlyName>` con el nombre del aparato.

**El Lounge** (`api/lounge.ts`, 22 KB, y `cast.ts`, 27 KB) es el que hace el
trabajo de verdad. Es el mismo protocolo que usa el «Reproducir en la TV» de
YouTube: la tele se registra como una «pantalla» en los servidores de YouTube y
el móvil se une a ella. La lista del móvil se convierte en la cola del
reproductor, y el móvil controla reproducir, pausa, saltos, volumen, subtítulos y
hasta las flechas del mando.

**Por qué va rápido:** porque **el vídeo nunca pasa por el móvil**. El móvil solo
manda el id del vídeo. La tele lo descarga directamente de YouTube con su propio
reproductor, a su calidad y con su descodificador por hardware. Eso es lo
contrario de DLNA, donde el móvil sirve el archivo, y también distinto de Cast
reflejando pantalla.

Dos detalles que están en el código, por si sirven:

- El canal de vuelta usa **BrowserChannel** de Google: una conexión que queda
  abierta por la que llegan los comandos del móvil en streaming, sin preguntar
  cada rato. Por eso la pausa desde el móvil es inmediata.
- **El móvil cuenta el tiempo él solo.** La tele solo le avisa cuando cambia el
  vídeo o su estado. Mucho menos tráfico.

---

## Si quieres números reales

Estos datos son los que el código anota, medidos por quien lo escribió. Para
medir en tu box hay dos herramientas ya dentro del proyecto: `debug.ts` y
`core/perf.ts`.

---

## Resumen en una tabla

| Pregunta | Respuesta corta | Dónde está |
| --- | --- | --- |
| ¿Se acumula memoria? | No: recicla la tubería y recorta los búferes | `player/pipeline.ts` |
| ¿Vídeo por hardware? | Sí: Media3 en capa aparte, no el `<video>` de la WebView | `android/native.ts` |
| ¿Por qué abre rápido? | Sin framework, desde `file://`, parseo en worker | `api/off-thread.ts` |
| ¿Por qué los saltos van rápidos? | Suma los saltos y solo ejecuta uno, al soltar | `player/jump-keys.ts` |
| ¿Por qué arranca rápido un vídeo? | Precarga al dejar el cursor quieto, y una sola petición | `player/own-player.ts`, `api/onesie.ts` |
| ¿Cómo transmite? | DIAL para encontrar, Lounge para controlar | `cast.ts`, `api/lounge.ts` |
