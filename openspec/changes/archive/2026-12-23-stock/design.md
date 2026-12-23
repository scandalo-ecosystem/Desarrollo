# Diseño: stock

## Context

`INGREDIENTES.stock_actual` existe, no admite nulos y vale 0 en todos. `MOVIMIENTOS_STOCK` está vacía y exige un solo origen por fila: comprobante, venta o motivo. Confirmar y anular ya bloquean los insumos en un orden fijo, dentro de una transacción, y las alertas reaccionan a eventos en esa misma transacción.

## Goals / Non-Goals

**Goals:** que el stock vigente siempre coincida con sus movimientos y que no cuente dos veces una compra.
**Non-Goals:** mermas, recuentos, ventas, pedidos, lotes y vencimientos.

## Decisions

- **Un solo lugar mueve el stock:** `ServicioStock`, en Ingredientes. Recibe insumos ya bloqueados, agrega el movimiento con su `stock_resultante` y actualiza `stock_actual`. Los cambios 4 y 5 lo reutilizan.
- **«Sin registrar» es no tener movimientos.** Se consulta con `exists`; no hace falta una columna ni una migración.
- **Stock inicial:** movimiento `AJUSTE_RECUENTO` con motivo «Stock inicial». El campo aparece solo mientras no haya movimientos; después se corrige con un recuento. Un inicial de 0 no se puede guardar como movimiento (`cantidad <> 0`), así que el formulario pide un número mayor que cero o vacío.
- **Entrada:** un movimiento por insumo y comprobante, con la suma de sus ítems convertidos a la unidad del insumo y redondeada al final a 3 decimales. Los ítems excluidos no suman. Si el redondeo da 0, no hay movimiento.
- **Compra repetida:** el servidor busca los comprobantes que coinciden dentro de la transacción. Si hay alguno y la solicitud no trae la respuesta, contesta 409 con la lista y no guarda nada; la web pregunta y reenvía. Así también vale si el otro comprobante se confirmó un instante antes. Solo cuentan los que sumaron stock y no están anulados.
- **Reversión:** se calcula de los movimientos `ENTRADA_COMPRA` del comprobante, no de sus ítems: lo que no sumó no se descuenta. Se hace en cualquier plan, porque deja el stock coherente con lo que se ve.
- **Orden de bloqueo:** al anular se bloquea la unión de los insumos con precio y con entrada, en `ORDEN_DE_BLOQUEO`. Hoy se bloquean solo los que tienen precio, y un remito no tiene.
- **Alertas:** evento `StockCambiado`, publicado al mover el stock y al cambiar el mínimo. Compara `stock < mínimo`. Una alerta abierta actualiza su texto sin volver a «sin leer», igual que las de margen.
- **Pasar al básico** cierra las alertas `STOCK_BAJO`, en la misma transacción del cambio de plan. Al volver al avanzado, se avisa desde el próximo movimiento.
- **Rutas:** `GET /ingredientes/{id}/movimientos`, paginado. La lista y el alta de `/ingredientes` suman los campos de stock.
- **Unidad fija:** un insumo con movimientos no cambia de unidad, porque sus cantidades perderían sentido.

## Risks / Trade-offs

- [Se responde «Sí, ya entró» y después se anula el otro comprobante] → El stock queda corto. El detalle de cada comprobante dice si sumó stock, y el aviso de anulación muestra cuánto se descuenta.
- [La primera compra llega antes de cargar el stock inicial] → El stock cuenta solo esa compra. Se corrige con un recuento, en el próximo cambio.
- [Compras confirmadas antes de este cambio] → No suman hacia atrás: esa mercadería puede haberse usado. Se carga el stock inicial.
