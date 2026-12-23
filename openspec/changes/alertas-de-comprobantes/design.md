# Diseño: alertas-de-comprobantes

## Context

El lector (`cola.py`) escribe directo en la base con el rol `scandalo_ocr`, que solo alcanza cuatro tablas (V8). `OCR_PENDIENTE` y `COMPROBANTE` ya están en las restricciones de `ALERTAS` (V1). El índice de V13 impide dos alertas abiertas por comprobante.

## Goals / Non-Goals

**Goals:** que no haya lectura terminada sin aviso ni aviso sin lectura.
**Non-Goals:** configuración, correo y la carta importada.

## Decisions

- **La crea el lector, en la transacción de `guardar` y de `_terminar`** (CU-09, paso 7). Descartado: un disparador en la base (esconde la regla y los textos) y que el backend consulte cada tanto (Render se duerme).
- **`insert … on conflict do update`** sobre `alertas_abierta_idx`: si se relee, queda una sola alerta.
- **V14:** `grant select, insert, update on public.alertas to scandalo_ocr`, solo si el rol existe, como V8. Sin `delete`.
- **Tarea trabada:** `tomar` cierra con error la que se cortó en el último intento, y también avisa.
- **Severidad:** `INFO` si se leyó; `WARNING` si quedó `CON_ERROR` o si es una factura sin total. Un remito sin total es normal.
- **Textos:** título «Factura {número} lista para revisar» o «Factura lista para revisar» sin número; mensaje «{proveedor}. {n} ítems leídos, {m} dudosos.», sin la parte que falte. Con error: «No pudimos leer un comprobante» o «No parece una factura ni un remito», y «Cargalo a mano o subí una foto más nítida.» El título se corta a 120 caracteres. Se guarda como texto: nada de lo leído se interpreta.
- **Cierre:** `id` publica `ComprobanteResuelto(negocioId, comprobanteId)` al confirmar y al guardar uno que estaba con error; `ComprobanteEliminado` al descartar. `GeneradorAlertas` escucha en la misma transacción: el primero la resuelve y el segundo borra sus alertas, como con insumos y platos.
- **Web:** `/facturas/:id/revisar` sirve para los dos casos. Una alerta resuelta lleva a `/facturas/:id`. Facturas ya consulta cada 5 s mientras hay lecturas: cuando una termina, pide el contador.
- **Rama del lector:** `iter-5-alertas` desde `main`; no se mezcla con `deps-torch-2.13`.

## Risks / Trade-offs

- [El lector nuevo sin V14 no puede guardar] → Se publica después de comprobar V14 en la base publicada; hay una prueba con el rol real.
- [Más avisos con cargas grandes] → Son de severidad baja, quedan al final y se resuelven al revisar.
- [Lo que ya estaba por revisar al publicar no tiene aviso] → Sigue visible en Facturas.
