# Propuesta: alertas-de-comprobantes

## Why

Hoy hay que volver a Facturas para saber si terminó la lectura. El Manual (5 y 10.1) promete un aviso. Iteración 5, cambio 2 de 4. Cubre CU-09 (paso 7), CU-26 y AN-1 (comprobante por revisar).

## What Changes

- **Factura lista (Baja):** cuando termina la lectura, aparece «Factura MM-002154 lista para revisar», con el proveedor y cuántos ítems se leyeron.
- **Factura con error (Media):** si no se pudo leer después de 3 intentos, o el archivo no es una factura ni un remito.
- **Botón «Revisar»** (o «Cargar a mano», si hubo error), que abre el comprobante.
- **Filtro nuevo** «Facturas y remitos» en la bandeja.
- **Quién las ve:** Dueño y Encargado. Están siempre activas (AN-4).

**Puntos a confirmar (la especificación no los fija):**
1. **Un aviso por comprobante.** Si se suben 10 facturas, llegan 10 avisos, cada uno con su botón.
2. **Se resuelven solos** al confirmar o descartar el comprobante, y el de error también al empezar a cargarlo a mano.
3. **Factura leída sin total: Media, no Baja.** Es lo que muestra Figma 13 («No se pudo leer el total: revisala antes de confirmar»), aunque la lectura no haya fallado.
4. **El lector recibe permiso para crear avisos.** Su usuario de la base podrá leer, crear y actualizar la tabla de alertas, y nada más que eso. Hoy no puede tocarla.

**Diferencia con Figma:** no dice cuántos ítems faltan vincular, porque los insumos se sugieren recién al abrir la revisión. Dice cuántos quedaron dudosos.

**Queda afuera:** avisos de la carta importada (el Menú ya muestra cómo va), configuración (cambio 3) y correo (cambio 4).

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities
- `alertas/generacion`: alerta de comprobante por revisar o con error.
- `alertas/bandeja`: acceso directo a la revisión y filtro del tipo.

## Impact

- **ocr:** crea el aviso al guardar la lectura.
- **backend:** migración V14 (permiso del lector) y cierre del aviso al confirmar, descartar o cargar a mano.
- **web:** tipo nuevo en la bandeja; el contador se actualiza al terminar una lectura.
- **Publicación:** primero el backend y después el lector. Al revés, el lector no podría guardar ninguna factura.
