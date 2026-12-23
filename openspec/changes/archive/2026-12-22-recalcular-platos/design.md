# Diseño: recalcular-platos

## Context

`ServicioCostos` es el único lugar por donde cambia un precio (`ajustar`, `actualizar`, `registrarCompra`, `anularCompra`). `Escandallo` y `Margen` hacen las cuentas. Diseño pide el patrón Observador con eventos de Spring; todavía no hay ninguno.

## Goals / Non-Goals

**Goals:** que `in` e `id` no conozcan a `pc`; que el tiempo no dependa de la cantidad de platos; dejar el evento listo para las alertas (iteración 5).
**Non-Goals:** alertas, stock y reportes.

## Decisions

- **Evento:** `CostosCambiados(negocioId, insumos)`, en `in`. `pc` lo escucha con `@EventListener`, que corre en el momento y dentro de la misma transacción. Alternativa descartada: después del commit; más rápido para el usuario, pero un error dejaría platos viejos sin que nadie se entere.
- **Un solo evento por operación, al final,** cuando ya están bloqueados y cambiados todos los insumos. Uno por insumo recalcularía varias veces el mismo plato y podría trabarse con alguien que guarda una receta. Por eso `registrarCompra` pasa a recibir todos los precios de la factura juntos. Los insumos cuyo precio no cambia no entran en el evento; si no cambia ninguno, no se publica.
- **Orden de los bloqueos:** insumos y después platos, los dos por `id` y en el orden de PostgreSQL. Los servicios de precios y de facturas usaban el de Java, que es otro: se unifican.
- **Consultas en bloque:** el backend está en Virginia y la base en São Paulo, así que cada ida y vuelta pesa. Se leen los platos afectados con sus recetas en dos consultas y se guardan los resultados en otras tres (platos, ítems e historial), con listas (`unnest`), sean 2 platos o 200. Uno por uno, 200 platos no entrarían en los 5 segundos.
- **La cuenta la hace el dominio** (`Escandallo`), no SQL: es la misma que ya cumple CP-08.
- **Historial:** se agrega un renglón solo si cambió el costo por porción. Un plato que queda sin costo no suma ninguno. Al anular se agrega uno con el costo que vuelve: la tabla solo admite agregar.
- **Costo que no entra en su columna:** se rechaza el cambio de precio con 400 y un mensaje que nombra el plato.
- **Variación:** `GET /platos/{id}` suma `variacion`, en porcentaje con un decimal, del historial del plato: el costo que regía hace 30 días o, si no había, el primero posterior. Con cambios sin guardar que afectan el costo, la pantalla no la muestra: compararía otra receta.
- **Aviso:** `POST /platos/afectados` en `pc` devuelve el total y los primeros 5 nombres (por POST: una factura puede traer cientos de insumos). Lo piden Revisar y Anular, con los insumos que cambian de precio. Si falla, el aviso usa el texto de Figma sin nombres y se puede confirmar igual.

## Risks / Trade-offs

- [Confirmar una factura tarda más] → Consultas en bloque y una prueba con 200 platos de 10 ingredientes en menos de 5 segundos. En la nube se mide al publicar la iteración.
- [Mientras se recalcula, guardar uno de esos platos espera] → Dura lo que el recálculo.
- [El historial de un plato conserva el costo de una factura anulada] → Es una foto de lo que se vio ese día (Diseño, «Solo se agregan filas»).
