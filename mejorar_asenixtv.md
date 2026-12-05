




https://github.com/markbn15/XTVR
https://github.com/Jeremy200045/XuperTV-webOS-Desktop

https://github.com/XUPERLISTS/xuperlist-data/tree/data
https://github.com/wiwyzho001-jpg/WiwyXuper-Mobile/tree/main/releases/43553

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

## 8. Por qué saltar a los 50 min es lento — versión Modo fluido

> ⚠️ **Esta sección aplica solo si usas el Modo fluido.** Tú no lo usas («trae
> problemas»), así que **el diagnóstico que de verdad te afecta es el punto 9**.
> Dejo esta aquí porque explica el Modo fluido y sirve para las LG, donde sí hace
> falta.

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

## 9. El salto lejano en modo Normal — el caso que te afecta

Como **no usas el Modo fluido**, el punto 8 no describe tu problema. En modo
Normal no hay FFmpeg que rearrancar ni bytes que estimar: el camino es otro, y la
causa también.

### Qué pasa al pedir el minuto 50

El proxy decide entre dos caminos (`proxy.js`, línea 1071):

```js
-1 !== c.url.indexOf(".m3u8") || -1 === u.indexOf(".m3u8")
  ? forward(e, t, c, l)          // reenvía tal cual
  : sendVirtualHls(e, t, l, c);  // fabrica el manifiesto HLS
```

- **`forward`**: pasa el archivo del CDN al reproductor sin más.
- **`sendVirtualHls`**: construye un manifiesto HLS con los segmentos que el
  indexador ha encontrado, cada uno con su rango de bytes.

Para un `.ts` del portal entra por `sendVirtualHls`, que es quien usa
`ts-indexer`.

### La causa: el índice se construye desde el principio

Esto es lo que lo explica todo. En `ts-indexer.js`, el indexador:

- Empieza en `offset: 0`.
- Lee en bloques de 2 MB: `var t = Math.floor(2097152 / PACKET) * PACKET`.
- Avanza siempre hacia adelante: `n.offset = p + 1`.
- Entre bloque y bloque cede el hilo: `setTimeout(c, 0)`.

**No se puede consultar por un punto.** No hay forma de preguntarle «dime el byte
del minuto 50»: para saberlo tiene que **haber indexado hasta allí**.

Y `sendVirtualHls` lo refleja: si el índice todavía no tiene segmentos que cubran
lo que pides, llama a `a.when(...)` y **espera** a que el indexador llegue.

**De ahí viene lo que notas:** cuanto más lejos saltas, más esperas, porque el
índice va leyendo la película desde el principio para alcanzar ese punto.

### Por qué YouTube es instantáneo y esto no

| | `youtube` | `asenix-tv` en Normal |
| --- | --- | --- |
| **El índice** | Viene en la respuesta del servidor, ya hecho | Hay que construirlo leyendo el archivo |
| **Para ir al min 50** | Mira el índice, pide ese trozo | Indexa desde el byte 0 hasta llegar |
| **Coste** | Una petición | Leer buena parte de la película |

No es que el código esté mal hecho: es que el portal **no da índice** y YouTube sí.
Toda la diferencia está ahí.

### Las cuatro mejoras posibles

**1. Guardar el índice por título** — la más barata, y la que yo haría primero.

Una vez indexada una película, el índice son cuatro datos por segmento (inicio,
fin, duración). Guardarlo haría que **la segunda vez que veas esa película el
salto fuera inmediato**, porque el índice ya está.

Es exactamente la idea de `page-store.ts` en `youtube`: la segunda vez siempre es
más rápida que la primera. Y no cambia nada de cómo se indexa: solo se guarda el
resultado.

**2. Indexar en paralelo desde el punto pedido** — la mejora de fondo.

Hoy el índice avanza solo desde el 0. Cuando pides el minuto 50, podría lanzar
**una segunda lectura empezando cerca de ese punto** y rellenar el hueco después.

Es viable porque el indexador **recibe la función de lectura desde fuera**:

```js
n.indexer = tsIndexer.create(s, function (e, t, r) {
  readRange(n, e, t, r);
})
```

Puede leer de cualquier sitio. Lo que no existe es la lógica para gestionar dos
frentes a la vez. Es la que más se parecería a YouTube, y la de más trabajo.

**3. Indexar más rápido** — ajuste simple.

Bloques más grandes que 2 MB, y menos `setTimeout(c, 0)` entre ellos, harían que
llegue antes al minuto 50. Tiene dos costes: más memoria por bloque, y ceder menos
el hilo (ese `setTimeout` está ahí para no bloquear el servicio). En una box de
1 GB hay que medirlo antes de subirlo mucho.

**4. Comprobar si el título existe en MP4** — la solución que evita el problema.

`resolve` devuelve `{base}/vod/{mediaId}_media.{ts|mp4}`, así que **algunos
títulos vienen en MP4**. El MP4 trae índice propio, así que no habría que indexar
nada: ni `ts-indexer`, ni espera.

Habría que probar `resolve` sobre varios títulos y ver qué extensión devuelven. Si
muchos ofrecen MP4, es la vía más limpia de todas.

### Qué medir primero

Ahora sé exactamente qué medir: **cuánto tarda el índice en alcanzar el punto
pedido**. El indexador ya tiene los datos (`n.offset`, `n.segments.length`,
`n.complete`), así que son unas líneas de registro.

Si el tiempo se va ahí, las mejoras 1 y 2 son el camino. Si resulta que el índice
ya iba por delante y la espera viene de otra parte, hay que seguir buscando antes
de tocar nada.

### Sobre las zonas protegidas

Buena noticia: **esto no es Modo fluido**. `AGENTS.md` protege `ffmpeg-relay.js` y
las rutas `resolve`/`resolveSmooth`, y de `proxy.js` protege solo
`rewriteHlsManifest` y `noteHls`, **que son de TV en vivo**. El camino del VOD y
`ts-indexer.js` no están en esa lista.

Aun así, `proxy.js` está nombrado en el documento, así que conviene pedir
autorización antes de tocarlo.

---

## 10. ¿El Modo fluido consume memoria o CPU en Android TV?

Respuesta corta: **CPU poca, memoria sí, y en Android además casi no hace falta**.

### CPU: poca, por diseño

FFmpeg arranca con `-c copy`, que significa **copiar sin recodificar**. No
descomprime ni vuelve a comprimir el vídeo: solo cambia el envoltorio, de MPEG-TS
a MP4 fragmentado. Eso es mover bytes, no procesarlos.

Si recodificara, una box modesta no daría abasto con un 1080p. Así no.

**Una excepción:** cuando `o.aac` está activo, el **audio sí se recodifica**
(`-c:a aac`, 160 kbps). Es solo audio, así que es poco, pero no es cero.

### Memoria: la de un proceso más

FFmpeg corre como proceso aparte, con sus propios búferes. En una box de 1 GB es
memoria que deja de tener el reproductor.

### Lo que de verdad cuesta en Android: Node

Esto pasa **aunque no uses el Modo fluido**. El APK son 89,7 MB porque lleva
`libnode.so` dentro (unos 60 MB por arquitectura), y ese Node **está vivo mientras
la app funciona**, sirviendo el proxy.

En webOS el servicio Node lo da el sistema; en Android lo pagas tú. Es el precio de
reutilizar el servicio sin reescribirlo, que a cambio te ahorra mantener dos
protocolos.

### Y lo importante: en Android el Modo fluido casi no debería hacer falta

El motivo por el que existe está en el `README.md`:

> *Algunos VOD del portal llegan en MPEG-TS con HEVC y **el reproductor de
> webOS 4** los entrecorta.*

Es un problema **del reproductor de las LG**. En Android no usas ese reproductor:
usas `NativePlayer.java` con **IJK**, que es FFmpeg con MediaCodec por hardware, y
tu propio comentario dice que es *«el que va fluido en estos TV box»*.

Eso significa que **IJK ya sabe leer MPEG-TS con HEVC directamente**. No necesita
que nadie se lo convierta antes.

Usar Modo fluido en Android sería hacer el trabajo dos veces: FFmpeg convierte el
vídeo, y luego IJK —que es FFmpeg— lo vuelve a leer. Dos procesos donde uno sobra.

**Conclusión práctica:** que no uses el Modo fluido en Android no es una carencia,
**es lo correcto**. El Modo fluido es una solución para las LG viejas, y ahí sí
tiene todo el sentido.

---

## 11. Dos fallos encontrados leyendo el repo publicado

> Esto salió de leer la rama `release/v3.1.82` en GitHub
> (`cristianco7/XUPER-HYDRA-PORT-WEBOS`). Es **lectura de código, no medición**:
> no he ejecutado nada. Pero las dos líneas están identificadas.

### 11.1 Un error de lectura marca el índice como completo

En `ts-indexer.js`, dentro del callback de lectura:

```js
if (t) return ((n.complete = !0), void e());
```

Cuando la lectura falla (`t` es el error), el indexador pone `complete = true`
y despierta a los que esperan. **Trata un fallo como un final feliz.**

Lo que ve el usuario: `sendVirtualHls` consulta el índice, lo encuentra
«completo», y emite el manifiesto con `#EXT-X-ENDLIST`. El reproductor entiende
que la película **termina donde se rompió la lectura**. Si el CDN corta a los 40
minutos de una película de 1 h 50, la película «dura» 40 minutos y acaba sin
aviso.

Esto no es lentitud: es **contenido que desaparece**. Y es difícil de notar
porque no hay error en pantalla — el reproductor hace lo que el manifiesto le
dice.

Lo que haría distinto: separar los dos casos. Un fallo de lectura debería
dejar `complete` en `false` y marcar el índice como *roto* en un campo aparte,
para que `sendVirtualHls` **no** emita `ENDLIST` y pueda reintentar. Con los
reintentos de semillas que ya tienes, la segunda lectura probablemente funcione.

**Permisos:** `ts-indexer.js` **no está en las zonas protegidas** de
`AGENTS.md`. Solo aparece en la sección 5, la de ES5. Lo que sí hay que cuidar
es que `sendVirtualHls` vive en `proxy.js`, y de ese archivo `AGENTS.md`
protege `rewriteHlsManifest` y `noteHls` — ambas de TV en vivo, no esta.

### 11.2 `TARGETDURATION` fijo frente a `EXTINF` sin techo

En `sendVirtualHls`:

- `HLS_SEGMENT_SECONDS = 10` fija el `#EXT-X-TARGETDURATION`
- los `#EXTINF` se calculan con los PTS medidos, y **no tienen límite superior**

El indexador cierra un segmento solo si han pasado al menos 5 s *y* encuentra un
keyframe (NAL 19, 20, 21 de HEVC). Si el vídeo tarda en dar un keyframe, el
segmento sale de 14 o 20 segundos y queda **por encima del `TARGETDURATION`
declarado**.

Eso incumple la especificación de HLS. Los reproductores tolerantes lo ignoran;
los estrictos recalculan el buffer mal y pueden entrecortar. Es candidato a
explicar tirones que hasta ahora no tienen causa clara.

Lo que haría: calcular el `TARGETDURATION` como el máximo real de los `EXTINF`
que ya tienes en `n.segments`, redondeado hacia arriba, en vez de darlo por
fijo. Es una línea y no cambia nada más.

---

## 12. El repo publicado va por detrás de tu copia local

Algo que conviene tener presente, porque afecta a todo lo anterior:

| | `release/v3.1.82` (24-11-2026) | tu copia local |
|---|---|---|
| `startOffset` en `ffmpeg-relay.js` | **no existe** | sí |
| `-seekable 0` | **no existe** | sí (autorizado 02-12-2026) |
| `-analyzeduration` cuando hay offset | 1000000 fijo | 6000000 |

Las medidas y diagnósticos de este documento valen para **tu copia local**. Si
alguien reproduce el análisis sobre v3.1.82 verá un `ffmpeg-relay.js` distinto.

Y hay documentación desincronizada, que es trabajo pendiente barato:

- El **README dice `3.0.4`** en las dos ramas; `main` va por `3.1.102`.
- `appinfo.json` declara **`"resolution": "1280x720"`** mientras el README
  habla de un lienzo 1920×1080 escalado.
- `AGENTS.md` numera mal su propio protocolo: dice que la comprobación de
  `function` dentro de bloques es la **12**, y en la lista es la **11** (la 12 es
  la de `version.json` y el IPK).
- `AGENTS.md` cita `analysis/kino-plugin-xuper/src/session.js` y esa carpeta
  **no está en el repo**, igual que `scratch/verify_agents_rule.js` (punto 3).

Nada de esto rompe nada, pero es lo que hace que alguien que llegue al proyecto
—o tú mismo en seis meses— siga pistas que no llevan a ningún sitio.

---

## Por dónde empezar

1. **Medir cuánto tarda el índice en llegar al punto pedido** (punto 9) — unas
   líneas de registro, no cambia comportamiento. Es lo que confirma la causa del
   salto lento.
2. **La caché de carátulas en webOS** (punto 1) — se nota enseguida, no toca nada
   protegido.
3. **Precargar al descansar el foco** (punto 5) — la función ya existe; solo cambia
   desde dónde se llama. Es la que más se nota al elegir un título.
4. **El `ENDLIST` prematuro** (punto 11.1) — es una línea, y mientras siga ahí
   un fallo de red corta la película sin avisar. Yo lo pondría incluso antes que
   la caché.
5. **El `TARGETDURATION` real** (punto 11.2) — otra línea, candidata a explicar
   tirones sin causa conocida.
6. **Guardar el índice por título** (punto 9, mejora 1) — hace que la segunda vez
   el salto sea inmediato.
7. **El verificador** (punto 3) — barato, y es lo que permite tocar el resto con red.
8. **El parseo en worker** (punto 2) — más trabajo, pero es donde está el medio
   segundo de bloqueo.
9. **El diagnóstico general** (punto 4) — cuando quieras dejar de depurar a ciegas.
10. **La documentación desincronizada** (punto 12) — sin prisa, pero es lo más
    fácil de todo.

Notas:

- **Los saltos de ±10 s ya están resueltos** (punto 6): no hay nada que hacer.
- **El Modo fluido no es tu caso** (puntos 8 y 10): en Android IJK ya lee MPEG-TS
  con HEVC, así que no usarlo es lo correcto. El punto 8 vale para las LG.
- Las cuatro primeras no necesitan autorización, salvo tocar `proxy.js`, que está
  nombrado en `AGENTS.md`.
