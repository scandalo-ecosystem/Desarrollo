# Diseño: gestionar-ingredientes

## Context

Columnas y restricciones en `docs/especificacion/07b-esquema-de-datos.md`. Permisos en la tabla 6.1 y planes en la 6.2 de Dominio. `NegocioActivo` ya resuelve negocio, rol y plan.

## Goals / Non-Goals

**Goals:** un solo camino para cambiar el costo, que después usan las facturas; unidades con conversión exacta.
**Non-Goals:** variación y gráficos, alertas, recálculo de platos y movimientos de stock.

## Decisions

- **Dominio:** `Unidad` (KG, G, L, ML, UNIDAD) con `convertir(cantidad, destino)` y `convertirPrecio(precio, destino)`. Entre magnitudes distintas falla. El precio convertido no se redondea hasta el final del cálculo; al guardar, `HALF_UP` a 2 decimales. `Categoria` con los 9 valores.
- **API:** `GET /ingredientes?buscar=&categoria=&pagina=&tamano=` (de 1 a 200 por página, 8 por defecto), `POST /ingredientes`, `PUT /ingredientes/{id}`, `DELETE /ingredientes/{id}` y `PUT /ingredientes/precios` con la lista de cambios. El precio de un insumo existente cambia solo por la última ruta o al editarlo; las dos pasan por `ServicioCostos.actualizar`.
- **`ServicioCostos.actualizar(negocio, ingrediente, precio, origen, usuario)`:** en una transacción, bloquea la fila, actualiza el costo y agrega el renglón del historial. Si el precio no cambió, no hace nada. La iteración 3 lo llama con origen FACTURA; el evento para recalcular platos se suma en la iteración 4, cuando haya quien lo escuche.
- **«Sin precio»** es `costo_unitario_actual = 0`, el valor por defecto de la tabla. La API devuelve `precio: null`, para que nadie lo confunda con un insumo gratis. Un precio cargado tiene que ser mayor que cero.
- **Última actualización:** fecha del último renglón no anulado del historial.
- **Nombres:** se guardan sin espacios sobrantes. El repetido se busca sin distinguir mayúsculas ni acentos («Limón» y «limon»), igual que el buscador; la restricción única de la tabla cubre dos altas simultáneas. Los acentos se quitan con `translate`, sin instalar extensiones.
- **Eliminar:** con recetas o renglones de comprobantes, 409. Si no, borra también sus ajustes manuales y su relación con proveedores, en la misma transacción.
- **Cocinero:** recibe un DTO sin precio, aparte del completo. No alcanza con esconderlo en la web.
- **Plan básico:** los campos de stock no se muestran. Si llegan con valor, 403, como en el resto de las funciones avanzadas. Al editar en ese plan se conservan los que ya estaban.
- **Web:** `insumos/` con la pantalla, el formulario en un diálogo y la lista de precios. Los importes se escriben con coma decimal y se mandan como texto con punto, sin pasar por `number`.

## Risks / Trade-offs

- [Con dos decimales, el precio por gramo pierde precisión: $ 1.234,56 por kg son $ 1,23 por g] → El formulario sugiere kg o L cuando se elige g o ml: «Si lo comprás por kilo, elegí kg: el precio queda más exacto.»
- [Dos personas cambian el mismo precio a la vez] → Vale el último y los dos quedan en el historial.
