# Propuesta: ventas-del-dia

## Why

El stock ya sube con las compras y baja con las mermas, pero lo que más lo mueve es la cocina: cada plato vendido usa insumos. Sin las ventas, el stock queda siempre más alto que lo real y las alertas llegan tarde. Iteración 6, cambio 5 de 7. Cubre CU-19 e IN-5, y la parte de ventas de PC-1.

## What Changes

Solo en el plan avanzado, para el Dueño y el Encargado:

- **Ventas del día:** una lista con los platos activos para anotar cuántas unidades se vendieron de cada uno.
- Al guardar, se descuenta del stock la cantidad bruta de cada insumo de la receta, por unidad vendida.
- Cada salida queda en los movimientos del insumo, con el plato y el día, y actualiza la alerta de stock bajo.

**Una unidad vendida es una porción.** Si la receta rinde 4 porciones y lleva 2 kg de carne, cada unidad vendida descuenta 0,5 kg.

**Puntos a confirmar (la especificación no los fija y no hay pantalla en Figma):**

1. **Dónde se carga.**
   - **A (recomendada):** un botón «Ventas del día» en Menú, que abre una pantalla con los platos. No cambia el menú lateral.
   - **B:** el mismo botón, pero en Insumos.
2. **Volver a cargar el mismo día y corregir.**
   - **A (recomendada):** se anota el **total del día**. Si al mediodía se puso 10 y a la noche se cambia por 25, se descuentan solo las 15 que faltan. Si se puso 100 en lugar de 10, se corrige y el stock vuelve. Cambia un detalle de la base: `VENTAS.cantidad` hoy no admite 0 y hace falta para corregir un plato que no se vendió, más una sola fila por plato y día (migración V17).
   - **B:** cada carga se suma a la anterior y no se corrige; un error se arregla con un recuento de cada insumo. No cambia la base.
3. **Días anteriores.** Muchos locales cierran después de medianoche. Recomendado: se propone hoy y se puede elegir hasta 7 días atrás. Alternativa: solo hoy.
4. **Insumos «Sin registrar».** Recomendado: no se descuentan, porque arrancarían en negativo sin saber cuánto había; al guardar se avisa cuáles son. Alternativa: descontarlos igual y dejarlos en negativo.
5. **Platos sin receta.** Recomendado: se puede anotar la venta, con el aviso «Sin receta: no descuenta stock». Alternativa: no dejar anotarla.

El stock puede quedar en negativo, como ya se aprobó para las compras anuladas y las mermas; al guardar se nombran los insumos que quedaron así.

**Queda afuera:** cuánta plata se vendió, la importación desde un punto de venta (Dominio lo excluye de esta versión) y las ventas en los reportes, que la especificación no pide.

## Capabilities

### New Capabilities
- `ingredientes/ventas`: registro de las ventas del día y su salida de stock.

### Modified Capabilities

Ninguna.

## Impact

- **backend:** `POST /ventas` (Arquitectura, API REST) y `GET /ventas` para ver un día; el servicio de stock suma las salidas por venta. Migración V17, solo si se aprueba 2A.
- **web:** botón en Menú, pantalla nueva y nombre de estas salidas en el detalle del insumo.
- **ocr:** sin cambios.
