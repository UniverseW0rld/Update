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

## 6. Los saltos de ±10 s: que aguanten pulsar varias veces

**Cómo está hoy** (función `li(e)` en `app.js`, línea 12308): cada pulsación
**salta de inmediato**.

```js
var a = xe.currentTime || 0,
  i = Math.max(0, Math.min(t, a + e));
try {
  xe.currentTime = i;   // ← salto inmediato, en cada pulsación
} catch (e) {}
```

Y se llama desde cuatro sitios con valores fijos: `li(10)`, `li(-10)`, `li(15)` y
`li(-15)`.

**El problema:** si pulsas cinco veces seguidas para avanzar 50 segundos, pides
**cinco saltos**. Cada uno hace que el reproductor tire su búfer, pida datos
nuevos y vuelva a arrancar el descodificador. Los cuatro primeros son trabajo
tirado, porque ya no vas a ver esa posición. Y en una tele de 1 GB con el vídeo
pasando por el proxy local, eso se nota: imagen congelada, o que el salto se queda
a medias.

**Cómo lo resuelve `youtube`** (`player/jump-keys.ts`). Su comentario:

> *Las pulsaciones sueltas suman 10 s cada una; manteniendo la tecla, como en el
> reproductor de YouTube, salta más lejos cuanto más se mantiene... **el
> reproductor lo ejecuta de una vez**, y el de una tecla mantenida cuando sus
> repeticiones paran.*

O sea: **acumula y salta una sola vez**. Cinco pulsaciones son *un* salto de 50
segundos, no cinco de 10. Es lo mismo que hace el reproductor de YouTube, y es la
razón de que allí los saltos se sientan instantáneos.

### La mejora

Que `li()` **no salte en el momento**, sino que sume el desplazamiento y lo
ejecute cuando dejas de pulsar:

1. Acumular lo pedido en una variable (`pendingSeek += e`).
2. Mostrar en la barra la posición **a la que vas a ir**, de inmediato. Esto es
   importante: la respuesta visual no se retrasa, solo el salto real.
3. Reiniciar un temporizador corto en cada pulsación (**unos 300–400 ms**).
4. Cuando el temporizador se cumple, hacer **un solo** `currentTime = ...`.

Lo que gana el espectador: la barra responde igual de rápido que ahora, pero el
vídeo solo se reposiciona una vez.

### Dos avisos importantes

**1. En TV en vivo no se toca nada.** Esto es intocable y está en `AGENTS.md`
sección 7.3: en `X.playerMode === "live"` **jamás se altera `currentTime`**,
porque *«destruye la sincronización del demuxer nativo de Starfish y dispara
`MEDIA_ERR_DECODE` (err=3), congelando la imagen»*.

La función `li()` actual ya distingue el caso live (pone un `liveGuardUntil`), así
que la acumulación debería aplicarse **solo a VOD**, dejando el camino de live
exactamente como está.

**2. Es zona protegida.** `AGENTS.md` sección 1 nombra «seek» entre las rutas de
`app.js` que no se tocan sin decir **«modificar reproducción»**. Así que esta
mejora necesita tu autorización explícita, a diferencia de las otras.

### Por qué merece la pena aun así

Es la mejora que más se nota en el uso diario, y el cambio es pequeño y
localizado: una variable, un temporizador y mover una línea. No cambia cómo se
resuelve el vídeo ni cómo se conecta al portal.

Y el riesgo está acotado: si algo sale mal, se nota al primer salto que pruebes.
No es de esos fallos que aparecen tres días después.

---

## El orden que yo seguiría

1. **La caché de carátulas en webOS** — se nota enseguida, no toca nada protegido.
2. **Precargar al descansar el foco** — la función ya existe; solo cambia desde
   dónde se llama. Es la que más se nota al elegir un título.
3. **Acumular los saltos de ±10 s** — cambio pequeño y muy visible, pero **toca
   zona protegida**: necesita que digas «modificar reproducción».
4. **El verificador** — barato, y es lo que permite tocar el resto con red.
5. **El parseo en worker** — más trabajo, pero es donde está el medio segundo de bloqueo.
6. **El diagnóstico general** — cuando quieras dejar de depurar a ciegas.

Las dos primeras no necesitan autorización y se pueden hacer ya. La tercera es la
que más agradecerías usando la app, pero empieza por pedírtela.
