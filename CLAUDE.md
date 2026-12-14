# Reunión Diseño & Contenidos — Somos Coto

Página estática (un solo `index.html`, sin build) publicada en GitHub Pages: https://ci-coto.github.io/reuniones/

## Cómo trabajar acá
- Idioma: español rioplatense (voseo) en la interfaz y en las respuestas. Trato amable y sofisticado.
- Cambios chicos y precisos; probar en el navegador antes de dar algo por terminado.
- El repo es público (Pages): todo lo que se suba es visible. **No poner tareas reales en el archivo** (`SEMILLA` queda vacía): los datos viven en la nube.
- **Versión visible**: abajo a la derecha (`#app-version`, al final de `index.html`). En cada cambio que se mergea, subir el número en 0.01 y poner la fecha (ej.: `v1.01 · 15/12/26`) y avisarle al usuario el número nuevo.

## Diseño (v1.01)
- Sin esquinas redondeadas en ningún lado (regla global `border-radius:0!important`).
- Comentarios: `textarea.auto` crece solo (`field-sizing:content` y, si el navegador no lo soporta, `crecer()` en JS).
- Encabezado: título y Bajar .csv; la fecha de la reunión va en su propia línea debajo. Debajo, la barra de reuniones (cada reunión tiene sus propias tareas).
- Cada tarea es una fila de una línea (fecha, nombre, quién aprueba, piezas con equipo y estado, cantidad de piezas) que se abre para editar (`abiertas`, solo en memoria). Franja roja a la izquierda si vence en 3 días o menos.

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
- Copia local en `localStorage` (`reunion.tareas`); trae de la nube al abrir, cada 20 s y al volver a la pestaña.

## Apps hermanas (solo enlaces, no comparten datos ni usuario)
- Carteleras: https://ci-coto.github.io/carteleras/ (repo CI-COTO/carteleras)
- Plantillas: https://ci-coto.github.io/plantillas/ (repo CI-COTO/plantillas)
- Acá están arriba a la derecha del encabezado rojo (`.apps`). Las otras dos tienen su enlace "Reuniones".

## Cómo probar
- `python3 -m http.server` en la carpeta y abrir `index.html`.
