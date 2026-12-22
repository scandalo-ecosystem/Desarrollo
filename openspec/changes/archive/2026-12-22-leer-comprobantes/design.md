# Diseño: leer-comprobantes

## Context

La cola `TAREAS_OCR` ya recibe una fila por archivo. Patrones en Diseño 2.3, componentes en Arquitectura 3.3 y tablas en 07b. En desarrollo el servicio corre en la PC con Docker y 2 GB (decisión del 2026-12-21); el de Render sigue solo con `/estado`.

## Goals / Non-Goals

**Goals:** que ninguna tarea se pierda, se lea dos veces ni quede trabada; que lo dudoso se note.
**Non-Goals:** sugerir insumos, crear proveedores y guardar alertas.

## Decisions

- **Tomar una tarea:** `UPDATE … WHERE id = (SELECT … FOR UPDATE SKIP LOCKED LIMIT 1)`, suma un intento y confirma enseguida; la lectura corre fuera de la transacción. Solo toma `COMPROBANTE`, la más antigua primero, y mira la cola cada 3 segundos.
- **Reintentos:** los errores pasajeros (red, IA caída, respuesta mal formada, texto ilegible) devuelven la tarea a `PENDIENTE` con 30 y 60 segundos de espera, medidos desde `updated_at`. Al tercero: tarea en `ERROR` y comprobante en `CON_ERROR`.
- **Tarea trabada:** si lleva más de 5 minutos `EN_PROCESO` (se cortó la luz, se reinició el servicio), vuelve a la cola, o pasa a `ERROR` si ya gastó los 3 intentos.
- **No es factura ni remito:** no se reintenta. Tarea `TERMINADA`, comprobante `CON_ERROR` y motivo «No parece una factura ni un remito».
- **Elegir extractor:** PDF con al menos 50 letras o números por página → `ExtractorPdf`; si no, las páginas se pasan a imagen → `ExtractorImagen`. Hasta 5 páginas. docTR con un hilo, foto enderezada según sus metadatos y achicada a 2000 px, texto armado por renglones (medición del 2026-12-21).
- **`AsistenteIA`:** `DeepSeekAdapter` (JSON, temperatura 0, 30 s de espera, texto de hasta 12.000 caracteres) y `AsistenteSimulado` (respuestas guardadas para las muestras). Se elige por variable; sin clave y sin el simulado, el servicio no toma tareas y lo dice en el log.
- **El comprobante es un dato, no una orden:** el texto viaja separado de las instrucciones y la respuesta se valida contra un esquema cerrado. La IA no tiene herramientas ni acceso a la base.
- **Controles (monitor):** cantidad × precio contra subtotal; suma de ítems + impuestos contra total (tolerancia de $1); dígito del CUIT; fecha ni futura ni de más de un año; largos de las columnas. Montos con `Decimal`. Si falta el precio unitario, sale de subtotal ÷ cantidad.
- **Dudas:** las de un ítem van en `comprobante_items.dudoso`; las del encabezado, en `tareas_ocr.resultado`, junto con proveedor y CUIT leídos e impuestos. No hacen falta columnas nuevas.
- **Proveedor:** si el usuario lo eligió, se respeta, y un CUIT distinto queda como duda. Si no, se busca por CUIT entre los activos del negocio. Si no existe, se ofrece crearlo en el cambio 3.
- **Tipo:** si la IA lee remito y se cargó como factura, o al revés, vale lo leído y queda como duda.
- **Escribir:** resultado, ítems, comprobante y tarea en una transacción, y solo si el intento sigue siendo el suyo; así un proceso demorado no pisa a otro.
- **Permisos:** rol `scandalo_ocr`, que lee proveedores y escribe solo tareas, comprobantes e ítems. V8 otorga los permisos si el rol existe. En la base local se crea al levantarla; en `scandalo-dev`, al publicar la iteración.
- **Despertar:** al crear tareas, el backend pide `GET {OCR_URL}/estado` sin esperar la respuesta. Sin la variable no hace nada.
- **Descartar:** `DELETE /comprobantes/{id}` borra ítems, comprobante y tarea en una transacción, y después el archivo. Otro estado → 409.
- **Registro:** el log lleva identificadores y tiempos, nunca el texto leído.

## Risks / Trade-offs

- [Diez archivos juntos se leen de a uno: con unos 10 s cada uno, los últimos pasan los 60 s] → RNF-02 se mide con el uso normal, de a uno o dos. Se informa la medición.
- [Precisión real sin medir hasta tener la clave y el lote P-04] → Este cambio mide los tiempos; la precisión (RNF-03) queda para cuando estén.
- [Si la PC está apagada, los comprobantes esperan] → Quedan en la cola y se leen al encenderla. En producción lo resuelve la instancia de Render de 2 GB.
