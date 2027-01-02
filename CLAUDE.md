# Reuniones y Seguimiento (Diseño & Contenidos, Somos Coto)

Página estática (un solo `index.html`, sin build) publicada en GitHub Pages: https://ci-coto.github.io/reuniones/

## Cómo trabajar acá
- Idioma: español rioplatense (voseo) en la interfaz y en las respuestas. Trato amable y sofisticado.
- **Ningún texto visible dice «tema» ni «tópico»** (pedido de Jony): el botón es «+ Agregar» y el campo, «Nombre». En el código sí se usa `tema`.
- Cambios chicos y precisos; probar en el navegador antes de dar algo por terminado.
- El repo es público (Pages): todo lo que se suba es visible. **No poner datos reales en el archivo**: viven en la nube.
- **Versión visible**: abajo a la izquierda (`#app-version`, al final de `index.html`). Solo el número, sin fecha. En cada cambio que se mergea, subir 0.01 y avisarle al usuario el número nuevo.
- **Fuentes propias**: salen de `/fuentes/fuentes.css` (repo `CI-COTO/ci-coto.github.io`), no de Google Fonts: hay computadoras que bloquean gstatic.com.

## Pantallas (v3.00)
- **Tablero** (`tablero()`): reuniones por mes; el vigente arriba y los que pasaron, plegados. Eliminar una reunión no borra nada de lo que se sigue.
- **Una reunión** (`reunion()`): En curso, Lo que viene, Ideas y Completado; la franja de lo que se completó desde la reunión anterior; el resumen en un párrafo. La de hoy y las que vienen se editan; las que pasaron se ven como quedaron. Con el lápiz se le cambia la fecha.
- **Seguimiento** (`seguimiento()`): lo mismo, al día, entre reunión y reunión. Tiene botón propio en el menú. Las piezas arrancan plegadas.
- **Historial** (`historial()`): Todo junto (más Carteleras, solo lectura) y Por reunión. Solo nombres y piezas, nunca tareas.
- Cualquiera edita y cualquiera borra (con confirmación). En **Notas** queda quién hizo cada cambio (`log()`); lo que una persona repite en el día queda en un renglón.
- El valor (`VAL`; «Somos Coto» primero y así escrito) se ve solo abajo, al lado de Notas.
- No volver a poner: «Aprueba», próximos pasos, la etiqueta VENCIDA ni el cartel de quién edita.
- Direcciones: `/reuniones/` (Tablero), `#seguimiento`, `#historial`, `#reunion-AAAA-MM-DD`, `#nueva` (abre el alta en Seguimiento; lo usa el Inicio).

## Cómo está armado el código
- `pintar()` rehace `#v3` y `#capas` (las ventanas) desde `S` (dónde se está) y `U` (formularios abiertos). Lo que se está escribiendo y el cursor vuelven solos a su lugar: **cada campo lleva un `data-k` único**.
- Clics `data-a="acción:id"` → `AC`; cambios `data-c` → `CA`; formularios `data-s` → `EN`.
- Las fechas escritas con teclado se guardan al salir del campo; las del calendario, enseguida.
- Lo que llega de otra persona redibuja con `pintarLejos()`, que espera si se está escribiendo una fecha o apretando un botón.
- Los estilos cuelgan de `:is(#v3,#capas)` para no mezclarse con el menú común. El ancho se mira con `@container v3`: 760px o menos es celular.

## Datos
- Firestore del proyecto `plantillasform`, colección `reunion`, por REST. Cada documento es `{ json: string, u: fecha ISO }`.
  - `v3-t-*`: `{v:3,tipo:'tema',n,etapa:'curso'|'viene',cur,val,d,creado,creadoPor, ps:[{k,n,mail,d}], ts:[{k,p,n,eq,lim,envio,h}], coms:[{i,n,av,col,t,x}], log:[{k,d,q,de,t,x}]}`. `ps` son las piezas y `ts` las tareas (`p` = la pieza). `h` es la historia: `[[día, estado 0 a 4]]`.
  - `v3-i-*`: ideas y proyectos (`titulo`, `detalle`, `votos`, `coms`). «Pasar a Lo que viene» crea un `v3-t-*` con `idea` = su id; la idea se esconde mientras ese exista.
  - `v3-r-FECHA`: una reunión. Cuando pasó lleva `res`, su resumen (`resumir()`), para dibujar el Tablero y el Historial sin leer la copia entera.
  - `v3f-FECHA`: la copia de cómo quedó todo ese día. La escribe una sola vez el primero que abre la página después de esa fecha, antes de cualquier cambio (`congelar()`). Queda fuera del rango `v3-`, así no se lee cada minuto.
  - **Los documentos sin `v3` son de la versión anterior (hasta v2.04)**: no se leen, no se tocan y quedan como respaldo.
- Las reuniones no tienen copias de las tareas: todo se calcula «a tal fecha» con `h` (`est`, `finP`, `finT`, `lugar`, `temasDe`, `entre`).
- Lo completo no se guarda: sale de las tareas (`finT()`). `plataforma.js` repite la cuenta para el Inicio y el número del menú: si cambia una, cambiar la otra.
- Regla publicada en Firebase (la publica el usuario a mano; la v3 no la cambió):
  ```
  match /reunion/{id} {
    allow read, delete: if true;
    allow create, update: if request.resource.data.keys().hasOnly(['json', 'u'])
      && request.resource.data.json is string
      && request.resource.data.json.size() < 200000
      && request.resource.data.u is string;
  }
  ```

## Guardado: no pierde cambios
- `cambiar()`, `crear()` y `sacar()` → `ensuciar()` anota en `pend` y en el navegador (`reunion.v3p.<id>`) → `subir()`: lee, combina con `fundir(base, mío, nube)` campo por campo y escribe con `currentDocument.updateTime`; si otra persona escribió en el medio, la nube lo rechaza y se repite. **No escribir nunca un documento sin pasar por `subir()`.**
- Si los dos cambiaron el mismo dato queda lo propio y el aviso ofrece dejar lo de la otra persona. Si falla, reintenta solo y avisa cuántos cambios faltan subir.
- Deshacer (`foto()` … `deshacer()`) revierte solo lo propio, aunque en el medio haya llegado algo de otra persona.
- Trae todo al abrir, cada 60 s y al volver a la pestaña; lo que está abierto, cada 15 s.

## Menú común de la plataforma
- `/plataforma.css` y `/plataforma.js` viven en `CI-COTO/ci-coto.github.io`: menú, campanita, nombre, foto y color. Acá se monta con `app:'reu'`, `activo()` (Reuniones o Seguimiento) e `ir()` (cambia de pantalla sin recargar). Las secciones Tablero e Historial se espejan de los botones `.side [data-sub]`.
- El menú `.side` y el ingreso `#login` propios se ven solo si no cargó `plataforma.js`.
- `avatares/` la usan todas las páginas: no borrarla.

## Apps hermanas
- Carteleras (`CI-COTO/carteleras`) y Plantillas (`CI-COTO/plantillas`): comparten el menú y el usuario. El Historial lee `comunicaciones` de Carteleras (proyecto `calendario-cartelera`), sin escribir.

## Cómo probar
- Armar una carpeta con `ci-coto.github.io` en la raíz y este repo en `reuniones/`, servirla con `python3 -m http.server` y abrir `/reuniones/`. Ojo: así lee y escribe los datos reales; para probar cambios, interceptar `firestore.googleapis.com`.
