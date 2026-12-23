# Propuesta: recibir-pedidos

## Why

Un pedido enviado queda abierto para siempre: nadie registra si llegó ni qué faltó. Iteración 6, cambio 7 de 7. Cubre CU-16 y PP-5.

## What Changes

Solo en el plan avanzado, para el Dueño y el Encargado:

- La mercadería se recibe cargando el remito o la factura como siempre. Al revisarlo, si ese proveedor tiene pedidos enviados, se elige a cuál corresponde.
- Al confirmar, el pedido guarda lo recibido y pasa a **Recibido** («Completado» en la base).
- El pedido muestra **pedido, recibido y diferencia** de cada insumo: lo que faltó, lo que vino de más y lo que llegó sin haberlo pedido. El comprobante y el pedido se enlazan entre sí.
- La descarga de la información del negocio suma una planilla con los pedidos, que hoy falta.
- En el plan básico, los pedidos ya recibidos se consultan, pero no se vinculan comprobantes nuevos.

**Puntos a confirmar (la especificación no los fija):**

1. **Cómo sabe el sistema que un comprobante es de un pedido.**
   - **A (recomendada):** en la revisión aparece «¿Es de un pedido?». Si hay un solo pedido enviado y comparte algún insumo, viene elegido; se puede cambiar o poner «No es de un pedido».
   - **B:** se vincula solo, sin preguntar.
2. **Entrega incompleta o en varias partes.**
   - **A (recomendada):** el primer comprobante completa el pedido, como dice PP-5, y lo que faltó queda a la vista. Si sigue bajo el mínimo, el próximo pedido lo sugiere.
   - **B:** el pedido sigue abierto hasta que llegue todo. Agrega un estado que no está en la documentación.
3. **Anular el comprobante de un pedido.** Recomendado: el pedido vuelve a Enviado y se borra lo recibido, igual que se revierte el stock. Alternativa: queda Recibido.
4. **Pedidos que nunca llegan.** La documentación no tiene un estado para cancelarlos. Recomendado: a los 30 días de enviados dejan de avisar y de ofrecerse en la revisión, y quedan en el historial. Alternativa: se ofrecen siempre.

**Queda afuera:** reclamarle al proveedor, comparar el precio pedido con el facturado (los aumentos ya tienen su alerta) y recibir sin comprobante.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities
- `proveedores/pedidos`: recepción, diferencias, anulación y descarga.

## Impact

- **backend:** la revisión ofrece los pedidos y acepta el elegido; confirmar y anular actualizan el pedido en la misma operación; la consulta del pedido y la del comprobante suman el vínculo. Sin migraciones: `COMPROBANTES.pedido_id`, `PEDIDO_ITEMS.cantidad_recibida` y `PEDIDOS_PROVEEDOR.fecha_recepcion` ya existen.
- **web:** «¿Es de un pedido?» en la revisión y en la carga a mano; diferencias en el pedido; enlaces.
- **ocr:** sin cambios.
