# `youtube` vs `asenix-tv` — pros y contras

Comparación de tus dos clientes de TV. Los dos hacen lo mismo en apariencia
(interfaz web + reproductor nativo, para webOS y Android), pero resuelven
problemas distintos y eso les da fortalezas y debilidades opuestas.

Detalle de cada uno: [`respondiendo_dudas.md`](respondiendo_dudas.md) y
[`respondiendo_dudas_asenixtv.md`](respondiendo_dudas_asenixtv.md).

Sale de leer el código y los documentos de los dos proyectos. **No se ejecutó ni
se midió nada en un aparato.**

---

## Lo básico, lado a lado

| | `youtube` | `asenix-tv` |
| --- | --- | --- |
| **Versión** | 1.0.11 | 3.1.135 |
| **Lenguaje** | TypeScript | JavaScript (ES5 en el servicio) + Java |
| **Código fuente** | ~3,1 MB de `.ts` | ~7,4 MB de `.js` y `.java` |
| **De quién depende** | De YouTube | De un portal de terceros |
| **Paquete Android** | unos 6 MB (según `app_tv_box.md`) | **89,7 MB** |
| **Paquete LG** | pocos MB | **22,2 MB** |
| **Reproductor** | Propio, escrito a mano | De otros (IJK / ExoPlayer / nativo) |
| **webOS soportado** | 1.x a 6+ | 1.x a 6+ |

Esa diferencia de tamaño no es descuido: son los 60 MB de Node y los 31 MB de
FFmpeg que `asenix-tv` necesita llevar dentro. Lo explico abajo.

---

# `youtube`

## Pros

**1. El reproductor es tuyo, y eso se nota en el rendimiento.**
DASH escrito a mano, con decisiones medidas: reciclar la tubería de vídeo para no
perder 950 ms entre vídeos, recortar búferes en vez de tirarlos, precargar cuando
dejas el cursor quieto sobre una tarjeta. Nada de eso te lo da una librería.

**2. Los comentarios del código son documentación de verdad.**
Casi cada archivo empieza explicando *por qué* está hecho así, con números y
fechas: «leer JSON es 160 ms más rápido que el clonado estructurado», «visto en
tu TV el 2026-11-14». Dentro de un año eso vale oro.

**3. Un solo código para las dos plataformas, de forma limpia.**
Todo el TypeScript ignora en qué aparato está; solo `core/platform.ts` sabe la
diferencia. Añadir algo a webOS y Android es escribirlo una vez.

**4. La privacidad está pensada, no improvisada.**
SponsorBlock pregunta por un trozo del hash para que el servidor no sepa qué ves.
La pantalla de problemas limpia tokens, correos y búsquedas porque sabe que la
gente la fotografía. Son decisiones deliberadas.

**5. TypeScript con `tsc --noEmit` limpio.**
Los tipos atrapan errores antes de llegar a la tele. En un proyecto donde probar
significa compilar, instalar por ADB y mirar la pantalla, eso ahorra mucho tiempo.

**6. Paquete pequeño.**
Unos 6 MB en la box, frente a los 45 MB del YouTube oficial. En un aparato con
poco espacio eso importa.

**7. Personalización muy por encima de lo normal.**
Temas, colores, tamaños de letra, iconos, logos propios, y poder guardar tu
combinación. `views/settings.ts` son 135 KB.

## Contras

**1. Dependes de que YouTube no cambie nada.**
Es el riesgo grande. La app imita a la app de TV: usa *innertube*, *onesie*,
*SABR*, el *Lounge*. Nada de eso es público ni estable. El día que YouTube cambie
el formato, se rompe, y arreglarlo exige entender protocolos sin documentar.

**2. No hay pruebas automatizadas.**
No hay `test` en el `package.json` ni archivos de prueba. Toda la verificación es
`tsc` y probar a mano en la tele. Para 3 MB de código con un reproductor DASH
propio, es poco: un cambio en `dash.ts` o `pipeline.ts` solo se nota al verlo
fallar.

**3. Mucha superficie que mantener tú solo.**
`own-player.ts` son 296 KB, `dash.ts` 93 KB, `drm-engine.ts` 41 KB. Es un
reproductor completo. Lo bueno de que sea tuyo es el control; lo malo es que cada
códec raro y cada tele con manías es tu problema.

**4. Los números de rendimiento no están verificados hoy.**
Están en los comentarios, medidos cuando se escribieron. No hay nada que los
vuelva a medir, así que no sabes si siguen siendo verdad.

**5. Documentación desactualizada.**
`COMPILAR.md` dice «Bolli YouTube» y avisa de que falta `apps/bolli-youtube/`,
que ya existe. Pequeño, pero es lo primero que lee alguien nuevo.

**6. Nombre del proyecto a medio cambiar.**
Entre `com.bolli.youtube`, «Bolli YouTube» y «YouTube Alvaro» hay una mezcla. Lo
vimos con el nombre al transmitir: la parte DIAL ya decía lo correcto y el Lounge
seguía diciendo «Bolli YouTube».

---

# `asenix-tv`

## Pros

**1. `AGENTS.md` es el mejor documento de los dos proyectos.**
Cada regla trae **el porqué, la fecha y a veces la medición**: la secuencia HLS
real que falla, los commits donde `"public": true` rompió el bus de webOS, el
mensaje de error exacto de V8 3.28. No es una lista de prohibiciones, es
conocimiento guardado. Si alguien desobedece, sabe qué va a romper.

**2. Resuelve problemas que no deberían tener solución.**
Un Node completo dentro del APK con el `fs` parcheado para fingir `/tmp`. DNS por
HTTPS para sortear a la operadora. Renumerar manifiestos HLS porque la CDN del
portal viene mal. FFmpeg dentro del paquete. Cada una de esas cosas, por
separado, es ingeniosa.

**3. Reutiliza el servicio sin duplicarlo.**
El mismo código Node corre en la LG y dentro del APK. El comentario lo dice: «es
el mismo de la IPK y no se modifica». Un solo sitio donde arreglar el protocolo
del portal.

**4. Degrada con elegancia, en varios sitios.**
IJK y si falla ExoPlayer, sin que se note. El Modo fluido vuelve a Normal si en
15 s no hay imagen. El servicio responde a `ping` aunque un módulo no cargue, y
dice cuál falló. Reintentos HTTP↔HTTPS según la tele. Es un patrón que se repite,
no casualidad.

**5. El instalador es excepcional.**
Resuelve el puerto 9922, la criptografía vieja de OpenSSH 6.1, los dos nombres de
usuario posibles, el KEY SERVER, y busca la IP si no la sabes. Todo eso son
problemas reales que harían abandonar a cualquiera. Y es doble clic.

**6. Diagnóstico pensado para quien no es técnico.**
Una pantalla que se puede fotografiar, sin URLs ni tokens. La línea `HLS:` que
dice de un vistazo si la renumeración funciona. `DIAGNOSTICO-TV.bat`. El
instalador diciéndote «desenchufa la tele 30 segundos».

**7. Tiene un verificador y un protocolo de entrega.**
17 comprobaciones antes de dar un cambio por bueno. Es más disciplina de proceso
que la del otro proyecto.

## Contras

**1. El verificador que `AGENTS.md` exige no existe.**
Esto es lo más serio que encontré. El documento lo pide en la comprobación 2 y en
la sección 5:

```
node scratch/verify_agents_rule.js
```

Pero **no hay carpeta `scratch/` ni ese archivo** en el repositorio. Busqué
`verify*` por todo el proyecto y no hay nada. También se cita
`analysis/kino-plugin-xuper/src/session.js` como origen de las semillas, y esa
carpeta tampoco está.

O sea: la regla que protege de romper el servicio en webOS 3.x **no se puede
comprobar automáticamente**, aunque el protocolo diga que es obligatorio. Sí
funciona `npx acorn@8 --ecma5`, que es externo.

**2. Dependes de un portal de terceros, y eso es más frágil aún.**
`youtube` depende de YouTube, que al menos es estable por tamaño. Aquí dependes de
un portal que ya devuelve bloqueos regionales, cuyas semillas caducan y cuya CDN
manda manifiestos defectuosos. Si el portal cierra o cambia su cifrado, no hay
app.

**3. 89,7 MB de APK.**
Catorce veces el de `youtube`. En una box con poco espacio es mucho, sobre todo
cuando el `app_tv_box.md` cuenta que andas buscando megas. Es el precio de llevar
Node y FFmpeg, pero es un precio alto.

**4. `app.js` son 635 KB en un solo archivo.**
Ahí está toda la navegación, el panel y el reproductor. Sin módulos y sin tipos.
Cualquier cambio obliga a moverse por un archivo enorme, y `AGENTS.md` tiene que
listar nombres de funciones concretas (`streamMode`, `forceRelay`,
`resolveSmooth`) para proteger zonas dentro de él. Eso es síntoma de que el
archivo hace demasiadas cosas.

**5. ES5 estricto en el servicio es un impuesto permanente.**
Nada de `const`, `let`, `class`, flechas, plantillas, `Promise`, `Set`, `Map`,
`.includes`, `.startsWith`, `for...of`. Y las funciones no pueden declararse
dentro de bloques. Todo por las teles viejas. Se paga en cada línea nueva, y el
castigo por olvidarlo es que el servicio no arranca.

**6. La raíz del repositorio está desordenada.**
Hay `dddd.html`, `z fin 2026-11-19-060553-hola.txt` (268 KB),
`z finnnnnnnnnnnnnnnnn.md`, `z ultimo.md`, más seis `.md` de historial y
pendientes. Cuesta saber qué es vigente y qué es resto de una sesión de trabajo.

**7. El catálogo guardado envejece.**
`portal.js` (496 KB), `secciones.js` (334 KB) y `destacados.js` (283 KB) hacen que
pinte al instante, pero son una foto. Si el portal cambia, la primera pantalla
muestra lo viejo hasta el refresco.

**8. Zona legal más incómoda.**
Tus propios documentos lo reconocen: los gráficos vienen del APK original y «los
derechos siguen siendo de sus autores». El `README.md` aclara que no se elude DRM
ni geobloqueo, lo cual está bien, pero el proyecto vive más cerca del límite que
el otro. Y FFmpeg es **GPLv3**, lo que impone obligaciones de licencia al
distribuir (ya tienes el texto dentro del IPK, que es lo correcto).

---

## Cara a cara, por temas

| Tema | Gana | Por qué |
| --- | --- | --- |
| **Rendimiento del reproductor** | `youtube` | Tubería reciclada, búferes recortados, precarga medida |
| **Documentación de decisiones** | `asenix-tv` | `AGENTS.md` con porqués, fechas y mediciones |
| **Seguridad al cambiar código** | `youtube` | TypeScript atrapa errores; el otro no tiene tipos ni el verificador que exige |
| **Resistencia a fallos** | `asenix-tv` | Dos motores, vigilante anti-negro, servicio que responde roto |
| **Tamaño** | `youtube` | 6 MB contra 89,7 MB |
| **Instalación** | `asenix-tv` | El instalador resuelve media docena de problemas de SSH |
| **Organización del código** | `youtube` | Módulos pequeños y con nombre; el otro tiene un `app.js` de 635 KB |
| **Orden del repositorio** | `youtube` | La raíz del otro tiene archivos `z ...` y HTML sueltos |
| **Privacidad** | `youtube` | Hash parcial, limpieza de la pantalla de problemas |
| **Resolver red hostil** | `asenix-tv` | DoH, camuflaje SNI, semillas |
| **Riesgo de dependencia** | `youtube` | YouTube es más estable que un portal pequeño |
| **Pruebas automatizadas** | **ninguno** | Uno no tiene; el otro las exige y el script no está |

---

## Qué le pediría a cada uno

Si tuviera que elegir **una cosa** por proyecto:

**`youtube`: pruebas del reproductor.**
No pruebas de interfaz, que en una tele son un lío. Pruebas de las partes que son
lógica pura: parsear manifiestos DASH, elegir formato, decidir calidad, calcular
qué recortar del búfer. Eso se prueba en Node sin tele. Hoy un error ahí solo se
descubre viendo fallar un vídeo.

**`asenix-tv`: escribir el verificador que falta.**
`verify_agents_rule.js` es la pieza que sostiene todo el protocolo de entrega, y
no existe. Detectar funciones declaradas dentro de bloques es un recorrido de AST
con `acorn`, que ya usas. Sin él, la regla que impide romper webOS 3.x depende de
que alguien se acuerde.

Y una para los dos: **ninguno tiene nada que vuelva a medir los números**. Todas
esas cifras bonitas de los comentarios son de cuando se escribieron. Un script que
las midiera de nuevo diría si siguen siendo ciertas.

---

## En una frase cada uno

**`youtube`** es un proyecto de **afinar**: controlas todo el camino del vídeo y
has pulido cada tramo, con el coste de mantener un reproductor entero.

**`asenix-tv`** es un proyecto de **sobrevivir**: haces funcionar algo en teles
viejas, con una red hostil y un portal que no colabora, con el coste de un
paquete enorme y mucha pieza frágil.

Los dos son buenos en lo suyo. Lo que les falta también es distinto: a uno,
pruebas; al otro, la herramienta que sus propias reglas dan por hecha.
