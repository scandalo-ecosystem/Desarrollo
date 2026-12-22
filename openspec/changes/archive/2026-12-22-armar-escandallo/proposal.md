# Propuesta: armar-escandallo

## Why

El escandallo es el corazón de Scandalo: dice cuánto cuesta cada plato y a cuánto habría que venderlo. Los insumos ya tienen su costo al día con las facturas; falta usarlos en las recetas. Iteración 4 (Platos y costeo), cambio 1 de 5. Cubre CU-21, PC-1, PC-2, PC-3 y el uso de IN-7 en recetas; CP-07 y CP-08 (08.1, 08.2, 08.5 y 08.6).

## What Changes

- Pantalla **Menú** (Figma 09, Manual 8): platos como tarjetas con foto, categoría, estado y costo; buscador y filtro por categoría.
- Pantalla del **escandallo** (Figma 10, Manual 8.1 y 8.2): alta y edición del plato, receta con cantidad, unidad y merma, costo de cada insumo mientras se carga, costo por porción, precio sugerido y gráfico de composición. Un insumo que no existe se crea en el momento.
- **Foto** opcional, **duplicar**, **marcar como inactivo** y **eliminar**.

**Puntos a confirmar (la especificación no los fija o se contradice):**
1. **Margen con el que nace un plato del Encargado.** CU-21 le pide el margen, pero la tabla 6.1 solo deja que lo fije el Dueño. Propuesta: nace con 65% (el valor de los ejemplos), el Encargado lo ve sin poder cambiarlo y el Dueño lo ajusta. Al Dueño también le aparece 65% cargado.
2. **Insumo sin precio en la receta.** El plato se guarda, pero figura «Costo incompleto» y sin precio sugerido, y se marca qué insumo falta. Sumar solo los que tienen precio daría un costo más bajo que el real.
3. **Eliminar.** Se elimina con su receta y su historial de costos, después de confirmar. Si tiene ventas registradas (iteración 6), no se elimina y se propone marcarlo inactivo.
4. **Recetas de varias porciones.** Las cantidades son de la receta completa (PC-3 divide por el rendimiento). Con más de una porción, el título «Ingredientes por porción» de Figma pasa a «Ingredientes de la receta» y se muestran los dos totales.
5. **Columna «Merma»** en la tabla: Figma no la dibuja, pero PC-2 la pide. Es informativa: el costo sale de la cantidad bruta.
6. **El botón «Filtros»** de Figma elige entre platos activos, inactivos o todos. «Vista de tarjetas» no se incluye: el Manual describe una sola vista.
7. **Duplicar** crea «Milanesa napolitana (copia)» con la misma receta, sin foto ni precio de carta, y lo abre.

**Queda afuera:** precio de carta, margen real, simulador y platos con menor y mayor margen (cambio 2); recálculo al cambiar un precio y variación de 30 días (cambio 3); recetas del Cocinero (cambio 4: hasta entonces no entra a Menú); importar la carta (cambio 5).

## Capabilities

### New Capabilities
- `platos/escandallo`: alta, edición, eliminación, duplicado y consulta de platos, con su receta, costo y precio sugerido.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** módulo `pc`; el acceso a Storage pasa a `comun` para usarlo también con el bucket `platos`, que ya existe. Sin migración: las tablas están desde V3.
- **web:** pantallas Menú y escandallo en lugar de la página provisoria.
- **Pruebas:** JUnit (cálculo, permisos y aislamiento), Vitest y Playwright.
