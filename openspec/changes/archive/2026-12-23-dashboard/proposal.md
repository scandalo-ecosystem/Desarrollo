# Propuesta: dashboard

## Why

La primera pantalla después de ingresar dice «Todavía no hay datos para mostrar», aunque el negocio ya tenga costos, platos y alertas. Iteración 7, cambio 1 de 3. Cubre CU-29 y RD-1.

## What Changes

En los dos planes, para el Dueño y el Encargado, según la pantalla 04 de Figma:

- **Indicadores:** costo promedio por plato, food cost promedio, precio promedio de venta y platos analizados, con su variación respecto del mes anterior. Al tocar uno se abre el Menú. La variación del food cost va en puntos («−1,2 pts»), como en el simulador.
- **Evolución del costo de insumos**, en gráfico y con los mismos datos en una tabla, para el período elegido: 30 días (por defecto), 90 días, 6 meses o 12 meses.
- **Últimas tres alertas**, con acceso a la pantalla afectada. Verlas acá no las marca como leídas.
- **Platos con mejor margen:** hasta cuatro, con costo, precio y margen.
- **Recomendaciones:** el precio que lleva un plato a su margen objetivo («Ver simulación») y los insumos que aumentaron, con cuántos platos afectan («Revisar platos»).
- **Plan avanzado:** cuántos insumos tienen stock bajo, con acceso a la lista.
- **Negocio sin datos:** los primeros pasos, cargar un comprobante y crear un plato.
- El Cocinero no tiene dashboard: al ingresar va directo al Menú, con las recetas.

**Puntos a confirmar (la especificación no los fija):**

1. **Qué muestra el gráfico de insumos.** Figma dibuja dos líneas en pesos sin decir qué son, y no se puede promediar el precio de un kilo con el de un litro.
   - **A (recomendada):** cuánto subieron en promedio los insumos desde el comienzo del período, en porcentaje. Todos pesan igual.
   - **B:** el precio en pesos de un insumo que se elige. Ya existe en la pantalla de cada insumo.
2. **Qué cambia con el período.** RD-1 pide comparar los indicadores con el mes anterior, y el Manual habla del período elegido.
   - **A (recomendada):** el período cambia el gráfico; los indicadores se comparan siempre con hace 30 días.
   - **B:** los indicadores también se comparan con el comienzo del período. Se aparta de RD-1.
3. **Cómo se promedian los platos.**
   - **A (recomendada):** todos los platos activos con costo y precio pesan igual. Funciona en los dos planes.
   - **B:** pesan según lo vendido. Es más fiel al negocio, pero solo sirve en el plan avanzado y si se cargan las ventas todos los días.
4. **Qué recomendaciones ve el Encargado.** No puede cambiar precios de carta ni recibe alertas de margen.
   - **A (recomendada):** solo las de insumos que aumentaron. Las de precio son para el Dueño.
   - **B:** todas.

**Queda afuera:** la evolución por plato y las compras por proveedor (cambio 2) y la descarga en Excel (cambio 3).

## Capabilities

### New Capabilities
- `reportes/dashboard`: indicadores, evolución, mejores márgenes, alertas, recomendaciones y primeros pasos.

### Modified Capabilities

Ninguna.

## Impact

- **backend:** módulo `rd`, con `GET /dashboard?dias=`. Solo lee. Sin migraciones: `HISTORIAL_COSTOS_PLATO` y `HISTORIAL_PRECIOS` ya guardan lo necesario.
- **web:** la pantalla Dashboard reemplaza a la provisoria; el simulador del plato acepta un precio ya cargado; destino del Cocinero al ingresar.
- **ocr:** sin cambios.
