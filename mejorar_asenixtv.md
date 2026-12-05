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

## 8. Por qué saltar a los 50 min es lento aquí e instantáneo en YouTube

Fui a buscar la causa al código y **está documentada por ti mismo, con medición
incluida**. Esta sección explica el porqué, que es lo que permite decidir qué
hacer.

### La causa raíz: el formato del vídeo

Es una diferencia de fondo, no de implementación.

**En `youtube`** el vídeo llega en **DASH**: está partido en trozos, y viene con un
**índice** que dice qué trozo cubre cada tramo de tiempo. Para ir al minuto 50, el
reproductor mira el índice, ve que ese punto está en el trozo 847, y **pide ese
trozo por rango de bytes**. Una petición, unos cientos de KB. Nada más se descarga
y nada se rearranca.

**En `asenix-tv`** el vídeo llega en **MPEG-TS**, que es un formato de los años 90
pensado para emisión por antena, no para saltar. No tiene índice. El comentario de
`ffmpeg-relay.js` lo dice sin rodeos:

> *ffmpeg no puede hacer seek en el `.ts` del CDN («could not seek to position») y
> leía desde el inicio hasta el segundo pedido: **46 s para 132 s** en webOS 3.5,
> más que el presupuesto de arranque.*

Ahí está la respuesta a tu pregunta. Sin índice, para llegar al segundo 132 había
que **leer la película desde el principio**: 46 segundos de espera. Para el minuto
50 sería muchísimo peor.

### Lo que ya hiciste para arreglarlo

No está sin resolver: lo atacaste el 2026-11-17 con «inicio por bytes»
(`startOffset`, línea 410). La idea:

```js
var off = Math.floor((len * (start / dur)) / 188) * 188;
```

Traducido: si la película pesa 2 GB y dura 100 minutos, para ir al minuto 50
**estima** que el byte de inicio está sobre la mitad del archivo, y arranca FFmpeg
a leer ahí (`-offset`), alineado a múltiplos de 188, que es el tamaño de paquete
de MPEG-TS.

Y resolviste un fallo muy sutil que venía de ahí, el 2026-12-02: sin
`-seekable 0`, FFmpeg *«rebobina la entrada HTTP a su posición 0... y tras unos
fotogramas del punto pedido servía la película desde el principio con la barra
marcando el minuto elegido»*.

O sea: ya pasaste de «leer 50 minutos de vídeo» a «empezar cerca del sitio». El
salto grueso ya está arreglado.

### Lo que queda, y por qué sigue siendo más lento que YouTube

Tres cosas, en orden de peso:

**1. La posición es estimada, no exacta.** `startOffset` reparte el tamaño del
archivo de forma proporcional al tiempo. Pero el bitrate de una película **no es
constante**: una escena oscura y quieta pesa mucho menos que una de acción. Así
que el byte calculado cae *cerca* del minuto 50, no en el minuto 50. FFmpeg tiene
que leer desde ahí hasta encontrar un punto por donde pueda empezar, y la posición
real puede quedar descuadrada respecto a lo que marca la barra.

**2. Hay que rearrancar FFmpeg.** En `youtube` el salto no reinicia nada: la
tubería de vídeo sigue viva y solo se le dan trozos nuevos. Aquí cada salto mata
el FFmpeg anterior y arranca otro, que tiene que sondear el flujo
(`-analyzeduration` sube a 6 s cuando hay offset, precisamente por esto).

**3. El sondeo cuesta más lejos del inicio.** Ese `-analyzeduration` de 6 segundos
contra 2 del arranque normal es tiempo de espera añadido, y está puesto porque hace
falta.

### La mejora concreta: usar el índice que ya tienes

Aquí está lo interesante, y es lo que no vi aprovechado.

**Ya tienes un indexador real de MPEG-TS**: `ts-indexer.js`. No estima nada: lee
los paquetes y extrae sus marcas de tiempo de verdad (`ptsAt`), construyendo una
lista de segmentos con byte de inicio, byte de fin y duración.

Y `proxy.js` ya lo usa para algo parecido, en `sendVirtualHls` (línea 341):
**fabrica un manifiesto HLS falso** del vídeo, con una entrada por segmento:

```
#EXT-X-BYTERANGE:<tamaño>@<byte de inicio>
```

Eso es **exactamente lo que hace DASH en `youtube`**: un índice de tiempo a bytes.
Lo tienes construido.

**La idea:** que el salto en Modo fluido, en vez de estimar con una regla de tres,
**pregunte al índice** por el byte donde empieza el segmento que contiene el minuto
50. Pasaría de una posición aproximada a la exacta, y FFmpeg arrancaría justo en un
límite de segmento, que es donde mejor arranca.

**Las preguntas que habría que responder antes**, y que no puedo contestar solo
leyendo:

- ¿El índice está completo cuando hace falta? `ts-indexer` va indexando mientras
  lee (`complete` es `false` hasta el final). Si para saltar al minuto 50 hay que
  indexar hasta ahí, no se gana nada. Puede que acepte indexar por partes
  —`readRange` sugiere que sí—, pero hay que comprobarlo.
- ¿Cuánto cuesta indexar? Leer paquetes de 188 bytes buscando marcas de tiempo
  tiene un coste, y en una tele de 1 GB puede no ser gratis.

Si el índice **no** se puede consultar por un punto concreto sin recorrer todo,
entonces la mejora realista es más modesta: **afinar la estimación**. Por ejemplo,
estimar, leer un trozo pequeño de ahí, mirar su marca de tiempo real y corregir.
Dos o tres intentos y caes muy cerca. Sigue siendo mejor que una regla de tres.

### Qué esperar de forma realista

Conviene ser honesto: **no va a quedar como `youtube`**. Allí no se rearranca nada
y el índice viene dado por el servidor. Aquí siempre habrá un FFmpeg que arrancar.

Lo alcanzable es que el salto lejano **tarde parecido a un salto corto**, en vez de
notablemente más. Eso ya sería una mejora grande en el uso.

### Y lo primero, otra vez: medir

Lo mismo que dije en el punto 7, pero ahora con los tramos claros. Registrar
cuánto tarda cada uno:

1. Confirmar el salto en la interfaz.
2. `probeLength` (saber el tamaño del archivo).
3. Arrancar FFmpeg y su sondeo.
4. Primer fotograma en pantalla.

Si el grueso está en el 3, la mejora es el índice. Si está en el 2, hay que
cachear el tamaño. Si está en el 4, es el descodificador y no hay mucho que hacer.

Tú ya trabajas así: la secuencia HLS defectuosa la arreglaste **después** de
medirla, y el «inicio por bytes» salió de medir esos 46 segundos. Es el mismo
método.

### Aviso

Modo fluido y `ffmpeg-relay.js` son **zona protegida**. Cambiar el cálculo del
offset necesita **«modificar Modo Fluido»** — las dos autorizaciones anteriores de
esta parte (2026-11-17 y 2026-12-02) están anotadas en el código, así que el
procedimiento ya lo tienes rodado.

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
