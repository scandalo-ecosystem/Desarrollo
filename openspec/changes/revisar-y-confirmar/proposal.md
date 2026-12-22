# Propuesta: revisar-y-confirmar

## Why

Los comprobantes ya se leen solos, pero sus datos no sirven hasta que alguien los controla. Este cambio agrega la pantalla para revisarlos, corregirlos y confirmarlos, y recién ahí actualiza los precios de los insumos. Es el tercero de la iteración 3. Cubre CU-10, ID-3, IN-2 (por factura), IN-7, PP-1, PP-2 y CP-05.

## What Changes

- **Pantalla «Revisar»** (Figma 07): la imagen al lado de los datos leídos, con lo dudoso resaltado. Todo se puede corregir.
- **Ítems vinculados a insumos,** con sugerencia por compras anteriores al mismo proveedor y por nombre. Se puede crear un insumo o un proveedor nuevo sin salir.
- **Aviso previo:** qué precios cambian, de cuánto a cuánto.
- **Confirmar,** en una sola operación: comprobante, historial de precios, costo de los insumos e insumos del proveedor.
- **Guardar borrador** y **Descartar** (este último ya existe).

**Puntos a confirmar (la especificación no los fija o deja un hueco):**
1. **Un remito no cambia precios,** aunque los traiga. ID-3 guarda el historial «solo facturas» e IN-2 habla de facturas.
2. **Remito sin total.** La base exige un total para confirmar y casi ningún remito lo tiene. Propongo que sea obligatorio solo en las facturas.
3. **Ítem «afuera».** Agrego una marca en `COMPROBANTE_ITEMS`, que no está en el diccionario de datos. Así el ítem sigue sumando para controlar el total, y se puede volver a incluir.
4. **Factura vieja cargada tarde.** Vale el precio de la última factura **confirmada**, como dice IN-2, aunque su fecha sea anterior. Si hay una posterior ya confirmada para ese insumo, el recuadro lo avisa.
5. **El mismo insumo dos veces en una factura:** se toma el precio promedio según la cantidad.
6. **Insumo o proveedor nuevo:** se crea al guardarlo en su ventana, no al confirmar. El insumo nace sin precio.

**Queda afuera:** recálculo de platos (iteración 4), alertas (iteración 5) y entrada de stock (iteración 6), que completan CP-05.1; carga a mano (cambio 4), detalle de confirmados y anulación (cambio 5). Para la iteración 6 queda por decidir cómo no sumar dos veces el stock si llegan el remito y su factura.

## Capabilities

### New Capabilities
- `ingesta/revision`: revisión, vinculación y confirmación de comprobantes.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** `GET` y `PUT /comprobantes/{id}`, `POST /comprobantes/{id}/confirmar`; `ServicioCostos` registra precios con su factura. Migración V9.
- **web:** página `/facturas/:id/revisar`; reutiliza las ventanas de insumo y proveedor.
- **ocr:** solo se actualiza la copia del esquema para sus pruebas.
- **Servicios:** nada nuevo.
