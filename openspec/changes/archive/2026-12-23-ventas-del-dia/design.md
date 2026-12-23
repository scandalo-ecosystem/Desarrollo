# Diseño: ventas-del-dia

## Context

`VENTAS` (plato, fecha, cantidad entera mayor que cero, usuario) y `MOVIMIENTOS_STOCK.venta_id` existen desde V3 y nadie los usa. Un plato con ventas ya no se puede eliminar. `ServicioStock` es el único lugar que mueve el stock, con los insumos bloqueados en un orden fijo. Hoy Platos depende de Ingredientes, y no al revés.

## Goals / Non-Goals

**Goals:** cargar el cierre del día en una sola pantalla y poder corregirlo sin contar los insumos.
**Non-Goals:** importes, medios de pago, punto de venta y reportes de ventas.

## Decisions

- **Una fila de `VENTAS` por plato y día**, con el total. V17 agrega el único (negocio, plato, fecha) y cambia el control a `cantidad >= 0`. La tabla está vacía en todas las bases, así que no hay datos que adaptar.
- **Subir el total** descuenta la diferencia con la receta vigente. **Bajarlo** devuelve, de cada insumo, la parte proporcional de lo que esa venta había descontado, y llevarlo a 0 devuelve todo. Se calcula de los movimientos y no de la receta, que pudo cambiar en el medio.
- **Las correcciones son movimientos `SALIDA_VENTA` con cantidad positiva** y la misma `venta_id`. No se borra ni se modifica ningún movimiento (RNF-12), y no hace falta un tipo nuevo.
- **Cantidad por unidad:** cantidad bruta ÷ porciones de la receta, convertida a la unidad del insumo (IN-7). Se multiplica antes de dividir y se redondea al final a 3 decimales, una vez por insumo y venta.
- **Total visto:** cada plato viaja con el total que veía el usuario. Si otro lo cambió, 409 con el vigente y no se guarda nada. Un doble envío no descuenta dos veces.
- **Todo o nada:** una solicitud trae solo los platos que cambiaron y se guarda en una transacción, en bloque. Primero se bloquean los insumos, en `ORDEN_DE_BLOQUEO`, y después los platos, que ordenan las cargas de un mismo plato. Si en el medio una receta sumó un insumo, 409 y se guarda de nuevo.
- **Lugar en el código:** el caso de uso es de Ingredientes (tabla de módulos), pero necesita las recetas. Para no crear una dependencia circular, el servicio va en Platos y usa `ServicioStock`; la ruta es la de Arquitectura.
- **La fecha se controla en la hora de Argentina**, como el resto del sistema: ni futura ni de más de 7 días. El movimiento lleva la hora real de carga, para que la lista siga ordenada por su stock resultante.
- **Platos que se ofrecen:** los activos, y los inactivos que ya tengan ventas ese día, para poder corregirlas.
- **Respuesta:** los insumos que quedaron en negativo y los que no se descontaron por estar «Sin registrar».

## Risks / Trade-offs

- [Se cuenta un insumo a la mañana y después se cargan las ventas de ayer] → Se descuentan dos veces. La pantalla avisa: «Cargá las ventas antes de hacer un recuento.»
- [Una receta mal cargada descuenta mal] → Se corrige la receta y el stock con un recuento; las ventas ya cargadas no se recalculan.
- [Se registra un insumo después de una venta] → Esa venta no se descuenta hacia atrás: el recuento ya cuenta lo que queda.
