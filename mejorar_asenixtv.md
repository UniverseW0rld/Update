**La respuesta corta:** sí, pero no todo se puede copiar. La diferencia de fondo es que en `youtube` controlas el reproductor y el servidor es YouTube; en `asenix-tv` el reproductor es de otros y el servidor es un portal que no colabora. Lo que **sí** se traslada son las técnicas de rendimiento y disciplina, que no dependen de eso.

## 1. La caché de carátulas solo existe en Android

Esto es lo que más rendiría, y es un hallazgo de ahora mismo: busqué `ImageCache` en `app.js` y **no aparece**. La caché de pósters está escrita en Java (`ImageCache.java`), así que **en los televisores LG no la tienes**.

El comentario de ese archivo describe el problema exacto que las LG siguen teniendo:

> *Sin esto cada apertura de la app volvía a descargar todos los pósteres: la interfaz web guarda listas en localStorage pero **ninguna imagen**.*

En `youtube` esto está resuelto del lado web con IndexedDB (`page-store.ts`), y con números medidos: abrir unos 125 ms, leer **unos 12 ms**. Ese mismo enfoque sirve para las carátulas en webOS.

Es la mejora con mejor relación esfuerzo/resultado: una pieza nueva, sin tocar zonas protegidas, y se nota en cada arranque.

## 2. El parseo bloquea la pantalla en las LG

`app.js` tiene 16 934 líneas y **16 `JSON.parse`**, todos en el hilo principal. Los datos del portal son grandes: `portal.js` 507 KB, `secciones.js` 341 KB, `destacados.js` 289 KB.

Es exactamente el problema que `youtube` midió y resolvió en `off-thread.ts`: parsear una página de canal bloquea entre **0,3 y 0,5 s** en la tele. Y trae dos trucos que puedes copiar tal cual:

- **Arrancar el worker al hacer la petición**, no al recibirla, para que esté listo.
- **Devolver JSON en vez de un objeto**, porque leerlo es unos **160 ms más rápido** que el clonado estructurado.

Ojo con una cosa: en `youtube` esto lleva una ruta alternativa porque la WebView de Android no arranca workers desde los archivos del propio paquete. Hay que leer el script y arrancarlo desde una copia en memoria. Ese problema te lo encontrarías igual.

## 3. El verificador que falta

Ya lo vimos: `AGENTS.md` exige `node scratch/verify_agents_rule.js` y ese archivo no existe. Esta es la mejora más importante para la **seguridad del código**, no para el rendimiento.

Lo que me hace pensar que vale la pena: en `youtube`, el equivalente es `tsc --noEmit`, que pasa limpio y atrapa errores antes de llegar a la tele. En `asenix-tv` no hay tipos, así que un verificador propio es el único sustituto posible. Y el castigo por el error que previene es el peor de todos: el servicio no arranca y el único síntoma es «ping no respondió en 25 segundos».

Es un recorrido de AST con `acorn`, que ya usas en el proyecto.

## 4. Diagnóstico de problemas del lado web

Busqué una pantalla de problemas en `app.js` y no encontré nada parecido. Tienes diagnóstico de red y de TV en vivo, que está muy bien, pero no el registro general de fallos que `youtube` tiene en `problems.ts`.

Lo que me parece digno de copiar de ahí es el razonamiento, no el código:

- **Solo corre cuando algo falla.** Mientras todo va bien, no cuesta nada.
- **Los errores sobreviven al reinicio**, así que lo que rompió la app se lee después.
- **Cada línea se limpia al guardarla**, porque la gente fotografía esa pantalla.

Tú ya aplicas lo tercero en el diagnóstico de TV en vivo (sin URL ni tokens). Sería extenderlo a todo.

---

## Lo que NO te recomiendo copiar

Esto me parece igual de importante:

**El reproductor propio.** `youtube` tiene DASH y la gestión de la tubería escritos a mano porque los formatos de YouTube son siempre los mismos. En `asenix-tv` llega lo que haya en el portal, y tu solución actual (IJK con ExoPlayer de respaldo) es **la correcta para ese caso**. Escribir un reproductor propio sería cambiar algo que funciona por algo mucho más frágil.

**Pasar a TypeScript.** Sobre `app.js` de 635 KB sería una reescritura enorme, y el servicio además tiene que salir en ES5 estricto. El beneficio no compensa el riesgo. Si quisieras tipos algún día, el camino realista es JSDoc con `checkJs`, que da avisos sin cambiar una línea de código.

**Partir `app.js` ahora.** Es tentador, pero `AGENTS.md` protege funciones concretas dentro de él (`streamMode`, `forceRelay`, `resolveSmooth`). Moverlas sin un verificador funcionando es jugársela. Por eso el punto 3 va antes que este.

---

## 5. Que reproduzca rápido al pulsar una carátula

Esta es la que más se nota al usar la app, así que va aparte.

**Lo que pasa hoy al pulsar OK sobre una carátula:**

1. Se abre la ficha. Si es serie, hay que cargar los capítulos («Cargando
   capítulos…»).
2. Se pide `mediaInfo` al portal: duración, pistas de audio, subtítulos.
3. Se pide `resolve` (o `resolveSmooth` en Modo fluido), que devuelve la URL.
4. Antes de abrir la conexión, se resuelve la IP por DoH.
5. Empieza a cargar el vídeo.

**El problema:** esos pasos son en cadena, y **ninguno empieza hasta que pulsas**.
Entre la pulsación y el primer fotograma caben varias idas y vueltas al portal.

**La buena noticia: ya tienes el mecanismo hecho.** En la versión 3.1.82
(autorizada el 2026-11-25) escribiste `prefetchEpisodeInfo()`, y hace exactamente
lo que hace falta. Su comentario:

> *precarga de la información de audio (mediaInfo) de un capítulo, para que el
> cambio de capítulo en pantalla completa no espere al portal. **Solo lee**:
> guarda la respuesta en `un` igual que `Mn()`, sin tocar la interfaz (`An`) ni
> pedir el enlace del vídeo (`resolve` / `resolveSmooth` siguen igual).*

Pero hoy solo se usa para **los capítulos vecinos** del que estás viendo
(`prefetchNeighborEpisodes`: el siguiente y el anterior). **No se usa en el
catálogo.** Si estás en el inicio con el foco sobre una película, no se precarga
nada de ella.

### La mejora: precargar la carátula enfocada

Es exactamente lo que `youtube` hace, y que allí tiene nombre propio: la carga
`ahead`, «un vídeo que ya descansó en su casilla». Si dejas el cursor quieto sobre
una tarjeta, empieza a cargarla **antes de que pulses OK**. Por eso allí ese caso
tiene un presupuesto de arranque de **600 ms**, frente a 1300 de un vídeo normal.

Aplicado aquí:

- Cuando el foco **descansa** sobre una carátula (unos 400–600 ms quieto, no al
  pasar de largo), llamar a `prefetchEpisodeInfo` con ese título.
- Al pulsar OK, el paso 2 ya está hecho: la respuesta está en `un`.

**Por qué esto es de bajo riesgo:** la función ya existe, ya está probada en
producción desde la 3.1.82, y su propio comentario deja claro que **solo lee**: no
toca la interfaz ni pide el enlace del vídeo. Lo único nuevo sería **desde dónde
se llama**.

Ya hay además un precedente de llamarla desde el foco: la línea 13231 dice
*«precarga el capítulo marcado si el foco se...»*. Es el mismo patrón, aplicado al
catálogo.

### Dos reglas que copiaría de `youtube`

**1. Esperar a que el foco descanse, no precargar al pasar.** Si precargas en cada
movimiento del mando, bajando por una fila de 30 carátulas lanzas 30 peticiones y
dejas la app peor que antes. `youtube` usa la idea de «tile que ha descansado»
justo por eso.

**2. Ceder el paso.** Ya tienes esta idea en el código (línea 7285): *«las
precargas silenciosas ceden el paso a TV en vivo y lo demás»*. La precarga del
foco debería ceder igual, y cancelarse si el foco se mueve.

### Lo que NO haría

**No precargar el `resolve`.** Es tentador, pero:

- `resolve` devuelve una URL con token, que **caduca**. Precargarla puede dar una
  URL muerta.
- En Modo fluido, `resolveSmooth` **arranca un FFmpeg**. Precargar eso significa
  arrancar procesos de FFmpeg para vídeos que nadie va a ver, en una tele de 1 GB.
- Y `resolve` es **zona protegida** en `AGENTS.md`: haría falta autorización
  explícita.

Precargar solo `mediaInfo` ya ahorra una ida y vuelta completa, y es la parte sin
riesgo.

### Lo otro que ayudaría: cachear la IP del portal

El paso 4 (resolver la IP por DoH) pasa **antes de cada conexión**. El `README.md`
dice que el resultado se conserva en caché, así que puede que esto ya esté
resuelto; convendría comprobar si la caché sobrevive entre vídeos o se pierde.

Si se pierde, es otra ida y vuelta por cada reproducción, y resolverla es barato.

---

## 6. Los saltos de ±10 s: esto YA lo tienes hecho

**Corrección importante.** Al revisar el código a fondo resulta que **ya aplicas
la técnica de `youtube`**, y además con una espera más generosa.

La función que salta es `li(e)` (línea 12308), pero no actúa sola: hay un
acumulador. En la línea 15119:

```js
Er && clearTimeout(Er),
(Er = setTimeout(Rr, 800)),
```

`Er` es el temporizador y `Rr()` el que ejecuta el salto de verdad. Cada pulsación
**reinicia la cuenta**, así que cinco pulsaciones seguidas son **un** salto, no
cinco. Es exactamente lo que hace `youtube` en `player/jump-keys.ts`.

Y hay un comentario tuyo que lo dice explícitamente, en `seekBarClick`:

> *`li()` espera 800 ms (`Er`) para juntar pulsaciones seguidas de las flechas; un
> clic es un único destino, así que se aplica ya.*

Incluso está resuelto el caso fino: un clic con el puntero del Magic Remote **no**
espera los 800 ms, porque es un destino único y no hay nada que acumular.

**Entonces, ¿se puede mejorar algo?** Solo un ajuste, y es discutible:

- `youtube` usa una espera **más corta**. Con 800 ms, si pulsas una sola vez,
  esperas 0,8 s a que el vídeo se mueva. Bajarlo a 400–500 ms haría más ágil la
  pulsación suelta, sin perder la acumulación cuando pulsas rápido.

Pero cuidado: puede que elegieras 800 ms **a propósito**, porque reiniciar el
relay de FFmpeg es caro y conviene no hacerlo de más. Si es así, déjalo.

**No hace falta tocar nada aquí.** Lo dejo documentado porque lo pregunté y
conviene que quede escrito que ya está resuelto.

---

## 7. Saltar a un punto lejano de la barra (casi al final)

Esto es lo que preguntaste, y es **un problema distinto** al de pulsar ±10 s
varias veces. Aquí sí hay margen.

### Lo que ya tienes

Hay un **modo de arrastre** (scrubbing) bien pensado, en las funciones `Fr()`,
`Br()` y `Ur()`:

- `Fr()` entra en modo arrastre y marca la barra con `is-scrubbing`.
- `Br(e)` mueve el marcador con las flechas, y el paso **se adapta a la duración
  del vídeo**: `Math.max(60, Math.min(300, Math.round(0.05 * t)))`. O sea, un 5 %
  de la duración, entre 60 y 300 segundos. En una película de 2 horas son 300 s
  por pulsación.
- `Ur()` confirma y salta una sola vez.
- `seekBarClick()` permite pulsar directamente un punto con el Magic Remote
  (autorizado el 2026-11-17).

Eso significa que **llegar al final de la barra ya es rápido**: con pasos de 300
segundos, cruzar una película entera son unas 24 pulsaciones, y el salto real es
uno solo.

### Dónde está el problema de verdad

No está en *elegir* el punto, está en **lo que pasa después de confirmarlo**. Y el
motivo está en tus propios comentarios del código:

- En Modo fluido, saltar **reinicia FFmpeg**. El comentario de `zr()` lo explica:
  al reiniciar el relay hay que tener cuidado de no mandar `/media/abort`, porque
  *«esa petición es asíncrona y podía llegar después de que el relay hubiera
  arrancado el nuevo ffmpeg, matándolo. Esto causaba que al adelantar el vídeo
  volviera al principio o se quedara cargando»*.
- En Modo fluido el `<video>` **reinicia su tiempo a 0**, y hay que compensar con
  `Cr` para que la barra no muestre la posición vieja.

O sea: el salto a un punto lejano no es «mover un puntero», es **rearrancar toda
la tubería de vídeo desde esa posición**.

### Qué se puede copiar de `youtube`

`youtube` tiene dos cosas que ayudan aquí, y la segunda es la que de verdad
importa.

**a) Mostrar el destino de inmediato** — ya lo haces. Tu comentario en `Ur()`:
*«Muestra de inmediato el destino elegido»*. Bien.

**b) Pedir solo el trozo que hace falta.** Esto es lo diferente. En `youtube`, el
reproductor habla DASH: el vídeo está partido en trozos indexados, así que para ir
al minuto 100 **pide por rango de bytes solo el trozo que contiene ese punto**. No
descarga nada de en medio y no reinicia nada.

Y resulta que **ya tienes la pieza para eso**: `ts-indexer.js` en el servicio.
Lee los paquetes MPEG-TS y construye un índice de segmentos con sus marcas de
tiempo (`ptsAt`). El `README.md` lo describe como *«índice de segmentos para
seek»*, y `proxy.js` lo crea en la línea 351.

**La pregunta que habría que responder antes de tocar nada:** cuando saltas al
minuto 100, ¿el proxy usa ese índice para empezar a servir desde el byte correcto,
o FFmpeg tiene que recorrer el archivo hasta allí?

Si es lo segundo, ahí está el tiempo de espera, y aprovechar mejor el índice sería
la mejora. Si ya lo usa, entonces el límite es FFmpeg arrancando, y lo único que
queda es lo de abajo.

### Lo que yo haría primero (sin tocar la reproducción)

**Medir antes de cambiar.** Es lo que tu propio proyecto hace en todos los casos
difíciles: la secuencia HLS defectuosa se arregló **después** de medirla
(`66498 → 66455 → 66502...`).

Aquí haría lo mismo: registrar cuánto tarda un salto lejano, separado en tramos
—confirmar, `resolve`, arrancar FFmpeg, primer fotograma—. Con eso sabes si el
tiempo se va en el relay, en el portal o en el índice. Sin eso, cualquier cambio
es a ciegas.

Y encaja con la mejora 4 (diagnóstico): esa pantalla es el sitio natural para
mostrarlo.

### Dos cosas que NO haría

**No precargar posiciones mientras arrastras.** Suena bien, pero en Modo fluido
significaría arrancar FFmpeg para posiciones que el espectador va a descartar, en
una tele de 1 GB. Es justo lo contrario de lo que conviene.

**No tocar el VOD normal si el problema es solo del Modo fluido.** Convendría
comprobar primero si el salto lejano es lento en los dos modos o solo en Fluido.
Si es solo en Fluido, el problema es el reinicio de FFmpeg, y el camino Normal no
hay que tocarlo.

### Aviso

Todo esto es **zona protegida**: `AGENTS.md` sección 1 nombra «seek» y
`restartCurrentPlayback` entre las rutas de `app.js` que no se tocan sin decir
**«modificar reproducción»**. La parte de medir no toca nada; los cambios sí
necesitarían tu autorización.

---

## El orden que yo seguiría

1. **La caché de carátulas en webOS** — se nota enseguida, no toca nada protegido.
2. **Precargar al descansar el foco** — la función ya existe; solo cambia desde
   dónde se llama. Es la que más se nota al elegir un título.
3. **Medir el salto lejano por tramos** — no cambia nada, solo dice dónde se va el
   tiempo. Es el paso previo para arreglarlo con criterio.
4. **El verificador** — barato, y es lo que permite tocar el resto con red.
5. **El parseo en worker** — más trabajo, pero es donde está el medio segundo de bloqueo.
6. **El diagnóstico general** — cuando quieras dejar de depurar a ciegas.

Las tres primeras no necesitan autorización y se pueden hacer ya. Los saltos de
±10 s (punto 6) **ya están resueltos**: no hay nada que hacer ahí.
