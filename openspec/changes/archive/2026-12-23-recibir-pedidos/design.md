# Diseño: recibir-pedidos

## Context

Confirmar un comprobante ya hace todo en una transacción: precios, costos, stock e insumos del proveedor. Anular lo revierte. La pregunta «¿Esta mercadería ya entró?» evita sumar dos veces el stock de un remito y su factura.

## Goals / Non-Goals

**Goals:** cerrar el pedido sin pasos nuevos para quien ya carga el comprobante.
**Non-Goals:** cambiar cómo se mueven el stock o los precios.

## Decisions

- **Qué pedidos se ofrecen:** Enviados, del mismo proveedor y negocio, con hasta 30 días desde el envío. Los más nuevos primero, con fecha, total y cantidad de insumos. Cambiar el proveedor vuelve a buscarlos.
- **El elegido se guarda con el borrador de la revisión** (`COMPROBANTES.pedido_id`). Solo la confirmación completa el pedido: dos borradores pueden apuntar al mismo, y el segundo en confirmar recibe 409 y elige de nuevo.
- **Orden de bloqueo:** comprobante, pedido, insumos y platos. Así no se traba con «No lo mandé» ni con otra confirmación.
- **Lo recibido** es la suma de los renglones incluidos de cada insumo, en su unidad (IN-7). Un insumo pedido que no vino queda en 0. Uno que vino sin pedirlo no se agrega al pedido: se muestra a partir del comprobante.
- **La diferencia la calcula el backend.** La pantalla dice «Faltaron 2 kg», «Vinieron 2 kg de más», «No vino» o «No lo habías pedido», con texto y no solo color.
- **Remito y factura del mismo pedido:** el primero lo completa. El segundo sigue el camino de siempre («¿ya entró?») y no se vincula. Si la mercadería ya había entrado con otro comprobante, el pedido se completa igual, sin volver a sumar stock.
- **Después de confirmar** con un pedido, se abre ese pedido con las diferencias. Sin pedido, todo sigue igual que hoy.
- **Anular** devuelve el pedido a Enviado, sin fecha de recepción ni cantidades recibidas. Vale en los dos planes, como la reversión del stock.
- **Permisos:** elegir un pedido en el plan básico responde 403; uno de otro negocio o de otro proveedor, 404.

## Risks / Trade-offs

- [El pedido viene elegido y no corresponde] → Se ve antes de confirmar y se puede cambiar; anular el comprobante lo deshace.
- [El proveedor entrega en dos veces] → El segundo comprobante se confirma sin pedido; el stock queda bien igual.
