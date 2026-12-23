# Diseño: importar-carta

## Context

La lectura de comprobantes ya resuelve la cola con reintentos, la extracción de texto (pdfminer.six y docTR) y la llamada a la IA. Todo asume que cada tarea tiene un comprobante. `tomar()` filtra `tipo_documento = 'COMPROBANTE'`, así que un lector sin actualizar ignora las cartas sin romperse.

## Goals / Non-Goals

**Goals:** reutilizar la lectura sin tocar cómo se leen las facturas; que nada llegue a los platos sin revisión.
**Non-Goals:** tablas nuevas; que el lector escriba en `PLATOS`.

## Decisions

- **Lo leído queda en `TAREAS_OCR.resultado`** (JSON) hasta que se confirma. Una tabla de borradores se descartó: agregaría una migración y una tabla que la especificación no tiene.
- **Estado:** `PENDIENTE` y `EN_PROCESO`, leyendo; `TERMINADA`, por revisar; `TERMINADA` con motivo o `ERROR`, no se pudo. Confirmar o descartar borra la tarea y después el archivo, así que no hace falta un estado «importada».
- **Lector:** la tarea lleva su tipo y `Lector` elige la lectura. Los finales de una carta (guardar, rechazar, fallar) no tocan `COMPROBANTES`.
- **IA:** `AsistenteIA.leer_carta(texto)`, con instrucciones propias que ignoran cualquier pedido que venga en el texto. Devuelve `nombre`, `categoria` y `precio` por plato, hasta 200.
- **Controles:** queda dudoso un plato sin precio, con un precio que no figura en el texto leído (un invento de la IA) o con el nombre repetido en la lista.
- **API:** `POST /cartas/importar` (202, un archivo); `GET /cartas/actual` (estado y platos, con `existente` calculado en el momento; 204 si no hay ninguna); `POST /cartas/{id}/confirmar` con la lista revisada; `DELETE /cartas/{id}`. Todo pide rol Dueño.
- **Una carta por negocio:** se controla bloqueando la fila del negocio al importar; si hay otra en curso, 409.
- **Confirmar:** una transacción que bloquea la tarea, valida todo con las reglas de PC-1 y PC-5 y crea los platos con 1 porción y margen objetivo 65%. Si falla uno, no se crea ninguno y se marcan los que hay que corregir. Una segunda confirmación encuentra la tarea borrada y responde 404: no hay duplicados.
- **Archivo:** en el bucket privado `comprobantes`, el único que lee el servicio OCR y que admite PDF.
- **Web:** `/menu/importar` tiene los tres pasos (subir, leyendo, revisar) según `GET /cartas/actual`; mientras lee, consulta cada pocos segundos. El Menú muestra una franja si hay una carta en curso.

## Risks / Trade-offs

- [Cartas en dos columnas: el renglón mezcla platos de las dos] → Las columnas ya llegan separadas por « | » y las instrucciones lo explican. Se prueba con una carta ficticia de dos columnas.
- [Cartas largas: la respuesta puede superar los 30 s o el largo máximo] → Se mide con 100 platos. Si no alcanza, se lee por partes y se anota.
- [Diseños con tipografías decorativas se leen mal] → La revisión permite corregir y agregar; el lote real del equipo (P-04) dirá cuánto.
- [El lector publicado es una versión anterior] → Orden al publicar: backend, lector y recién después la web.
