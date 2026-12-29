# Reunión Diseño & Contenidos — Somos Coto

Página estática (un solo `index.html`, sin build) publicada en GitHub Pages: https://ci-coto.github.io/reuniones/

## Cómo trabajar acá
- Idioma: español rioplatense (voseo) en la interfaz y en las respuestas. Trato amable y sofisticado.
- Cambios chicos y precisos; probar en el navegador antes de dar algo por terminado.
- El repo es público (Pages): todo lo que se suba es visible. **No poner tareas reales en el archivo** (`SEMILLA` queda vacía): los datos viven en la nube.
- **Versión visible**: abajo a la izquierda, en blanco sobre el rojo del menú (en celular, una etiqueta roja arriba de la barra de abajo) (`#app-version`, al final de `index.html`). Solo el número, sin fecha (ej.: `v1.05`). En cada cambio que se mergea, subir el número en 0.01 y avisarle al usuario el número nuevo.
- **Fuentes propias**: Montserrat, Dosis, Roboto, Inter, Oswald y Permanent Marker salen de `/fuentes/fuentes.css` (carpeta `fuentes/` del repo `CI-COTO/ci-coto.github.io`), no de Google Fonts: hay computadoras que bloquean gstatic.com y las piezas salían en Times. No volver a enlazar Google Fonts.

## Diseño (v1.01)
- Desde la v2.0 vuelven las esquinas redondeadas (se sacó la regla global `border-radius:0!important`) y cada tarea es una tarjeta. Rojo `#E64535`.
- Tus tareas (las que creaste, `creadoPor`, o si no tiene, `por`) llevan a la izquierda tu color del perfil (`--pf-yo`, clase `mia`). Al editar se guarda también `porCol` en el JSON (no cambia las reglas).
- Los `textarea.auto` crecen solos (`field-sizing:content` y, si el navegador no lo soporta, `crecer()` en JS).
- Encabezado: título y Bajar .csv; la fecha de la reunión va en su propia línea debajo. Debajo, la barra de reuniones (cada reunión tiene sus propias tareas).
- Cada tarea es una fila de una línea (fecha, nombre, quién aprueba, piezas con equipo y estado, cantidad de piezas, y debajo el último comentario) que se abre para editar (`abiertas`, solo en memoria). Franja roja a la izquierda si vence en 3 días o menos.

## Menú común de la plataforma (v1.06)
- **Menú común de la plataforma** (desde v1.06): la página carga `/plataforma.css` y `/plataforma.js`, que viven en el repo `CI-COTO/ci-coto.github.io` (https://ci-coto.github.io/, el Inicio). Arman el menú lateral rojo igual en las cuatro páginas: Inicio, Carteleras, Plantillas y Reuniones con contadores, campanita de avisos, nombre y foto (`somoscoto.miNombre`, `somoscoto.miAvatar`), y debajo de la app actual sus secciones. Las secciones se *espejan*: el menú propio (`aside.side`, con Tablero, Resumen y Reuniones) sigue en el HTML pero escondido (`html.pf-on .side`), y el menú común copia sus botones `.s-nav[data-vista]` (texto, `.cnt`, `aria-current`) y les hace click. "Cambiar" usa el ingreso propio de Reuniones (`#s-cam`). Mientras se ve la pantalla de ingreso (`#app` escondido) el menú no se muestra. Cualquier cambio del menú se hace en `ci-coto.github.io`, no acá.

## Usuario y menú propio (v1.03, hoy escondido por el menú común)
- Usuario = el mismo de Plantillas: las dos apps están en `ci-coto.github.io` (mismo origen), así que comparten `localStorage`. El nombre se lee y se guarda en `somoscoto.miNombre` (JSON, la llave de Plantillas; hasta la v2.0 se llamaba `gastlyos.miNombre` y la copia `plataforma.js`). Sin nombre se muestra la pantalla «¿Cómo te llamás?»; «Cambiar» lo cambia también para Plantillas en esa compu. Sin contraseña.
- Cada cambio en una tarea guarda `por` (nombre) y `porEl` (ISO) dentro del JSON; las nuevas, también `creadoPor`. Se muestra como «Última edición» al abrir la tarea. No cambia las reglas de Firestore (todo va dentro de `json`).
- Menú lateral rojo como el de Plantillas (contraíble, preferencia compartida `somoscoto.menuMini`): Tablero, Resumen, Reuniones (lista de todas) y enlaces a Plantillas y Carteleras; abajo, el usuario. Las secciones se cambian con `body[data-vista]`. En celular: barra de abajo fija con las secciones y una barra roja arriba con la marca y el usuario; las tareas son tarjetas separadas y el editor va en una columna (etiquetas arriba de cada campo, cada pieza en su bloque).
- El encabezado es claro (el rojo lo lleva el menú). El h1 (y el de la pantalla de ingreso) va en Montserrat 800 apretada, como el de Plantillas; los títulos de sección siguen en Dosis.
- Al abrir por primera vez en una compu (sin copia local) se va a la última reunión con tareas (`actualAuto`), no a una vacía de hoy.

## Foto de perfil (v1.05)
- Pantalla oscura tipo Netflix (`#fotos`) con 9 opciones: Coqui (el perro con chomba de COTO) y 8 ilustraciones. Las imágenes viven en `avatares/<id>.jpg` (256×256), sin nombres debajo (el nombre queda como texto al pasar el mouse); la lista está en `AVATARES` dentro de `index.html`.
- Solo se abre al tocar la foto del menú (desde v1.07 ya no aparece sola al entrar).
- Se guarda en `somoscoto.miAvatar` (mismo navegador y mismo origen que Plantillas, así que Plantillas podría leerla). Sin foto se ve la inicial.
- Al editar una tarea se guarda `porAv` junto a `por`, y "Última edición" muestra la foto chiquita.

## Resumen (v1.09)
- Dos modos: **Todas las reuniones** (por defecto, `general()`) cuenta la historia de cada tema con frases y los agrupa en Atrasado, Trabado, Quedó pendiente y no se volvió a hablar, En marcha, Sin empezar y sin fecha, Cerrado y Próximos 7 días; **Solo esta reunión** es el listado de siempre para Teams (`armar()`). "Copiar resumen" copia el que se ve. Se escribe con reglas fijas, sin IA ni servicios externos.
- Un tema = la tarea y sus copias en reuniones siguientes: `nueva()` copia las no terminadas con `de` = id de la anterior; si alguien la volvió a escribir a mano, se une por el nombre.
- `hist` en cada tarea (`anotar()`): `{t: día, k: pieza ('' = la tarea), c: 'estado'|'limite', de, a}`. La copia se lleva la historia. Las piezas llevan un id `k` desde su primera edición. Lo cambiado antes de la v1.09 no tiene fecha: por eso dice "ya está lista" sin el día.
- El contador de Reuniones del menú y del Inicio (`plataforma.js`) saltea las tareas que ya pasaron a una reunión siguiente.

## Banco de ideas: ideas y proyectos a futuro (v2.04)
- Bloque `#ideas` del Tablero, entre «Lo que viene» y «Completadas». Sin fecha, el mismo en todas las reuniones. Cada uno: tipo (idea o proyecto), título, detalle, quién lo propuso, me gusta, comentarios, Editar (con Borrar) y «Pasar a tarea».
- Se guardan en la misma colección `reunion` y con la misma forma `{json, u}` (**sin regla nueva**): el JSON lleva `tipo: 'idea'|'proyecto'`, `titulo`, `detalle`, `creado`, `creadoPor`, `creadoAv`, `creadoCol`, `votos: [{i, n}]` y `coms`. **Nunca `nombre`**: por eso el Inicio y los avisos (`plataforma.js`) no las cuentan como tareas.
- Viven en el mismo mapa `tareas` y se guardan con el mismo `subir()`/`fundir()`. `esIdea(d)` las separa: `reu()` les da `''` y `reuniones()` las saltea, así no entran en Tablero, Resumen, Teams, .csv ni en la reunión siguiente.
- «Pasar a tarea» crea una tarea en «Lo que viene» de la reunión abierta, con `idea` = id de la idea, el detalle en `comentarios` y los comentarios. La idea no se borra: se esconde mientras exista alguna tarea con ese `idea`; si se borra la tarea, vuelve al Banco de ideas.

## Tarea abierta: línea de tiempo (v2.02)
- Piezas en tarjetas con el estado a mano; «Editar datos» (o tocar el nombre de una pieza) muestra todos los campos (`editando`). Próximos pasos para tildar. **Actividad** mezcla comentarios y cambios (Todo / Solo comentarios; más de 12 entradas se acortan). Clases `t3-*`.
- Todo va dentro del `json` de siempre (sin regla nueva): `coms: [{i, n, av, col, t, x}]` (id, nombre, foto, color, ISO, texto), `pasos: [{i, t, q, f, ok}]` (texto, quién, fecha, hecho), y en `hist` se suman `n` (quién) y `h` (hora). El texto único de antes (`comentarios`) sigue ahí como «Notas anteriores», editable.
- «N nuevos»: `reunion.vistos` en el navegador (fecha del último comentario visto por tarea; la llave vacía es desde cuándo se cuenta). Lo que se está escribiendo queda en `reunion.borrador`.
- Resumen, Teams y .csv suman los pasos pendientes y los comentarios (`notas()`).

## Tarea completada (v2.03)
- La tarea queda «Completada» sola cuando todas sus piezas están en «Lista», y vuelve atrás si se reabre una o se suma otra sin terminar. No se guarda nada: lo calcula `info(d).lista` a partir de las piezas (sin campo ni regla nueva). Sin piezas no se completa, y una pieza recién sumada y en blanco no cuenta (`enBlanco()`).
- En el Tablero sale de «En curso» o «Lo que viene» y pasa al bloque «Completadas» (`#completadas`, al final; sin completadas no aparece). Lo decide `lugar(d)`; `etapa` no cambia, así que al reabrirla vuelve a su bloque.
- Se ve en la fila (`.v2-comp`), en la columna Bloque del .csv, en Teams («Completadas», sea de En curso o de Lo que viene) y en el Inicio, que ya no las cuenta ni las lista en curso. `plataforma.js` repite la misma cuenta: si cambia una, cambiar la otra.

## Guardado (v2.02): no pierde cambios
- `cambiar()` → `ensuciar()` anota la tarea en `pend` y en `reunion.pend.<id>` (`{base, d, borrar, rev, env}`; `base` = cómo estaba en la nube al empezar a editar) → `subir()`: lee la tarea, combina con `fundir(base, mío, nube)` campo por campo y pieza por pieza, y escribe con `currentDocument.updateTime`: si otra persona escribió en el medio, la nube lo rechaza y se repite. **No volver a escribir la tarea entera sin pasar por `subir()`.**
- Si los dos cambiaron el mismo dato queda lo propio y se pregunta (`choques`). Si falla, se reintenta solo (5 a 60 s, al volver la conexión y al volver a la pestaña) y se ve «Sin subir». Borrar también queda pendiente.
- Una lectura empezada antes de la última edición se descarta (`toque`). Las piezas viejas sin `k` reciben `v0`, `v1`… (`norm`), igual en todas las compus.

## Ícono
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`: dos globos de diálogo blancos sobre el cuadrado rojo, de la misma familia que los íconos de Carteleras y Plantillas. Se enlazan en el `<head>`.

## Datos
- Firestore del proyecto `plantillasform` (el mismo de Plantillas), colección `reunion`, por REST con la API key pública.
- Cada doc: `{ json: string (la tarea entera en JSON), u: string (fecha ISO de la última edición) }`.
- Regla publicada en Firebase (la publica el usuario a mano):
  ```
  match /reunion/{id} {
    allow read, delete: if true;
    allow create, update: if request.resource.data.keys().hasOnly(['json', 'u'])
      && request.resource.data.json is string
      && request.resource.data.json.size() < 200000
      && request.resource.data.u is string;
  }
  ```
- Copia local en `localStorage` (`reunion.tareas`); trae todo al abrir, cada 60 s y al volver a la pestaña; las tareas abiertas, de a una, cada 15 s (`refrescar`).

## Apps hermanas (comparten el menú común y el usuario, no los datos)
- Carteleras: https://ci-coto.github.io/carteleras/ (repo CI-COTO/carteleras)
- Plantillas: https://ci-coto.github.io/plantillas/ (repo CI-COTO/plantillas)
- Acá están en el menú lateral. Las otras dos tienen su enlace "Reuniones".

## Cómo probar
- `python3 -m http.server` en la carpeta y abrir `index.html`.
