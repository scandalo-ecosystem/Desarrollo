# Propuesta: consultar-y-anular

## Why

Un comprobante confirmado hoy no se puede volver a abrir, y si se confirmó con un error no hay forma de deshacerlo. Este cambio cierra la iteración 3. Cubre CU-12, ID-5 (filtros, detalle, gasto del mes y anulación), RNF-12 y CP-06.

## What Changes

- **Detalle** de un comprobante confirmado o anulado: datos, ítems con su insumo, qué precios cambió, quién lo confirmó y cuándo, y el archivo original si tiene. Se abre con el ojo de la lista.
- **Anular,** en el menú de tres puntos del detalle (Manual 6.5). Antes de confirmar se ve a qué precio vuelve cada insumo. El comprobante no se borra: queda «Anulado».
- **Filtros** por fecha y proveedor, junto a las pestañas y el buscador que ya existen.
- **Gasto del mes por categoría,** al lado de la carga, en la computadora (Figma 06).

**Puntos a confirmar (la especificación no los fija o deja un hueco):**
1. **Si el precio cambió después, no se toca.** Si a la harina le siguió otra factura o un ajuste manual, queda ese precio, que es más nuevo. Solo vuelve atrás el insumo cuyo precio actual salió del comprobante anulado. Si no tenía un precio anterior, queda sin precio.
2. **Anular es definitivo.** Para corregirlo se carga de nuevo: el sistema ya no lo toma como repetido.
3. **Quién anuló y cuándo.** El diccionario de datos no lo prevé. Propongo guardarlo en dos columnas, como se hace con quién confirmó.
4. **Gasto del mes:** suma los ítems de las facturas confirmadas, según la fecha de la factura. No cuenta los remitos, los ítems que quedaron afuera ni los impuestos que no están en los ítems, así que puede ser menor que la suma de los totales. Muestra las tres categorías con más gasto y junta el resto en «Otros», como en Figma.
5. **Filtro por fecha:** usa la fecha del comprobante. Los que todavía no la tienen no aparecen mientras el filtro está puesto.

**Queda afuera:** revertir el stock (iteración 6) y recalcular platos y alertas (iteraciones 4 y 5), que completan CP-06.1; editar un comprobante confirmado; reportes y exportación (iteración 7).

## Capabilities

### New Capabilities
- `ingesta/consulta`: filtros, detalle, gasto del mes y anulación de comprobantes.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** `GET /comprobantes/{id}/detalle`, `POST /comprobantes/{id}/anular`, `GET /comprobantes/gasto` y filtros en la lista. `ServicioCostos` aprende a volver al precio anterior. Migración V10.
- **web:** página `/facturas/:id`, filtros y panel de gasto en Facturas.
- **ocr:** solo se actualiza la copia del esquema para sus pruebas.
- **Servicios:** nada nuevo. Con este cambio la iteración queda lista para publicar.
