# Propuesta: gestionar-ingredientes

## Why

Los insumos son la base del costeo: las facturas actualizan su costo y los platos lo usan. Sin ellos no se puede construir ni la ingesta (iteración 3) ni el escandallo (iteración 4). Iteración 2 (Ingredientes y proveedores). Cubre CU-17, IN-1, la parte manual de IN-2 y el cálculo de IN-7.

## What Changes

- Pantalla **Insumos** (Figma 08, Manual 7): lista con categoría, unidad, precio actual y última actualización; buscador, filtro por categoría, vista de lista y de cuadrícula, y paginado de a 8 («Mostrando 1-8 de 128 insumos»).
- **Alta y edición** (Manual 7.1): nombre, categoría («Otros» si no se elige), unidad (kg, g, L, ml o unidad) y precio. En el plan avanzado, también stock mínimo y stock deseado.
- **Eliminar** desde el menú de tres puntos. Si el insumo está en una receta no se elimina, y se avisa en qué platos está.
- **Actualizar precios a mano** (Manual 7.2): cada cambio queda en el historial como ajuste manual, con quién lo hizo y cuándo.
- **Conversión** entre g y kg y entre ml y L, con decimales exactos. La usan los comprobantes (iteración 3) y las recetas (iteración 4).
- Tarjetas «Actualizar precios», «Importar factura» (lleva a Facturas) y «Carga manual».

**Puntos a confirmar (la especificación no los fija):**
1. **Precio opcional al crear.** Sin precio, el insumo figura como «Sin precio» hasta la primera factura o ajuste. Si se carga, es el primer renglón de su historial.
2. **La unidad queda fija** cuando el insumo ya tiene precios o está en una receta: pasar de kg a unidad cambiaría el sentido de todo su historial. Si se eligió mal, se elimina y se crea de nuevo.
3. **Un insumo con compras tampoco se elimina,** además del que está en una receta: se perdería el rastro de sus precios (RNF-12). Si solo tiene ajustes manuales, se elimina junto con ellos.
4. **«Actualizar» abre una lista** con todos los insumos y un casillero para el precio nuevo de cada uno; se guardan todos juntos. Figma no dibuja esa pantalla.
5. **El Cocinero ve la lista sin precios** ni botones de edición (tabla 6.1: «Consulta, sin costos»).
6. **No se incluye el botón «Filtros»** de Figma: el único filtro que pide IN-1 es la categoría, y ya tiene su propio desplegable.
7. **Textos nuevos,** en el detalle de los requisitos. Por ejemplo: «Ya tenés un insumo con ese nombre.» y «No se puede eliminar porque está en estos platos: {platos}.»

**Queda afuera:** variación, gráficos y resumen de 30 días (cambio 2, `historial-de-precios`), proveedores (cambio 3), actualización por factura (iteración 3), recálculo de platos (iteración 4), stock y sus movimientos (iteración 6).

## Capabilities

### New Capabilities
- `ingredientes/gestion`: alta, edición, eliminación y consulta de insumos, costo vigente con ajuste manual y conversión de unidades.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** módulo `in` completo. Sin migración: `INGREDIENTES` e `HISTORIAL_PRECIOS` existen desde V2.
- **web:** pantalla Insumos en lugar de la página provisoria.
- **Pruebas:** JUnit (conversión, servicio, aislamiento con PostgreSQL en contenedor), Vitest y Playwright.
