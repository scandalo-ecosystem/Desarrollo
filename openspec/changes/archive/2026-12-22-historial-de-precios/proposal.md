# Propuesta: historial-de-precios

## Why

El cambio anterior guarda cada precio, pero todavía no se puede ver cómo cambió. El historial muestra qué insumos aumentaron y desde cuándo, que es lo que afecta el costo de los platos. Iteración 2 (Ingredientes y proveedores). Cubre CU-18 e IN-3.

## What Changes

- **Historial de un insumo** (Manual 7.2): al tocar su nombre se abre una página con el precio actual, un gráfico de la evolución y una tabla con fecha, precio, variación respecto del anterior y proveedor.
- **Lista de insumos** (Figma 08): columna «Variación» con el porcentaje y un gráfico chico de la evolución.
- **Variación de precios (30 días):** gráfico circular con cuántos insumos aumentaron, disminuyeron, siguen sin cambios o están sin actualizar, y el total.
- **Insumos con mayor aumento:** los 5 primeros y «Ver todos los aumentos».

**Puntos a confirmar (la especificación no los fija):**
1. **Cómo se calcula la variación de 30 días:** precio actual contra el que regía hace 30 días. Si entonces no tenía precio, contra el primero que tuvo después. Ejemplo: $ 1.000 hace 40 días, $ 1.100 hace 20 y $ 1.200 hoy dan +20%.
2. **«Sin actualizar»** son los insumos sin ningún precio nuevo en 30 días, incluidos los que no tienen precio. En la lista muestran «—». «Sin cambios» son los que tuvieron un precio nuevo pero quedaron igual, o cuyo único precio es de este período.
3. **El historial se abre en una página propia,** que Figma no dibuja. En el celular también entra con el botón de atrás.
4. **En los ajustes manuales,** la columna «Proveedor» dice «Ajuste manual». El nombre de quien lo hizo no se muestra; queda guardado.
5. **«Ver todos los aumentos»** muestra en la misma lista solo los insumos que aumentaron, de mayor a menor, con un botón para volver a verlos todos.
6. **Colores de Figma:** rojo si aumentó y verde si bajó, siempre con el signo, para que no dependa solo del color.

**Queda afuera:** proveedores reales en la tabla (aparecen al confirmar facturas, iteración 3), alertas de aumento (iteración 5) y reportes (iteración 7).

## Capabilities

### New Capabilities
- `ingredientes/historial`: historial de precios de cada insumo, variación de 30 días y resumen.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** módulo `in`: consulta del historial, variación en la lista y resumen. Sin migración.
- **web:** página del historial, columna de variación y panel derecho de Insumos. Gráficos en SVG propio, sin sumar una biblioteca.
- **Pruebas:** JUnit con los números de los escenarios, PostgreSQL en contenedor, Vitest y Playwright.
