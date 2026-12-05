# Respondiendo dudas — proyecto `asenix-tv-WebOs-Android`

Qué es, cómo funciona y por qué está hecho así. Mismo formato que
[`respondiendo_dudas.md`](respondiendo_dudas.md), el del proyecto `youtube`.

Las preguntas van **en el orden en que las vives tú**: abres la app, navegas por
el catálogo, eliges algo, lo ves, usas la TV en vivo, y al final transmites.

Todo sale de leer el código del proyecto
(`C:\Users\ALVARO\Documents\GitHub\asenix-tv-WebOs-Android`) y sus documentos
internos, sobre todo `AGENTS.md` y `README.md`. **No se midió nada en la box**;
los números y las fechas citadas son los que el propio proyecto anota.

> **Aviso importante antes de empezar.** Este proyecto es un cliente para un
> portal de terceros (XuperTV / Magis). El `README.md` dice explícitamente que
> «DRM, geobloqueo y control parental del portal» están **fuera de alcance, no se
> elude nada**, y el `THIRD_PARTY.md` aclara que los recursos gráficos vienen del
> APK original y **sus derechos siguen siendo de sus autores**. Lo que sigue
> explica cómo está construido, no cómo saltarse nada.

**Índice**

*Qué es el proyecto*

- [0. ¿Qué es esto, en una frase?](#0-qué-es-esto-en-una-frase)
- [A. ¿Cómo puede ser la misma app en una LG y en Android?](#a-cómo-puede-ser-la-misma-app-en-una-lg-y-en-android)
- [B. ¿Por qué hay un servidor Node dentro de la app?](#b-por-qué-hay-un-servidor-node-dentro-de-la-app)
- [C. ¿Por qué el servicio está escrito en ES5 tan estricto?](#c-por-qué-el-servicio-está-escrito-en-es5-tan-estricto)

*Por qué va rápido (en el orden en que lo vives)*

1. [Abres la app: ¿por qué pinta al instante?](#1-abres-la-app-por-qué-pinta-al-instante)
2. [Navegas el catálogo: ¿por qué las carátulas cargan rápido?](#2-navegas-el-catálogo-por-qué-las-carátulas-cargan-rápido)
3. [Eliges una película: ¿qué pasa al darle a reproducir?](#3-eliges-una-película-qué-pasa-al-darle-a-reproducir)
4. [Lo ves en pantalla completa: ¿por qué va fluido en Android?](#4-lo-ves-en-pantalla-completa-por-qué-va-fluido-en-android)
5. [¿Qué es el «Modo fluido» y cuándo hace falta?](#5-qué-es-el-modo-fluido-y-cuándo-hace-falta)
6. [TV en vivo: ¿por qué se congelaba y cómo se arregló?](#6-tv-en-vivo-por-qué-se-congelaba-y-cómo-se-arregló)
7. [Transmites a otra tele: ¿qué tecnología usa?](#7-transmites-a-otra-tele-qué-tecnología-usa)
8. [Después de mucho uso: ¿ocupa memoria?](#8-después-de-mucho-uso-ocupa-memoria)

*Red y bloqueos*

- [D. ¿Por qué hay DNS-over-HTTPS en una app de TV?](#d-por-qué-hay-dns-over-https-en-una-app-de-tv)
- [E. ¿Qué es el camuflaje SNI?](#e-qué-es-el-camuflaje-sni)
- [F. ¿Qué son las «semillas»?](#f-qué-son-las-semillas)
- [G. ¿Qué datos míos salen del aparato?](#g-qué-datos-míos-salen-del-aparato)

*Mantenimiento*

- [H. ¿Por qué hay tantas «zonas protegidas» en AGENTS.md?](#h-por-qué-hay-tantas-zonas-protegidas-en-agentsmd)
- [I. ¿Cómo sé qué falló si algo va mal?](#i-cómo-sé-qué-falló-si-algo-va-mal)
- [J. ¿Cómo se compila e instala?](#j-cómo-se-compila-e-instala)
- [K. ¿En qué se parece y en qué se diferencia del proyecto `youtube`?](#k-en-qué-se-parece-y-en-qué-se-diferencia-del-proyecto-youtube)

---

## 0. ¿Qué es esto, en una frase?

Un cliente para televisores del portal **XuperTV**: catálogo de películas y
series, más TV en vivo, con interfaz propia en HTML/CSS/JS y **un servicio Node
que corre dentro del propio aparato**.

Funciona en dos sitios:

- **Televisores LG (webOS)**, de la versión 1.x a la 6.x y posteriores, como
  `.ipk`. Id del paquete: `com.webosflux.xuptertv.fidelity`.
- **Android TV / Google TV / TV box**, como `.apk` (`com.asenix.tv`).

El objetivo que declara el `README.md` es que **en un LG de 2019 se sienta como
la app de Android TV**: misma disposición, mismos gráficos, mismo mando.

---

## A. ¿Cómo puede ser la misma app en una LG y en Android?

Con un truco bastante más radical que el del proyecto `youtube`: **en Android se
emula el entorno de webOS**.

En webOS la cosa es natural. Hay dos piezas:

- La **web app** (`webos/fidelity/`): la interfaz, en el navegador de la tele.
- El **servicio Node** (`webos/services/com.webosflux.xuptertv.fidelity.service/`):
  habla con el portal, hace de proxy y convierte vídeo. La interfaz le pide cosas
  por Luna, el bus de mensajes de webOS.

En Android no existe nada de eso. Así que el proyecto se lo lleva puesto:

- **Mete Node entero en el APK**, con `nodejs-mobile`. Son unos 60 MB de
  `libnode.so` por arquitectura (arm64, armv7, x86_64).
- **Reutiliza el servicio de webOS sin tocarlo.** El comentario de
  `android/app/src/main/nodejs-project/main.js` lo dice tal cual: *«El código del
  servicio (service/) es el mismo de la IPK y no se modifica: aquí solo se adapta
  el entorno de Android.»*
- **Falsifica lo que Android no tiene.** Dos ejemplos reales del código:
  - Android no tiene un `/tmp` donde escribir, así que `main.js` **parchea el
    módulo `fs` de Node** para que cualquier ruta que empiece por `/tmp/` vaya a
    la caché de la app. Hay una lista entera de funciones interceptadas
    (`readFile`, `writeFile`, `mkdir`, `createReadStream`...).
  - Hay un `node_modules/webos-service/` hecho a mano, que imita el módulo de
    webOS para que el servicio crea que sigue en una LG.

Así, el trabajo de hablar con el portal se escribe **una vez** y corre en los dos
sitios. Lo que cambia es solo el envoltorio y el reproductor.

---

## B. ¿Por qué hay un servidor Node dentro de la app?

Esta es la decisión central del proyecto, y tiene un motivo muy concreto que está
en el `README.md`:

> *El portal **no manda cabeceras CORS** y el cuerpo va cifrado
> (`hex(base64(3DES-EDE/ECB/PKCS7(JSON)))`), así que el protocolo vive en el
> servicio Node, **nunca en la página**.*

Traducido: una página web **no puede** hablar con ese portal. El navegador se lo
prohíbe por CORS, y además las peticiones van cifradas con 3DES, lo que no es
cosa de hacer en la página.

La solución es poner un intermediario dentro del propio aparato. El servicio hace
cuatro trabajos:

- **`magis.js`** (93 KB): habla con el portal. Cifra y descifra las peticiones de
  catálogo, búsqueda, detalle, canales en vivo y resolución de URLs.
- **`proxy.js`** (35 KB): un proxy en `127.0.0.1` por el que pasa el vídeo y los
  subtítulos. Esto es lo que permite añadir cabeceras que el reproductor de la
  tele no sabe mandar.
- **`ffmpeg-relay.js`** (22 KB) más el **binario de FFmpeg** (31 MB): convierte
  vídeo al vuelo, cuando el descodificador de la tele no se lleva bien con el
  formato original.
- **`dnsx.js`** (12 KB): resuelve nombres por DNS-over-HTTPS, para sortear el DNS
  envenenado de la operadora (sección D).

Por eso el `README.md` puede decir: **«Dependencias en el TV: ninguna»**. Todo
viaja dentro del instalador, FFmpeg incluido.

---

## C. ¿Por qué el servicio está escrito en ES5 tan estricto?

Por los LG viejos, y el motivo está documentado con el mensaje de error exacto en
`AGENTS.md` sección 5.

webOS 3.x usa **Node 0.12 con V8 3.28**. En modo estricto, ese motor **rechaza
cualquier función declarada dentro de un bloque**:

    SyntaxError: In strict mode code, functions can only be declared at top level
    or immediately within another function.

Y aquí está lo importante: **una sola de esas funciones hace que el servicio
entero no cargue**. La app entonces muestra «ping no respondió en 25 segundos (el
servicio no arrancó)». En las teles nuevas funciona, así que el fallo aparece
*solo* en webOS 1, 2 y 3 — de los peores de encontrar.

Por eso la regla, que se ve por todo el código del servicio:

```js
/* correcto */
var doRequest = function (ipList, ipIndex) { ... };

/* incorrecto dentro de if/try/for/catch/switch */
function doRequest(ipList, ipIndex) { ... }
```

Y además el servicio no puede usar nada moderno: ni `const`, ni `let`, ni
`class`, ni funciones flecha, ni plantillas de texto, ni `Promise`, ni `Set`, ni
`Map`, ni `.includes`, ni `.startsWith`, ni `for...of`.

Hay dos verificadores para que nadie lo rompa sin darse cuenta:
`scratch/verify_agents_rule.js` y `npx acorn@8 --ecma5`.

---

# Por qué va rápido

## 1. Abres la app: ¿por qué pinta al instante?

Porque **no espera al portal para dibujar la primera pantalla**.

En `webos/fidelity/data/` hay una copia del catálogo guardada en el propio
paquete: `portal.js` (496 KB), `secciones.js` (334 KB) y `destacados.js`
(283 KB). La app pinta con eso de inmediato, y **después** refresca con lo que
diga el portal.

Lo dice el `README.md`: *«La página pinta al instante con `data/portal.js` y
luego refresca desde el servicio.»*

Lo que **siempre** va en vivo, porque no se puede cachear: la búsqueda, el
detalle de un título y la resolución de la URL de reproducción.

Hay una contrapartida honesta: esas copias se generan con
`tools/build-secciones.cjs` y `tools/build-destacados.cjs`, así que **envejecen**.
Si el portal cambia su catálogo, la primera pantalla muestra lo viejo hasta que
llega el refresco.

---

## 2. Navegas el catálogo: ¿por qué las carátulas cargan rápido?

Por una caché de imágenes en disco escrita a mano para Android
(`ImageCache.java`). El comentario explica el problema que resuelve:

> *Sin esto cada apertura de la app volvía a descargar todos los pósteres: la
> interfaz web guarda listas en localStorage pero **ninguna imagen**.*

Dos detalles bien pensados:

- **La clave es solo la ruta de la imagen, no la URL completa.** La misma
  carátula se sirve desde varios servidores y en http o https; si ya se bajó por
  uno, los demás intentos la encuentran y no la vuelven a descargar.
- **No se consulta en bucle.** El comentario avisa de por qué: *«sondear el
  puente desde JS por cada póster visible hunde el rendimiento en esta clase de
  equipos»*. Se pregunta una sola vez por imagen, cuando termina de cargar.

Para el catálogo, los rieles horizontales (`.catalog-rail`) son zona protegida en
`AGENTS.md`, con un detalle de uso: al llegar al último elemento con la flecha
derecha, **vuelve al primero** en vez de bloquearse. Navegación en bucle, como
Netflix.

---

## 3. Eliges una película: ¿qué pasa al darle a reproducir?

La cadena es esta:

1. La interfaz le pide al servicio que resuelva el título.
2. `magis.js` pregunta al portal y recibe algo como
   `{base}/vod/{mediaId}_media.{ts|mp4}`.
3. Antes de abrir la conexión, **se resuelve la IP por DoH** (sección D).
4. El vídeo **no se le da directo al reproductor**: pasa por el proxy local
   (`proxy.js`), que es quien añade las cabeceras que el portal exige y mantiene
   el camuflaje de red.
5. El reproductor pide el vídeo a `127.0.0.1`.

Ese paso por el proxy es lo que hace posible casi todo lo demás: subtítulos,
cambio de audio, camuflaje SNI y los reintentos cuando una conexión falla.

---

## 4. Lo ves en pantalla completa: ¿por qué va fluido en Android?

Porque en Android **no usa el `<video>` del navegador**: usa un reproductor
nativo propio (`NativePlayer.java`, 60 KB) sobre un `SurfaceView`, igual que el
proyecto `youtube`.

Pero aquí hay algo que el otro proyecto no tiene: **dos motores, con cambio
automático**. El comentario del archivo lo explica:

> *Motor principal: **IJKPlayer** (ffmpeg + MediaCodec por hardware)... es el que
> va fluido en estos TV box. Si IJK no carga o falla antes de pintar el primer
> fotograma, la misma carga sigue con **ExoPlayer** sin que [el espectador lo
> note].*

O sea: intenta primero con IJK, que es FFmpeg con descodificación por hardware y
aguanta mejor los formatos raros del portal. Si en **10 segundos** no ha pintado
el primer fotograma (`IJK_RENDER_TIMEOUT_MS`), se pasa a ExoPlayer (Media3) sin
cortar.

Eso es una diferencia de fondo con el proyecto `youtube`: ahí los formatos son
los de YouTube, siempre los mismos. Aquí llega lo que haya en el portal, y hace
falta un plan B.

---

## 5. ¿Qué es el «Modo fluido» y cuándo hace falta?

Es la respuesta a un problema muy concreto de los LG, explicado en el
`README.md`:

> *Algunos VOD del portal llegan en **MPEG-TS con HEVC** y el reproductor de
> webOS 4 los entrecorta.*

Lo que hace el Modo fluido: arranca un **FFmpeg local** que copia los flujos sin
recodificar (`-c copy`, así que no gasta CPU en comprimir) a un **MP4 fragmentado**
con la etiqueta `hvc1`, y lo sirve en `http://127.0.0.1:8787/s/<token>.mp4`.

El resultado: el descodificador de la tele recibe un formato que entiende bien.

Cuatro detalles de cómo está pensado:

- **Se elige por título, no de forma global.** Una película no hereda el ajuste de
  otra; una serie sí lo conserva entre episodios. Por defecto está en Normal.
- **El cambio de audio pasa por el relay** (`&a=<índice>`), porque el reproductor
  nativo no deja cambiar de pista en caliente.
- **Nunca debe quedar en pantalla negra.** Si el vídeo no llega a estado
  reproducible en **15 segundos**, un vigilante (`relayStartWatch`) vuelve a
  Normal **una sola vez por título**, y avisa al espectador.
- **En todas las versiones de webOS entrega fMP4**, no MPEG-TS. Esto se decidió el
  2026-11-06, y el motivo está escrito: *«el pipeline nativo de webOS 1/2/3 no
  demuxa de forma fiable el MPEG-TS crudo y dejaba la pantalla en negro»*. El
  relay mantiene el soporte de `.ts` por compatibilidad, pero la app ya no lo
  pide.

Hay un detalle de empaquetado que da guerra y está avisado en dos sitios: **el
binario de FFmpeg tiene que conservar el permiso de ejecución** (`chmod 755`)
dentro del instalador, porque *«el empaquetador de Windows puede perderlo»*. Para
eso está `tools/fix_ipk_modes.py`.

---

## 6. TV en vivo: ¿por qué se congelaba y cómo se arregló?

Esta es la mejor historia de depuración del proyecto, y está documentada con
mediciones en `AGENTS.md` sección 7.4.

**El síntoma:** la imagen se congelaba, se adelantaba y luego **retrocedía un
segundo**.

**La causa:** la CDN del portal está replicada en varios servidores, y cada uno
devuelve un número de secuencia distinto en el manifiesto HLS. La medición real
que está anotada:

```
66498 → 66455 (-43) → 66502 (+47) → 66507 → 66463 (-44) → 66511 (+48)
```

El reproductor de webOS interpreta esos saltos hacia atrás como que alguien ha
cambiado de posición, y se atraganta.

Lo comprobaron también en canales normales: `ON DIRECTV HD` retrocedió **5 veces
en 60 segundos**, con **cero huecos de segmentos** — o sea, no faltaba vídeo, solo
estaba mal numerado. `DAZN 1 HD`, 2 veces en 75 segundos. Y los canales curados
como ESPN **no oscilan nunca**, lo que confirma que el defecto es de la réplica
del portal, no de la tele.

**El arreglo** (`rewriteHlsManifest` en `proxy.js`): el proxy **renumera la
secuencia él mismo**, de forma que siempre avance. Lleva una tabla de qué número
le dio a cada segmento; uno ya visto conserva el suyo, uno nuevo suma +1. Así la
tele nunca ve un salto atrás.

Para los canales 24/7 añade dos cosas más: entrega solo los últimos segmentos
(ventana corta y estable) y arranca 15 segundos antes del borde en vivo
(`#EXT-X-START:TIME-OFFSET=-15`).

**Y lo que está prohibido hacer**, que es igual de interesante: en TV en vivo
**jamás se toca `currentTime` ni se fuerzan saltos**. El motivo está escrito:
hacerlo *«destruye la sincronización del demuxer nativo de Starfish y dispara
`MEDIA_ERR_DECODE` (err=3), congelando la imagen»*. Está explícitamente prohibido
«arreglar» el problema de la secuencia con saltos o reinicios: hay que arreglarlo
en el manifiesto.

Lo que el VOD **no** sufre: los manifiestos con `#EXT-X-ENDLIST` no se tocan.

---

## 7. Transmites a otra tele: ¿qué tecnología usa?

Aquí la diferencia con el proyecto `youtube` es grande: **este manda el vídeo de
verdad**, y soporta tres sistemas distintos.

| Sistema | Archivo | Qué es |
| --- | --- | --- |
| **DLNA / UPnP** | `DlnaCaster.java` (45 KB) | Televisores y equipos que anuncian AVTransport |
| **Google Cast** | `GoogleCastSender.java` | Chromecast |
| **AirRecied / My Multimedia** | `AirReceivers.java` | Apps que convierten una tele o box en receptor |

**Cómo encuentra los aparatos:** manda un SSDP M-SEARCH a `239.255.255.250:1900`
y lee la descripción de quien contesta (nombre y dirección de control). Busca
DLNA y Chromecast **a la vez**. Para AirRecied usa mDNS, con el nombre
`_mymultimedia._tcp`.

**Cómo manda el vídeo:** con SOAP, `SetAVTransportURI` y luego `Play`.

Y aquí está el problema interesante que tuvo que resolver, en el comentario de
`DlnaCaster.java`:

> *El vídeo sale del proxy local (`http://127.0.0.1:PUERTO/...`), **que el TV no
> ve**. Para esos enlaces se abre un puente TCP en la IP WiFi del teléfono que
> reenvía al proxy, y **SOLO acepta conexiones del televisor elegido**.*

O sea: el vídeo vive en `127.0.0.1`, que para la otra tele significa «ella misma».
Así que la app abre un puente en su IP de la red WiFi y reenvía. Y lo limita al
aparato elegido, que es lo correcto: si no, cualquiera en la red podría engancharse.

Hay un segundo camino más eficiente: si el receptor acepta cabeceras, recibe el
enlace original con los datos que el portal exige y **lo descarga él solo**. Así
el móvil o la box no tiene que reenviar nada, y se puede adelantar desde el propio
receptor.

**La comparación con `youtube`:** ahí el móvil solo manda el id del vídeo y la
tele lo descarga de YouTube (DIAL + Lounge). Aquí el contenido no es público, así
que hay que reenviarlo o pasar las cabeceras. Más trabajo, y más dependiente de la
red.

---

## 8. Después de mucho uso: ¿ocupa memoria?

Es la pregunta donde este proyecto tiene **más presión** que el de `youtube`, por
una razón que el propio `AGENTS.md` repite: las teles objetivo tienen **1 GB de
RAM**.

Lo que hace a su favor:

- **Las carátulas van a disco, no a memoria** (`ImageCache.java`).
- **FFmpeg copia, no recodifica** (`-c copy`), así que no construye fotogramas en
  memoria.
- **La ventana de los canales 24/7 es corta**: solo los últimos segmentos, no todo
  el historial.

Y un caso muy concreto de arranque, en `AGENTS.md` sección 4, que explica un
retraso que parecía un fallo: en teles de 1 GB, arrancar en frío **más copiar los
31 MB de FFmpeg a `/tmp`** puede retrasar la primera respuesta del servicio más de
**25 segundos**, y la app lo interpretaba como «el servicio no arrancó». La
solución fue diferir la autocomprobación de FFmpeg con un `setTimeout(..., 4000)`,
para que el servicio responda primero y haga sus cosas después.

Una diferencia honesta con `youtube`: ahí hay un trabajo fino de reciclar la
tubería de vídeo y recortar búferes. Aquí el reproductor es de otros (IJK,
ExoPlayer, el nativo de webOS), así que esa gestión no está en este código.

---

# Red y bloqueos

## D. ¿Por qué hay DNS-over-HTTPS en una app de TV?

Porque en varios países las operadoras bloquean el portal **envenenando el DNS**.
El `README.md` lo explica muy claro:

> *El televisor pregunta por el dominio del portal/CDN y recibe una dirección
> muerta, así que el vídeo falla aunque los servidores estén funcionando. **No es
> una VPN ni un bloqueo de puerto, es la respuesta DNS.**

`AGENTS.md` nombra los casos concretos: Chile, Cable Éxito, Claro, Movistar. La
técnica que describe es que el operador **secuestra el puerto UDP 53** e inyecta
respuestas falsas.

La respuesta del proyecto es `dnsx.js`, un resolutor DNS-over-HTTPS, con una regla
tajante: **ninguna conexión al CDN abre un socket sin tener antes la IP resuelta
por DoH** (`resolveHostIp`). Nunca se toca el resolutor del televisor ni el puerto
53 del operador.

Y un detalle de diseño que vale la pena: el pool de resolutores tiene que mantener
**varios proveedores independientes, de nubes y continentes distintos** (Cloudflare,
Google, AdGuard, AliDNS, DNS.SB, NextDNS). El motivo escrito: que un bloqueo por
IP en el puerto 443 no anule toda la resolución de golpe.

---

## E. ¿Qué es el camuflaje SNI?

El segundo nivel de defensa, para cuando el bloqueo no es por DNS sino por
inspección de paquetes (DPI).

Cuando se abre una conexión HTTPS, el nombre del servidor viaja **en claro** en un
campo llamado SNI, antes de que empiece el cifrado. Un operador puede leerlo y
cortar la conexión por ese nombre.

Lo que hace `proxy.js`:

1. **Primero, conexión transparente**: usa el protocolo original del CDN y **el
   nombre real** en el SNI. Si la red no bloquea nada, esto es lo que se usa
   siempre.
2. **Si falla por bloqueo** (reset TCP, timeout, o un 403/451) y el CDN es
   CacheFly, **reintenta una vez** poniendo `cachefly.net` como nombre. Es un
   nombre genérico de esa red, que el operador no suele tener en su lista.

Hay un tercer reintento, por un motivo distinto y bastante curioso: **la pila TLS
de webOS 1/2/3 es demasiado vieja** para algunos servidores. Así que si HTTPS
falla por eso, reintenta en HTTP; y si HTTP falla por DPI, reintenta en HTTPS.

El código insiste en que **el camuflaje es solo un respaldo**. No es el camino
normal.

---

## F. ¿Qué son las «semillas»?

Sesiones anónimas para entrar al portal cuando devuelve un error de bloqueo
regional (`portal100024`). Están en `magis.js`.

Cómo funciona el rescate:

- Hay un **pool** de semillas, cacheado en `/tmp/xuper-seeds.json`.
- Se **filtran por fecha de caducidad** (`exp`).
- Si el portal responde `aaa100027` o `aaa100028` para una, **se marca como
  muerta**.
- Ante un `portal100024`, **se reintenta con otra**.

`AGENTS.md` prohíbe expresamente simplificar esto a una sola semilla al azar: *«en
países bloqueados es la única salida y varias semillas del pool pueden estar
caducadas»*.

Y aclara qué son, que es importante: **«son sesiones prestadas del plugin de
referencia; no son credenciales de usuario»**. No hay cuentas de nadie aquí.

Hay herramientas para mantenerlas al día: `tools/mint-seeds.js`,
`tools/push-seeds.js`, `ACTUALIZAR-SEMILLAS.bat` y hasta una tarea programada
(`tools/instalar-tarea-semillas.bat`).

---

## G. ¿Qué datos míos salen del aparato?

- **Al portal** va una sesión anónima de dispositivo. El `THIRD_PARTY.md` dice que
  el repositorio **no incluye credenciales**, y que la app *«consulta el portal en
  tiempo de ejecución con una sesión anónima»*.
- **A los resolutores DoH** va el nombre del dominio que se consulta. Eso es
  inevitable: es lo que se les pregunta.
- **El diagnóstico de TV en vivo** registra tiempo, buffer, estado y errores
  **sin mostrar URL, token ni cabeceras** (está en el `README.md`).
- **`dnsx.js` no guarda en disco** enlaces de reproducción ni credenciales.
- **La cuenta de Ajustes es local.** El `README.md` la llama «cuenta local».

Una diferencia con `youtube`: ahí había una sección entera de privacidad bien
pensada (el hash parcial de SponsorBlock, la limpieza de la pantalla de problemas).
Aquí la privacidad está más en «no se guarda nada sensible» que en técnicas
específicas.

---

# Mantenimiento

## H. ¿Por qué hay tantas «zonas protegidas» en AGENTS.md?

Porque son las partes que **costaron mucho de hacer funcionar y se rompen con
facilidad** si alguien las «simplifica» sin conocer el porqué.

El documento marca cuatro zonas que no se tocan sin permiso explícito, cada una
con su frase de autorización: `"modificar reproducción"`, `"modificar Modo
Fluido"`, `"modificar TV en vivo"`, `"modificar favoritos de TV"`, `"modificar
carrusel"`.

Y lo que lo hace útil de verdad: **cada regla trae el porqué, con la fecha y a
veces la medición**. Un par de ejemplos que ya salieron arriba:

- No forzar saltos en vivo → porque dispara `MEDIA_ERR_DECODE` en el demuxer de
  Starfish.
- No declarar funciones dentro de bloques → porque V8 3.28 no carga el servicio.
- No poner `"public": true` en `services.json` → porque `ls-hubd` en webOS 4+
  bloquea las llamadas con «Denied method call for category /». Incluso cita los
  commits donde pasó: `e30aa9e` y `4bb57f9`.

Eso es lo que distingue un documento de reglas útil de una lista de prohibiciones:
cualquiera que lo lea entiende **qué se rompe** si lo desobedece.

También hay un protocolo de 17 comprobaciones antes de entregar un cambio
(sección 3), con un verificador automático:
`node scratch/verify_agents_rule.js`.

---

## I. ¿Cómo sé qué falló si algo va mal?

Hay varias capas, y bastante pensadas para quien no es técnico:

- **Ajustes → Diagnóstico → Ver TV en vivo**: tiempo, buffer, estado del
  reproductor y errores del proxy. Sin URL ni tokens, para poder compartir la
  pantalla.
- **La línea `HLS:`** muestra segmentos originales y entregados, y las secuencias
  original y entregada (`segs=6/4 ms=66498/66500`). Sirve para ver de un vistazo
  si la renumeración de la sección 6 está activa.
- **El servicio responde a `ping` aunque esté roto.** Esto está muy bien pensado:
  `index.js` carga sus módulos con `try/catch`, así que si uno falla, el servicio
  **igual contesta** e informa de qué módulo y con qué mensaje (`loadErrors`), más
  la versión real de Node de la tele. Sale en Diagnóstico → «Servicio XuperTV».
  Sin eso, el único síntoma sería el inútil «ping no respondió en 25 segundos».
- **`DIAGNOSTICO-TV.bat`** para diagnosticar desde el PC.
- El instalador comprueba, después de instalar, que el servicio existe y responde;
  si no, **dice que desenchufes la tele 30 segundos**.

---

## J. ¿Cómo se compila e instala?

Hay un `.bat` para cada caso:

| Archivo | Para qué |
| --- | --- |
| `compilar-all.bat` | Todo |
| `compilar-webOsLG.bat` | Solo el `.ipk` de LG |
| `compilar-Android.bat` | Solo el `.apk` |
| `compilar-tvBox.bat` | Para la TV box |
| `antes_deCompilar.bat` | Comprobaciones previas |
| `INSTALAR-XUPERTV.bat` | Instalar en la tele, sin terminal |

**Instalar en una LG** es la parte con más trabajo invisible. Doble clic, la IP de
la tele y la clave del modo desarrollador. No hace falta Node ni `ares-cli`: usa
el cliente SSH que ya trae Windows.

Y resuelve solo una lista de problemas que son, literalmente, la causa habitual de
que esto falle:

- **El puerto es el 9922**, no el 22. Prueba los dos.
- **Criptografía antigua**: webOS 4 lleva OpenSSH 6.1, que solo ofrece `ssh-rsa`
  con SHA-1, y el OpenSSH 9 de Windows lo rechaza por defecto. El instalador lo
  reactiva **solo para esa conexión**.
- **El usuario cambia según el firmware**: `prisoner` en la mayoría, `prisioner`
  (con i) en algunas. Prueba los dos y recuerda el que funcionó.
- **KEY SERVER**: si la tele lo tiene activado no acepta la clave como contraseña.
  Entonces el instalador descarga la clave privada cifrada de
  `http://IP:9991/webos_rsa`, la descifra y entra con `ssh -i`. **La clave se borra
  al terminar.**
- Si no sabes la IP, escribes `B` y **la busca en tu red**.

Reglas de publicación (`AGENTS.md` sección 6), que son tus propias reglas de
trabajo: al subir versión hay que actualizar `version.json` (con el sha256 del
IPK), `currentVer` en `app.js` y `appinfo.json`. Y **primero se entrega el IPK para
probar**; la release en GitHub no se crea hasta que tú lo confirmes.

Guía visual sin internet: [`docs/instalar/index.html`](../asenix-tv-WebOs-Android/docs/instalar/index.html).

---

## K. ¿En qué se parece y en qué se diferencia del proyecto `youtube`?

Los dos son clientes de TV tuyos, para webOS y Android, con interfaz web y
reproductor nativo en Android. Pero la forma de resolver los problemas es muy
distinta, porque los problemas son distintos.

| | `youtube` | `asenix-tv` |
| --- | --- | --- |
| **Lenguaje** | TypeScript, un solo bundle | JavaScript (ES5 en el servicio) |
| **Dónde vive la lógica** | Toda en la página | **Partida**: página + servicio Node |
| **Por qué** | YouTube se puede consultar desde la página | El portal no manda CORS y va cifrado |
| **Tamaño del núcleo** | `main.ts` 130 KB | `app.js` 635 KB |
| **Reproductor propio** | Sí, DASH y DRM escritos a mano | No: usa IJK, ExoPlayer o el nativo |
| **Convierte vídeo** | No | **Sí**: FFmpeg dentro del paquete (31 MB) |
| **Transmitir** | DIAL + Lounge (solo manda el id) | DLNA, Cast y AirRecied (**manda el vídeo**) |
| **Problema de red** | Ninguno especial | DoH, camuflaje SNI, semillas |
| **Android** | App Java con WebView | App Java **+ Node entero dentro** (60 MB) |
| **Catálogo inicial** | Se pide a YouTube | Copia guardada en el paquete (~1,1 MB) |

Dónde está el mérito de cada uno, visto desde el código:

- **`youtube`** destaca en el **rendimiento del reproductor**: reciclar la tubería
  para no perder 950 ms, recortar búferes, precargar al dejar el cursor quieto,
  mandar el parseo a un worker. Es trabajo de afinar.
- **`asenix-tv`** destaca en **hacer que algo funcione donde no debería**: un Node
  completo metido en un APK con el `fs` parcheado, DNS por HTTPS para sortear a la
  operadora, renumerar manifiestos HLS porque la CDN del portal viene mal, ES5
  estricto para teles de hace diez años. Es trabajo de supervivencia.

---

## Resumen

| # | Pregunta | Respuesta corta | Dónde está |
| --- | --- | --- | --- |
| A | ¿Una app para LG y Android? | En Android se emula webOS con Node dentro del APK | `nodejs-project/main.js` |
| B | ¿Por qué un Node dentro? | El portal no manda CORS y va cifrado con 3DES | `magis.js`, `README.md` |
| C | ¿Por qué ES5 estricto? | webOS 3.x es Node 0.12 / V8 3.28 | `AGENTS.md` §5 |
| 1 | ¿Por qué pinta al instante? | Trae una copia del catálogo en el paquete | `data/portal.js` |
| 2 | ¿Carátulas rápidas? | Caché en disco, con la ruta como clave | `ImageCache.java` |
| 3 | ¿Qué pasa al reproducir? | Resuelve, saca la IP por DoH y pasa por el proxy local | `proxy.js` |
| 4 | ¿Por qué va fluido? | IJK por hardware, y ExoPlayer de respaldo | `NativePlayer.java` |
| 5 | ¿Modo fluido? | FFmpeg local convierte MPEG-TS/HEVC a fMP4 | `ffmpeg-relay.js` |
| 6 | ¿Por qué se congelaba el directo? | La CDN manda secuencias desordenadas; el proxy renumera | `AGENTS.md` §7.4 |
| 7 | ¿Cómo transmite? | DLNA, Cast y AirRecied, con puente TCP | `DlnaCaster.java` |
| 8 | ¿Ocupa memoria? | Imágenes a disco, FFmpeg copia sin recodificar | `ImageCache.java` |
| D | ¿Por qué DoH? | Las operadoras envenenan el DNS del portal | `dnsx.js` |
| E | ¿Camuflaje SNI? | Nombre real primero; `cachefly.net` solo de respaldo | `proxy.js` |
| F | ¿Semillas? | Sesiones anónimas con pool, para el bloqueo regional | `magis.js` |
| G | ¿Qué datos salen? | Sesión anónima; sin credenciales ni URLs guardadas | `THIRD_PARTY.md` |
| H | ¿Zonas protegidas? | Lo que costó arreglar, con el porqué y la fecha | `AGENTS.md` |
| I | ¿Qué falló? | Diagnóstico en la app; el servicio responde aun roto | `index.js` |
| J | ¿Compilar e instalar? | Un `.bat` por plataforma; el instalador resuelve el SSH | `tools/instalar-tv.ps1` |

---

## Si quieres números reales

Los datos de este documento son los que el proyecto anota (las mediciones de
secuencias HLS, los 15 s del vigilante, los 25 s del arranque en frío). Para medir
en el aparato están `DIAGNOSTICO-TV.bat` y la pantalla
**Ajustes → Diagnóstico** de la app.
