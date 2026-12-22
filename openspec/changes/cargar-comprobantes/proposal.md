# Propuesta: cargar-comprobantes

## Why

La carga de facturas y remitos es la entrada de todo el sistema: de ahí salen los precios de los insumos. Es el primer cambio de la iteración 3 (Ingesta de documentos) y deja los archivos guardados y en cola para que el siguiente los lea. Cubre CU-08, ID-1, la parte de consulta de ID-5 y CP-03.

## What Changes

- Pantalla **Facturas** (Figma 05 y 06, Manual 6.1 y 6.2), en lugar de la página provisoria.
- **Subir comprobantes:** foto desde el celular o archivos JPG, PNG o PDF de hasta 10 MB, hasta 10 por vez, como factura o remito y con proveedor opcional.
- Cada archivo queda guardado en el bucket privado, con su comprobante «En proceso» y su tarea de lectura pendiente.
- **Lista de comprobantes** con proveedor, CUIT, fecha, total, estado y origen; pestañas por estado, buscador por número o proveedor y «Ver original».

**Puntos a confirmar (la especificación no los fija o se contradice):**
1. **Botón «Subir».** CU-08 lo pide y Figma no lo dibuja: después de sacar la foto o elegir los archivos se ven en una lista, se puede quitar alguno, y recién ahí se suben.
2. **Se suben todos o ninguno.** Si algo falla en el medio no queda nada a medias, y los archivos siguen elegidos para reintentar.
3. **Nombres de los estados: los del Manual** (En proceso, Por revisar, Confirmado, Con error, Anulado), no los de Figma (Procesado, Pendiente). Las pestañas usan los mismos nombres.
4. **«Menú» no aparece todavía:** entra con la importación de la carta, en la iteración 4.
5. **«Gasto por categoría» y «Filtros»** (fecha y proveedor) entran en el último cambio de esta iteración, cuando ya haya facturas confirmadas.
6. **En el celular,** debajo de la carga va la misma lista, con el título «Últimas cargas».
7. **Hasta el cambio siguiente nadie lee los archivos:** quedan «En proceso». Por eso no se publica hasta terminar la iteración.
8. **Textos nuevos:** «Podés subir hasta 10 archivos por vez.» y «No pudimos subir los archivos. Revisá tu conexión y volvé a intentar.»

**Queda afuera:** leer el archivo (cambio 2), revisar, confirmar y descartar (cambio 3), carga a mano (cambio 4), detalle, filtros, gasto y anulación (cambio 5).

## Capabilities

### New Capabilities
- `ingesta/carga`: subida de facturas y remitos, y lista de comprobantes con su archivo original.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** módulo `id`; cliente de Supabase Storage con la clave secreta que ya usa la baja de cuentas. Sin migración.
- **web:** pantalla Facturas; el Cocinero no la ve.
- **Supabase:** bucket `comprobantes`, ya creado. El plan gratuito incluye 1 GB, unas 300 fotos de 3 MB.
- **Pruebas:** JUnit (con un Storage simulado y PostgreSQL en contenedor), Vitest y Playwright.
