# Propuesta: recalcular-platos

## Why

Hoy, si sube la harina, los platos que la usan siguen mostrando el costo y el margen viejos hasta que alguien los abre y los guarda. El recálculo automático es lo que une las facturas con el escandallo. Iteración 4 (Platos y costeo), cambio 3 de 5. Cubre CU-22 y PC-4, la parte de platos de CP-05.1 y CP-06.1, y el supuesto R-02 (200 platos en menos de 5 segundos).

## What Changes

- **Recálculo:** cuando cambia el precio de un insumo, se actualizan el costo, el precio sugerido y el margen de todos los platos que lo usan. Pasa en los tres caminos por los que cambia un precio: confirmar una factura, anularla o ajustar el precio a mano. El precio de carta no se toca.
- **Escandallo** (Figma 10, Manual 8.2): el costo por porción muestra su variación «vs. hace 30 días».
- **Revisar** (Figma 07) y **Anular**: antes de confirmar se ve qué platos se van a recalcular.

**Puntos a confirmar (la especificación no los fija):**
1. **Todo o nada.** El recálculo va en la misma operación que el cambio de precio: si falla, tampoco cambia el precio. Así nunca quedan un insumo con precio nuevo y un plato con costo viejo.
2. **Platos inactivos.** También se recalculan: PC-4 dice «todos los platos que lo usan» y así vuelven a la carta con el costo al día.
3. **Variación de 30 días.** Compara el costo de hoy con el que regía hace 30 días, igual que en Insumos. Si el plato es más nuevo, con su primer costo. Cuenta cualquier motivo, también un cambio en la receta. En rojo si subió y en verde si bajó.
4. **Aviso con los nombres.** Figma dice «Se recalculan los platos que usan estos insumos». Propuesta: decir cuántos y cuáles, hasta 5 nombres y «y 4 más». La parte de Figma sobre la alerta de margen se agrega en la iteración 5, cuando existan las alertas.
5. **Anular y quedar sin precio.** Si un insumo queda sin precio al anular, sus platos pasan a «Costo incompleto», como en el escandallo.

**Queda afuera:** generar alertas de margen o de aumento (iteración 5); el stock de CP-05 y CP-06 (iteración 6); la evolución del costo en Reportes (RD-2, iteración 6).

## Capabilities

### New Capabilities
- `platos/recalculo`: actualización automática de los platos cuando cambia un precio, aviso previo y variación de 30 días.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** `in` publica un evento y `pc` lo escucha; ajuste en la confirmación de facturas. Sin migración.
- **web:** escandallo, Revisar y Anular.
- **Pruebas:** JUnit con PostgreSQL (incluida la medición de 200 platos), Vitest y Playwright.
