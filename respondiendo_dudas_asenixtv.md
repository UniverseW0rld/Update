# Respondiendo dudas — proyecto `youtube`

Por qué la app va rápida, y cómo gestiona memoria, vídeo y transmisión.

Las preguntas van **en el orden en que las vives tú**: abres la app, navegas,
eliges un vídeo, lo ves, saltas dentro de él, y al final transmites desde el
móvil. La última sección es la memoria, que es lo que pasa después de un buen
rato de uso.

Todo sale de leer el código del proyecto (`C:\Users\ALVARO\Documents\GitHub\youtube`)
y los comentarios de medición que ya lleva dentro. **No se midió nada en la box**;
los números citados son los que el propio código anota.

**Índice**

*Qué es el proyecto*

- [0. ¿Qué es esto, en una frase?](#0-qué-es-esto-en-una-frase)
- [A. ¿Cómo puede ser la misma app en una LG y en una Android TV?](#a-cómo-puede-ser-la-misma-app-en-una-lg-y-en-una-android-tv)
- [B. ¿Por qué el código compila a ES5, que es tan viejo?](#b-por-qué-el-código-compila-a-es5-que-es-tan-viejo)

*Por qué va rápido (en el orden en que lo vives)*

1. [Abres la app: ¿por qué arranca rápido?](#1-abres-la-app-por-qué-arranca-rápido)
2. [Navegas: ¿por qué las páginas cargan rápido?](#2-navegas-por-qué-las-páginas-cargan-rápido)
3. [Eliges un vídeo: ¿empieza rápido por la tarjeta de vídeo?](#3-eliges-un-vídeo-empieza-rápido-por-la-tarjeta-de-vídeo)
4. [Lo ves en pantalla completa: ¿va fluido porque usa el vídeo de Android?](#4-lo-ves-en-pantalla-completa-va-fluido-porque-usa-el-vídeo-de-android)
5. [Saltas en la línea de tiempo: ¿cómo van tan rápido?](#5-saltas-en-la-línea-de-tiempo-cómo-van-tan-rápido)
6. [Transmites desde el móvil: ¿DIAL, DLNA o Cast?](#6-transmites-desde-el-móvil-dial-dlna-o-cast)
7. [Después de muchos vídeos: ¿ocupa memoria? ¿limpia caché?](#7-después-de-muchos-vídeos-ocupa-memoria-limpia-caché)

*Qué tiene la app que el YouTube normal no tiene*

- [C. ¿Cómo se salta la publicidad y los patrocinios?](#c-cómo-se-salta-la-publicidad-y-los-patrocinios)
- [D. ¿Qué son DeArrow y Return YouTube Dislike?](#d-qué-son-dearrow-y-return-youtube-dislike)
- [E. ¿Qué hacen los filtros?](#e-qué-hacen-los-filtros)
- [F. ¿Puedo cambiarle el aspecto?](#f-puedo-cambiarle-el-aspecto)
- [G. ¿Qué es la pantalla Cleaner?](#g-qué-es-la-pantalla-cleaner)

*Cómo habla con YouTube*

- [H. ¿Cómo consigue el vídeo sin usar la web de YouTube?](#h-cómo-consigue-el-vídeo-sin-usar-la-web-de-youtube)
- [I. ¿Qué es eso de SABR que sale en los tiempos de carga?](#i-qué-es-eso-de-sabr-que-sale-en-los-tiempos-de-carga)
- [J. ¿Cómo funciona iniciar sesión, y es seguro?](#j-cómo-funciona-iniciar-sesión-y-es-seguro)
- [K. ¿Qué datos míos salen del aparato?](#k-qué-datos-míos-salen-del-aparato)

*Mantenimiento*

- [L. ¿Cómo sé qué falló si la app da un problema?](#l-cómo-sé-qué-falló-si-la-app-da-un-problema)
- [M. ¿Cómo se compila y se instala?](#m-cómo-se-compila-y-se-instala)

---

## 0. ¿Qué es esto, en una frase?

Un cliente de YouTube propio para televisores, escrito desde cero, que genera
**dos instaladores desde el mismo código**: un `.ipk` para televisores LG (webOS)
y un `.apk` para Android TV y Google TV.

No es la app de YouTube modificada ni un navegador apuntando a youtube.com. Es
una aplicación propia que habla directamente con los servidores de YouTube y
dibuja su propia interfaz.

Lo que tiene de más que la app oficial: salta patrocinios, quita el clickbait de
los títulos, filtra lo que no quieres ver, te deja cambiarle el aspecto, y
recupera los dislikes.

---

## A. ¿Cómo puede ser la misma app en una LG y en una Android TV?

Porque la interfaz es una página web, y lo que cambia es solo el envoltorio.

Todo el código de la app (`main.ts` y las carpetas `api/`, `player/`, `ui/`,
`views/`, `core/`) es TypeScript que no sabe en qué aparato está. Lo único que
sabe es a quién preguntarle las cosas del aparato, y eso vive en un solo archivo:
`core/platform.ts`.

Ahí dentro hay dos caminos:

- **En una LG**, habla con webOS a través de `PalmSystem` y de los servicios Luna
  (`core/luna.ts`).
- **En Android**, la app Java mete un objeto en la página llamado
  `window.BolliAndroid`, y la página le pide por ahí lo que necesita del sistema.

Así que la misma línea de código funciona en las dos, y cada plataforma solo
añade lo suyo. El reproductor nativo de Android es el mejor ejemplo: si el
envoltorio lo trae, se usa; si no, la app cae al `<video>` del navegador sin
enterarse.

---

## B. ¿Por qué el código compila a ES5, que es tan viejo?

Por los televisores LG viejos, y está explicado en `COMPILAR.md`.

El motor de webOS 3.x **es Chrome 38**. No entiende clases ni la sintaxis moderna
de JavaScript. Y hay un detalle curioso: esbuild, que es lo que empaqueta la app,
**no sabe convertir a un objetivo tan antiguo** (falla con «Transforming class
syntax to the configured target environment is not supported yet»).

Por eso la compilación va en dos pasos, y el orden importa:

1. **`tsc`** convierte el TypeScript a JavaScript ES5 en `build/es5/`.
2. **esbuild** junta ese ES5 en un solo archivo y lo minifica.

Lo mismo explica otra cosa que si no parece rara: **Chrome 38 no tiene variables
CSS**, así que cada tema es una hoja de estilos entera en vez de un puñado de
variables (`ui/theme.ts`). Y la app trae su propio AES en JavaScript puro
(`api/aes.ts`) porque el Web Crypto de esas teles no lo tiene.

Pagar ese precio es lo que hace que funcione en una tele de 2015.

## 1. Abres la app: ¿por qué arranca rápido?

Dos razones, las dos de estructura:

- **No hay framework.** Es TypeScript que compila a un único archivo JavaScript
  ES5 (`app.js`). Sin React, sin Angular, sin Vue. No hay un árbol de componentes
  que montar antes de pintar nada.
- **Carga desde `file://`, no desde la red.** La app está dentro del APK. No hay
  DNS, ni TLS, ni descarga de la interfaz.

Y una tercera que ayuda mientras usas la app: **el diseño es un lienzo fijo de
1280×720** que se escala al panel. No hay recálculo de diseño responsive cada vez
que algo cambia.

---

## 2. Navegas: ¿por qué las páginas cargan rápido?

Esto es lo que más se nota moviéndose por canales, y donde está el truco más
bonito del proyecto.

**El parseo pesado no bloquea la pantalla.** Una página de canal son de 0,5 a
1,4 MB de JSON; procesarla bloquea la página entre **0,3 y 0,5 segundos** en la
tele. `api/off-thread.ts` lo manda a un worker, y hace dos cosas astutas:

- **Arranca el worker cuando hace la petición**, no cuando llega la respuesta.
  Así ya está listo y esperando cuando los datos entran.
- **Devuelve el resultado como JSON en vez de como objeto**, porque leer JSON es
  unos **160 ms más rápido** que el clonado estructurado.

**Las páginas visitadas ya están en disco.** `api/page-store.ts` las guarda en
IndexedDB. En la tele, abrirla tarda unos 125 ms la primera vez, y luego **leer
una página son unos 12 ms**. Volver a un canal es instantáneo.

---

## 3. Eliges un vídeo: ¿empieza rápido por la tarjeta de vídeo?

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

## 4. Lo ves en pantalla completa: ¿va fluido porque usa el vídeo de Android?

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

## 5. Saltas en la línea de tiempo: ¿cómo van tan rápido?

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

Y hay otro detalle, que enlaza con la última sección: cuando saltas, **recorta el
búfer** (`player/pipeline.ts:389`) en vez de tirar la tubería entera. Si la
tirara, serían 950 ms de bloqueo en cada salto.

---

## 6. Transmites desde el móvil: ¿DIAL, DLNA o Cast?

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

## 7. Después de muchos vídeos: ¿ocupa memoria? ¿limpia caché?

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
  `api/page-store.ts` usa IndexedDB, no RAM. Cada página pesa entre 280 y 410 KB.
  Guarda un número limitado y tira las viejas.
- **El worker se apaga cuando no se usa.** `api/off-thread.ts` arranca el worker
  cuando hay una petición y **lo termina tras un rato sin usarse, justamente para
  liberar su memoria**.

Lo de limpiar caché es otra cosa aparte: es la pantalla **Cleaner**
(`views/cleaner.ts`, con su parte Java en
`android/app/src/main/java/com/bolli/youtube/MainActivity.java:899`). Eso lo
lanzas tú a mano y borra la caché de **otras** apps de la box, con root. No se
ejecuta al ver un vídeo.

---

# Qué tiene la app que el YouTube normal no tiene

## C. ¿Cómo se salta la publicidad y los patrocinios?

Son **dos cosas distintas**, y conviene no confundirlas.

**Los anuncios de YouTube** no se saltan: simplemente no llegan. La app pide el
vídeo como lo pide la app de YouTube para TV y se queda con las pistas de vídeo y
audio. No carga el reproductor de YouTube, así que no hay dónde meter un anuncio.
En los directos sí aparecen pausas publicitarias, y el código las trata aparte
(`api/sabr.ts` habla de pedirle al servidor los segmentos propios del directo en
vez del anuncio).

**Los patrocinios dentro del vídeo** (el «esto va de nuestro patrocinador», la
intro, el «suscríbete») sí se saltan, y eso es **SponsorBlock**
(`api/sponsorblock.ts`). Son trozos que marcan los propios espectadores. En
Ajustes eliges qué categorías saltar.

Lo bonito es **cómo lo pregunta sin delatar qué estás viendo**: no manda el id
del vídeo. Manda **los primeros 4 dígitos hexadecimales del SHA-256 del id**, y
el servidor le devuelve *todos* los vídeos que empiezan por ese trozo. La app
busca el suyo en la lista. Así el servicio nunca sabe qué estás viendo.

Si no hay respuesta o no hay trozos marcados, el vídeo se reproduce tal cual.

---

## D. ¿Qué son DeArrow y Return YouTube Dislike?

Dos servicios de la comunidad que la app usa para arreglar cosas que YouTube
quitó o empeoró.

**DeArrow** (`api/dearrow.ts`) cambia **títulos y miniaturas con clickbait** por
los que proponen y votan sus usuarios. Tiene dos modos: el clásico, que cambia
todo lo que tenga propuesta, y el «casual», que respeta los títulos que sus
usuarios votaron como correctos. Para las miniaturas puede usar un fotograma
propuesto, o uno al azar si no hay ninguno.

Dos detalles de cómo está hecho, que explican que no se note:

- **Guarda las respuestas unos días en el aparato**, así que las páginas que se
  dibujan al arrancar ya salen con los títulos corregidos de entrada.
- **Un «no hay nada propuesto» solo lo cree medio día.** Pasado eso lo vuelve a
  preguntar, pero **por detrás**: la página no espera, y lo muestra la próxima vez
  que se dibuje.

Si DeArrow falla o no tiene nada, se queda el título y la miniatura de YouTube.

**Return YouTube Dislike** (`api/dislikes.ts`) recupera el número de dislikes, que
YouTube ya no muestra. No es el número real: es una **estimación** a partir de los
usuarios de la extensión y de los recuentos archivados antes de que YouTube los
escondiera. Se pide al abrir un vídeo y se guarda un rato, porque su API no admite
más de 100 peticiones por minuto. De paso trae los likes, que se usan en la ficha
de las listas.

---

## E. ¿Qué hacen los filtros?

Ajustes › Filtros (`api/filters.ts`). Esconden cosas que no quieres ver:

- **Por tipo de tarjeta**, y distinto en cada pantalla: directos, estrenos, ya
  vistos, mixes, listas, solo para miembros.
- **Por duración**: esconder lo más corto o lo más largo de X.
- **Canales enteros**, por nombre.
- **Palabras clave** en títulos, nombres de canal y nombres de las filas del
  inicio.
- **Filas enteras del inicio**, por tipo o por nombre.

Lo interesante es **dónde** se aplican: justo donde se dibujan las filas. Eso
tiene dos consecuencias que se notan al usarlo:

- **Cambiar un filtro no pide nada a YouTube.** Es instantáneo.
- **También filtra las filas que estaban guardadas** del uso anterior.

Y hay un atajo de «filtros sí/no» que los apaga todos para esa sesión, sin
guardar el cambio. Para cuando quieres ver algo que normalmente escondes.

Un detalle del código, por si te lo preguntas: los canales se esconden **por
nombre, no por id**, porque una tarjeta de vídeo no trae el id del canal, solo su
nombre.

---

## F. ¿Puedo cambiarle el aspecto?

Mucho más de lo que esperarías. Es de las partes más grandes del proyecto:
`views/settings.ts` son 135 KB y `views/colour-page.ts` otros 44 KB.

Un tema (`ui/theme.ts`) son tres cosas a la vez:

- **Una hoja de estilos**: colores, tipografías, cómo se ve el foco.
- **Las medidas**: los tamaños con los que se colocan las cosas, con los que se
  desplaza la pantalla y con los que se piden las miniaturas.
- **Las disposiciones**: qué forma tienen las pantallas. Y aquí hay un detalle
  que está bien pensado: **lo que tú elijas en Ajustes manda sobre lo que pida el
  tema.**

Encima de eso hay: modo claro, colores a tu gusto, tamaños de letra
(`views/text-size-page.ts`), iconos (`views/icon-page.ts`), logos propios
(`ui/custom-logos.ts`) y poder **guardar tu combinación** como un look propio.

Trae unas 13 tipografías (Inter, Atkinson Hyperlegible, Bricolage Grotesque,
Barlow Condensed, VT323 y más), todas con licencia libre, incluidas en el APK.

---

## G. ¿Qué es la pantalla Cleaner?

Un limpiador de espacio para la TV box, que no tiene nada que ver con ver vídeos
(`views/cleaner.ts`, 46 KB, con su parte Java en `MainActivity.java`).

Hace dos cosas:

- **Lista las apps instaladas** con su tamaño, agrupadas por lo que pasa si las
  quitas. Eso es lo que está escrito en `app_tv_box.md`: las 94 apps de tu box
  p291, separadas en «no quitar nunca», «tuyas», «se pueden quitar» y «del
  fabricante».
- **Borra caché**, con root si la box lo tiene (la p291 sí). Caché de otras apps,
  informes de fallos, archivos huérfanos.

Y hay dos cosas que **no toca a propósito**, con el motivo escrito en el código:

- **`/data/dalvik-cache`** (unos 170 MB): es código ya compilado. Borrarlo hace
  que la box tarde muchísimo en arrancar.
- **`/data/local/tmp`** (unos 155 MB): herramientas que pusiste a mano
  (`frida-server`, `node`, `busybox`).

---

# Cómo habla con YouTube

## H. ¿Cómo consigue el vídeo sin usar la web de YouTube?

Se presenta como la app de YouTube para televisores y usa sus mismas peticiones
internas (`api/youtube.ts`, lo que se llama *innertube*). Pide la información del
vídeo y recibe la lista de pistas de vídeo y audio por separado, cada una en
varias calidades.

A partir de ahí el reproductor es todo suyo: `player/dash.ts` (93 KB) parte las
peticiones por rangos de bytes, `player/ladder.ts` y `player/auto-quality.ts`
deciden la calidad según cómo vaya la red, y `player/pipeline.ts` le da los trozos
al descodificador.

También trae un motor aparte para los **vídeos protegidos** contra copia
(`player/drm-engine.ts`, 41 KB), los que YouTube solo manda en ese formato. Esos
se reproducen con el sistema de claves que traiga el aparato.

Ahí hay un detalle que el código documenta con fecha, y que explica una espera
que si no parecería un fallo: en la mayoría de esos vídeos **el servidor deja la
conexión abierta sin mandar nada durante unos 3 segundos** tras la respuesta del
reproductor. La app corta y vuelve a pedir, igual que hace la app de YouTube. Si
tras varios intentos no llega nada, ofrece el reproductor de YouTube.

---

## I. ¿Qué es eso de SABR que sale en los tiempos de carga?

Es la forma nueva en la que YouTube sirve el vídeo, y por eso tiene un presupuesto
de arranque mucho más largo (5000 ms frente a 1300). Está en `api/sabr.ts` y
`api/sabr-stream.ts`.

En resumen: en vez de darte una dirección de la que descargar los trozos, **el
servidor decide qué trozos te manda**. La app le envía una petición en formato
protocol buffers diciéndole qué tiene ya en el búfer, y el servidor le contesta
con lo que toca. Es más trabajo para el cliente, y por eso tarda más en arrancar.

Para los directos usa lo mismo (`player/live-sabr.ts`): la petición apunta a un
punto del tiempo propio del directo, y **si un trozo aún no existe, el servidor lo
espera** en vez de dar error.

---

## J. ¿Cómo funciona iniciar sesión, y es seguro?

Es el mismo mecanismo de la app de YouTube para TV: el **flujo OAuth de
dispositivo** (`api/signin.ts`, `views/signin.ts`). La tele pide un código, tú lo
pones en `yt.be/activate` desde el móvil o el ordenador, y la tele va preguntando
a Google hasta que lo aceptas.

**La contraseña nunca se escribe en la tele.** Para eso está el código QR, para no
tener que teclear la dirección con el mando.

Un detalle: la cuenta se guarda **en el mismo sitio donde la guarda la app de
YouTube para TV**, así que si tienes YouTube AdFree instalado, comparte la sesión.

Las cuentas (`api/accounts.ts`) se listan como en el «¿Quién está viendo?» de
YouTube, con las cuentas de Google y sus cuentas de marca. Lo que guarda en el
aparato son el nombre, la foto y el alias para que salgan al instante, y el
comentario del archivo lo dice explícitamente: **«no credentials»**, sin
credenciales.

---

## K. ¿Qué datos míos salen del aparato?

Esto está pensado con cuidado en varios sitios del código, así que vale la pena
juntarlo:

- **SponsorBlock** no sabe qué ves: pregunta por un trozo del hash, no por el id
  del vídeo (sección C).
- **La comprobación de versiones** manda solo la versión de la app, la versión de
  webOS o Android, y cuántos días hace que preguntó. El propio texto de Ajustes lo
  dice: «nada sobre ti ni sobre tu tele».
- **La página de problemas** limpia cada línea antes de guardarla
  (`core/problems.ts`): no guarda tokens, cookies, códigos de sesión, correos,
  direcciones, ids de cuenta o de lista, ni lo que buscaste. El motivo está
  escrito: la gente **fotografía esa pantalla y la publica**.
- **Onesie** (`api/onesie.ts`) manda la petición **cifrada** dentro del POST.

---

# Mantenimiento

## L. ¿Cómo sé qué falló si la app da un problema?

Hay una pantalla para eso: **Ajustes › Acerca de › Últimos problemas**
(`core/problems.ts`, `views/problems-page.ts`).

El razonamiento del código es muy práctico: **la app no escribe nada en la consola
del navegador, porque nadie va a abrir una consola en la tele de su casa.** Así
que lo que falla se apunta en una pantalla que se puede fotografiar.

Tres detalles bien pensados:

- **Solo corre cuando algo falla.** Mientras todo va bien, no se ejecuta nada, no
  se guarda nada y no se pregunta nada. No cuesta rendimiento.
- **Los errores sobreviven al reinicio**, así que lo que rompió la app se puede
  leer después de volver a abrirla.
- **Se guardan por tele, no por cuenta.** Cambiar de cuenta no esconde un fallo.

---

## M. ¿Cómo se compila y se instala?

Lo normal es **doble clic en `compilar-all.bat`**: sube la versión, compila las
dos plataformas y abre `dist/`.

Por partes:

```bash
npm install            # solo la primera vez
npm run doctor         # dice qué falta y cómo instalarlo
npm run build:all      # las dos plataformas
npm run build:webos    # solo el .ipk
npm run build:android  # solo el .apk
npm run clean          # borra build/ y dist/
```

Instalar:

```bash
# LG (la tele en modo desarrollador)
npx ares-install "dist/com.bolli.youtube-<version>_all.ipk" -d TV

# Android TV, Google TV, móvil
adb install -r "dist/bolli-youtube-<version>-debug.apk"
```

Hace falta **Node 20+** para todo, y para el APK además el SDK de Android y un
**JDK 17 o posterior**. `npm run doctor` comprueba todo eso y dice qué falta.

Más detalle en `COMPILAR.md`.

---

## Resumen

En el mismo orden, para ubicar rápido qué archivo hace qué.

| # | Pregunta | Respuesta corta | Dónde está |
| --- | --- | --- | --- |
| 1 | ¿Por qué arranca rápido? | Sin framework, y desde `file://` | `app.js`, `scripts/build-web.mjs` |
| 2 | ¿Por qué navega rápido? | Parseo en worker, páginas en IndexedDB | `api/off-thread.ts`, `api/page-store.ts` |
| 3 | ¿Por qué empieza rápido un vídeo? | Precarga al dejar el cursor quieto, y una sola petición | `player/own-player.ts`, `api/onesie.ts` |
| 4 | ¿Vídeo por hardware? | Sí: Media3 en capa aparte, no el `<video>` de la WebView | `android/native.ts` |
| 5 | ¿Por qué los saltos van rápidos? | Suma los saltos y ejecuta uno solo, al soltar | `player/jump-keys.ts`, `player/dash.ts` |
| 6 | ¿Cómo transmite? | DIAL para encontrar, Lounge para controlar | `DialServer.java`, `api/lounge.ts`, `cast.ts` |
| 7 | ¿Se acumula memoria? | No: recicla la tubería y recorta los búferes | `player/pipeline.ts` |

Y las de qué hace el proyecto:

| # | Pregunta | Respuesta corta | Dónde está |
| --- | --- | --- | --- |
| A | ¿Una app para dos teles? | La interfaz es web; solo cambia el envoltorio | `core/platform.ts` |
| B | ¿Por qué ES5? | webOS 3.x es Chrome 38 | `COMPILAR.md` |
| C | ¿Publicidad y patrocinios? | Los anuncios no llegan; los patrocinios los marca la gente | `api/sponsorblock.ts` |
| D | ¿DeArrow y dislikes? | Quita clickbait y recupera el número de dislikes | `api/dearrow.ts`, `api/dislikes.ts` |
| E | ¿Filtros? | Esconden por tipo, duración, canal o palabra, al dibujar | `api/filters.ts` |
| F | ¿Cambiar el aspecto? | Temas, colores, tamaños, iconos y logos propios | `ui/theme.ts`, `views/settings.ts` |
| G | ¿Cleaner? | Lista apps y borra caché de la box, con root | `views/cleaner.ts` |
| H | ¿Cómo saca el vídeo? | Se presenta como la app de TV y pide las pistas | `api/youtube.ts`, `player/dash.ts` |
| I | ¿Qué es SABR? | El servidor decide los trozos; por eso arranca más lento | `api/sabr.ts` |
| J | ¿Iniciar sesión? | Código en el móvil; la contraseña no pasa por la tele | `api/signin.ts` |
| K | ¿Qué datos salen? | Muy pocos, y el código explica cada caso | `core/problems.ts` |
| L | ¿Qué falló? | Ajustes › Acerca de › Últimos problemas, para fotografiar | `core/problems.ts` |
| M | ¿Compilar? | `compilar-all.bat`, o `npm run build:all` | `COMPILAR.md` |

---

## Si quieres números reales

Estos datos son los que el código anota, medidos por quien lo escribió. Para
medir en tu box hay dos herramientas ya dentro del proyecto: `debug.ts` y
`core/perf.ts`.
