# Contenido y documentos — contratos MCP

Cómo se crea, edita, consulta y estructura el contenido nativo de Irrumpe: items de calendario,
documentos ricos, media y briefs. Prosa en español; nombres de tools, campos y valores en inglés.

---

## Índice

1. [Modelo](#1-modelo)
2. [Descubrimiento y lectura](#2-descubrimiento-y-lectura)
3. [Crear y editar contenido](#3-crear-y-editar-contenido)
4. [Media de contenido y documentos](#4-media-de-contenido-y-documentos)
5. [Escribir el cuerpo](#5-escribir-el-cuerpo--append_document_blocks)
6. [Versiones de documento](#6-versiones-de-documento)
7. [Briefs e items de dominio](#7-briefs-e-items-de-dominio--create_domain_item)
8. [Hilos sociales](#8-hilos-sociales)
9. [Verificación posterior a escritura](#9-verificación-posterior-a-escritura)

## 1. Modelo

Un **contenido** es un item del calendario de la marca con metadata operativa (título, caption,
plataformas, formatos, agenda, estado) y un **documento nativo editable** (`body_document_id`) cuyo
cuerpo se guarda en Arca-9. La metadata se edita con tools estructuradas y el cuerpo con
las tools de bloques.

Los documentos de cinco tipos (`irrumpe`, `conceptualization`, `strategy`, `audience`, `design_system`) tienen formato: un conjunto de secciones con clave, cada una con su título canónico y su descripción. Se leen con `outline` y se escriben por sección (sección 5).

## 2. Descubrimiento y lectura

| Necesidad | Tool |
|---|---|
| Buscar/filtrar contenidos de la marca | `list_brand_content` (`brand_id`, `query`, `status_code`, `status_phase`, `content_type`, `date_from/date_to`, `content_id`, `body_document_id`) |
| Calendario agendado | `list_content_calendar` (`brand_id`, `start_date`, `end_date`) |
| Metadata + bloques proyectados + versiones recientes de un documento (y `outline`, `section_state` en uno con formato) | `get_document_detail` (`document_id`) |
| Árbol de bloques paginado (y `outline`, `section_state` en uno con formato; con `section_key` solo esa sección) | `get_document_blocks` (`body_document_id`, `section_key`, `parent_block_id`, `limit`, `offset`) |
| Media activa de un documento | `list_document_media_assets` |
| Contenidos eliminados (papelera) | `list_deleted_brand_content` |

## 3. Crear y editar contenido

### `create_content`

Crea el item de calendario junto con su documento nativo. Campos: `brand_id`, `title` (≤240,
obligatorio), `caption` (≤5000), `platforms[]`, `formats[]`, `deadline` (date), agenda
(`schedule_start_date/time`, `schedule_end_date/time`, `schedule_timezone`, default
`America/Santiago`), `media[]` con `{ media_asset_id }`.

### `content_update`

PATCH de metadata: `brand_id` + `content_id` obligatorios; acepta `title`, `caption`, `contexto`
(≤10000), `hashtags_keywords`, `objetivo[]`, `platforms[]`, `formats[]`, `deadline` /
`clear_deadline`, agenda / `clear_schedule`. El backend valida acceso a la marca, rol del actor,
campos editables y semántica del rango de agenda.

### Frontera caption / hashtags

- `caption` es el texto publicable. Los hashtags viven en `hashtags_keywords`, fuera del caption.
- Nunca anexes hashtags al final del caption ni los guardes en `contexto`.
- Metadata (objetivo, plataforma, formato, deadline, estado) va en sus campos nativos, nunca dentro
  del cuerpo del documento.

### Otras operaciones

`content_duplicate`, `content_delete` (papelera; restaurar con `brand_trash_restore`),
`content_media_add` / `content_media_remove` / `content_media_reorder` (adjuntos por
`media_asset_id`).

## 4. Media de contenido y documentos

`content_media_url_import` descarga una URL http(s) del lado del servidor, guarda los bytes en R2 y
devuelve `media_asset_id` + un bloque para el documento. Campos: `brand_id`, `source_url`
obligatorios; `content_id` o `document_id` para asociarla; `usage_context`
(`block` | `content_media` | `draft_content_media`); `client_import_id` para idempotencia. El media
inline o base64 se rechaza: los bytes nunca pasan por el contexto del modelo.

## 5. Escribir el cuerpo — `append_document_blocks`

La tool de autoría del cuerpo nativo. `body_document_id` + `blocks[]` (1–200). `mode: "append"`
(default) agrega al final y colapsa el párrafo semilla de un documento recién creado;
`mode: "replace"` reescribe el cuerpo completo y exige `expected_content_revision` (en un documento con formato, con `section_key` reescribe una sola sección y se protege con `expected_section_hash`).

Bloques hoja: `p`, `h1`–`h6`, `blockquote`, `code_block` (opcional `language`), `ul` / `ol`
(`items[]`), `to_do` (`text`, `checked`), `hr`, `page_break`, `toc`, `equation` (`expression`),
`table` (`rows[][]`, `header: true` para encabezado), `image`, `audio`, `file` y video subido (con el `media_asset_id` del recurso
importado en el documento), `bookmark` (enlace web) y `embed` (YouTube, Vimeo, Loom o Figma), `mention_card` (`ref_kind` + `ref_id` uuid + `ref_title`, enlaza otra
entidad nativa).

Bloques de layout: `callout` (icono emoji opcional + `children`), `toggle` (`title` + `children`),
`column_group` (2–6 `column`, cada una con bloques hoja y callouts).

Formato inline dentro de textos, items de lista, celdas y captions: subset markdown que el server
convierte a marcas nativas — `**bold**`, `*italic*`, `__underline__`, `~~strikethrough~~`,
`` `code` `` y `[label](https://url)`. La estructura de bloques nunca se expresa con markdown: sin
`#` inicial, sin `-`, sin `>` ni tablas pipe. En la superficie publicada no deben quedar marcadores
markdown visibles.

### Corrección puntual — `replace_block_text`

Reemplazo de texto de UN bloque existente: `body_document_id`, `block_id`,
`expected_current_text`, `replacement_text`, guardado por `expected_content_revision` en documentos
libres (en un documento con formato lleva `section_key` y `expected_section_hash`, y omite
`expected_content_revision`; igual para `replace_document_block`). Para campos de dominio usa
primero las tools estructuradas (`content_update`, `task_update`, `project_update`,
`planning_update`, `update_changelog_report`).

### Documentos con formato

Cinco tipos de documento tienen formato por secciones: `irrumpe` (narrativa), `conceptualization`, `strategy`, `audience` y `design_system` (sistema visual). Un documento con formato nace con el título de todas sus secciones ya puesto, y cada sección se escribe por separado, con su `section_key`. Lo que significa cada sección (título canónico, descripción, si es obligatoria y si está llena) llega en `outline`, dentro del resultado de las herramientas; este documento no lo copia.

**Leer.**

- `get_document_blocks` devuelve `outline` y `section_state` en cada página; `get_document_detail` y `fetch` también. Cada entrada de `outline` trae `section_key`, `title`, `description`, `required`, `position`, `present`, `is_filled`, `content_hash` y `content_block_count`. Con `section_key`, `get_document_blocks` devuelve solo el encabezado y el contenido de esa sección, y su entrada en `section`.
- `section_state.state` vale `complete`, `incomplete`, `invalid` o `unformatted`. `unformatted` es un documento libre: nada de esta sección le aplica y se escribe como antes. Si `projection_current` es `false`, la lectura aún se pone al día con una edición reciente: léela otra vez antes de decidir.
- Cuando una marca tiene varios documentos del mismo tipo, el vigente es el que elige una entrega o el único que existe. `list_brand_narratives` lo marca con `is_current` en cada entrada y en `current`. Si no hay uno vigente, no elijas por fecha ni por título: pregunta.

**Escribir, en este orden.**

1. Lista las entradas de la marca de ese tipo: `list_brand_narratives` con `kinds=["<tipo>"]` y `limit: 50` (para `audience`, `list_brand_audiences`). Si ya existe alguna, no escribas nada: detente y muestra la lista al miembro (`body_document_id`, título, `section_state.state`, secciones llenas sobre secciones totales, vigente) con las opciones `new` (crear otro documento junto a los existentes), `fill:<body_document_id>` (completar solo las secciones vacías de un documento con formato) o cancelar. Un documento libre no admite `fill`. Si el miembro ya dijo qué hacer con la entrada existente, usa esa decisión y no preguntes de nuevo.
2. Crea el documento sin cuerpo: `create_domain_item` con `surface`, `title` e `idempotency_key` (y `brand_id` donde la herramienta lo pide); para el sistema visual, `upsert_brand_visual_system` con `brand_id`, `title` e `idempotency_key`. No pases `body_markdown` ni `status_code`: el documento toma el estado inicial de su formato. La clave `idempotency_key` es obligatoria: hazla una sola vez para esta creación (tipo, marca, fecha y seis caracteres al azar) y reutilízala solo para reintentar esa misma creación si perdiste la respuesta; antes de reintentar, vuelve a listar las entradas. El resultado trae `body_document_id`, `outline` y `section_state`; si no trae `outline`, detente: el formato no está activo o la herramienta no está actualizada.
3. Compara las claves de `outline` con las de las secciones que vas a escribir. Si falta alguna en cualquiera de los dos lados, detente e informa ambas listas. Excepción: si tu texto trae `paid_media` o `search_demand` y `outline` no las trae, no se escriben; entrégalas en la respuesta y dilo.
4. Por cada sección, en el orden del formato, llama a `append_document_blocks` con `body_document_id`, `section_key`, `mode:"replace"`, `expected_section_hash` (el `content_hash` de esa sección en `outline`) y `blocks`. La descripción de la herramienta dice que `replace` reescribe el cuerpo entero y pide `expected_content_revision`: con `section_key` reescribe solo esa sección, y `expected_content_revision` no se pasa (se rechaza). Los bloques no repiten el título de la sección ni llevan `hr` entre secciones; un encabezado de nivel 1 o 3 dentro de la sección es válido. Si una sección pasa de 200 bloques, el primer llamado va con `mode:"replace"` y los siguientes con `mode:"append"`, cada uno con el `content_hash` que devolvió el anterior. En `fill`, salta las secciones con `is_filled: true` y las que tienen `present: false`.
5. Después de cada escritura lee `section` en la respuesta (en el MCP viene dentro de `result`): trae el nuevo `content_hash` y `is_filled`. Si la respuesta no trae `section`, vuelve a leer `get_document_blocks` con ese `section_key` y usa su `section`.
6. Al terminar, lee `get_document_blocks` sin `section_key`: cada sección escrita debe tener `is_filled: true` y `section_state.state` debe ser `complete`; si `projection_current` es `false`, lee otra vez. Informa por sección `section_key`, `content_block_count` y `content_hash`, y los identificadores del documento.

Si una herramienta rechaza la escritura, el resultado trae uno de estos códigos cerrados:

| Código | Qué hacer |
|---|---|
| `section_hash_changed` | La sección cambió después de leerla. Léela de nuevo; si el contenido no lo escribiste tú en esta ejecución, no lo sobrescribas e infórmalo. |
| `section_projection_not_current` | El servidor aún se pone al día. Lee el documento una vez y reintenta una vez con los mismos argumentos. |
| `section_missing`, `section_key_duplicated` | Falta el título de esa sección en el cuerpo o aparece dos veces. Una persona debe restaurarlo: no lo recrees ni escribas el título tú. |
| `section_key_unknown` | La clave no es de este documento. Usa una de `valid_keys` o revisa `outline`. |
| `document_not_formatted` | El documento es libre. No uses `section_key`. |
| `section_key_required` | El documento tiene formato: pasa `section_key`. |
| `expected_revision_not_accepted` | Quita `expected_content_revision`: el documento se protege con `expected_section_hash`. |
| `expected_section_hash_required` | Pasa el `content_hash` de la sección. |
| `formatted_surface_body_markdown` | La creación no admite `body_markdown`. Crea el documento sin cuerpo y escribe por sección. |
| `section_heading_locked`, `block_not_in_section` | Corrección de un bloque: el título de la sección no se edita y el bloque debe estar en la sección de `section_key`. |

**Corregir un bloque.** `replace_block_text` y `replace_document_block` llevan `section_key` y `expected_section_hash`, los dos obligatorios; el bloque debe pertenecer a esa sección.

**Prohibido.** `mode:"replace"` sin `section_key`; escribir el título de la sección o del documento dentro del cuerpo; separar secciones con `hr`; pasar `expected_content_revision` junto con `section_key`; crear de nuevo ante la duda; sobrescribir una sección cuyo contenido no escribiste en esta ejecución; completar con `fill` un documento libre; elegir entre varios documentos existentes. Si no tienes `create_domain_item` y `append_document_blocks`, no crees un documento que no puedes llenar: entrega las secciones en la respuesta y dilo.

## 6. Versiones de documento

- `list_document_versions` (`document_id`) — historial visible al usuario.
- `document_version_restore` (`version_id`) — restaura una versión.
- `document_version_milestone` — marca un hito. No existe eliminación de versiones en la superficie
  pública del MCP; si alguien la pide, explicar que esa operación no está disponible por esta vía.

## 7. Briefs e items de dominio — `create_domain_item`

Crea items nativos que llevan documento: `brand_id`, `surface`
(`irrumpe`, `conceptualization`, `strategy`, `planning_item`, `website`, `design_system`, `project`,
`task`, `change_log`, `ad_campaign`, `ad_group`, `ad_segment`, `audience`, `context`, `tagline`,
`homepage`), `title`, `status_code` (default `briefing`), `fields{}`, `relations{}`,
`body_markdown` (≤50000) o autoría posterior con `append_document_blocks`, `idempotency_key`.
El backend valida rol del actor, acceso a la marca, superficie permitida y estado inicial.

Los cinco tipos con formato (`irrumpe`, `conceptualization`, `strategy`, `audience`, `design_system`) se crean sin `body_markdown`, con `idempotency_key` obligatoria, nacen con todas sus secciones y rechazan `body_markdown` (código `formatted_surface_body_markdown`); `upsert_brand_visual_system` sigue la misma regla.

Para reportes finales de Changelog usa `create_changelog_report` en su lugar.

### Planificación — `import_brand_planning`

Importa filas de planificación completas: `brand_id`, `items[]` (1–50, cada fila exige
`macrociclo`, `periodo`, `descripcion` y las doce columnas de mes), `status_code` (default
`pre_revision`), `dry_run`, `idempotency_prefix`. Normaliza alias en español y rechaza campos
desconocidos. Lee el estado previo con `list_brand_planning`; edita filas con `planning_update`.

## 8. Hilos sociales

`create_social_thread` / `create_social_message` crean conversación asociada a la marca;
`list_social_threads` / `list_social_messages` la leen; `mark_social_thread_read` marca lectura.

## 9. Verificación posterior a escritura

1. Vuelve a leer lo escrito (`list_brand_content` con `content_id`, o `get_document_blocks`).
2. Confirma que el caption quedó sin hashtags y la metadata en sus campos.
3. Confirma que el cuerpo renderiza bloques nativos sin marcadores markdown visibles.
4. Reporta al usuario el identificador del recurso y su estado.
5. En un documento con formato, confirma `section_state.state` en `complete`.
