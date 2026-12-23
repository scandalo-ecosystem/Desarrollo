# Propuesta: stock

## Why

El plan avanzado promete control de stock, y hoy el insumo solo guarda el mínimo y el deseado, sin saber cuánto hay. Sin ese número no se puede avisar que falta algo ni sugerir pedidos. Iteración 6, cambio 3 de 7. Cubre IN-4, la parte de stock de AN-1, AN-4, ID-3 e ID-5, y RNF-12.

## What Changes

Solo en el plan avanzado:

- **Stock actual** de cada insumo, en la lista de Insumos y en su detalle, con el listado de movimientos y su origen.
- **Entrada por compra:** al confirmar una factura o un remito, se suma lo comprado, en la unidad del insumo.
- **Reversión:** al anular el comprobante, se descuenta lo que había sumado.
- **Alerta «Stock bajo»** cuando el stock queda por debajo del mínimo, con su interruptor en «Configurar alertas».

**Puntos a confirmar (la especificación no los fija):**

1. **Con cuánto arranca cada insumo.** Hoy hay mercadería que el sistema no conoce.
   - **A (recomendada):** el formulario del insumo suma «Stock actual», para decir cuánto hay. Mientras no se cargue ni haya compras, dice «Sin registrar» y no genera alertas.
   - **B:** todos arrancan en 0. Es más simple, pero al empezar todo insumo con mínimo daría una alerta falsa.
2. **Factura y remito de la misma compra.** Los dos suman stock (Manual 7.3), así que la mercadería entraría dos veces.
   - **A (recomendada):** si hay otro comprobante del mismo proveedor, del otro tipo, con algún insumo en común y hasta 30 días de diferencia, al confirmar se pregunta «¿Esta mercadería ya entró con el remito R-0001?». Con «Sí, ya entró», se actualizan los precios y no el stock.
   - **B:** sumar siempre y corregir a mano con un recuento.
3. **El stock puede quedar en negativo.** Pasa al anular una compra que ya se usó. Se permite y se muestra en rojo: impedirlo no dejaría anular una factura mal cargada. Se corrige con un recuento (próximo cambio).
4. **Plan básico.** Las compras no mueven el stock. Si el negocio venía del avanzado, el stock y sus movimientos quedan para consulta, con la fecha del último, y las alertas de stock abiertas se cierran. Anular una compra que había sumado stock sí lo descuenta.
5. **El Cocinero ve cuánto hay**, sin precios ni comprobantes: lo necesita para registrar mermas (Dominio, tabla de permisos por rol). No recibe la alerta, como ya está definido para las demás.

**Queda afuera:** mermas y recuentos (`ajustes-y-mermas`), ventas (`ventas-del-dia`) y el botón «Armar pedido» de la alerta (`armar-y-enviar-pedidos`); hasta entonces dice «Ver insumo». Tampoco el texto «Lácteos del Sur reparte el jueves» de Figma 13: no hay ninguna columna con los días de reparto.

## Capabilities

### New Capabilities
- `ingredientes/stock`: stock actual, stock inicial, entradas por compra, reversión y movimientos.

### Modified Capabilities
- `alertas/generacion`: alerta de stock bajo.
- `alertas/configuracion`: interruptor de stock.
- `alertas/bandeja`: acceso directo desde la alerta de stock.

## Impact

- **backend:** servicio de stock, llamado al confirmar y al anular; ruta para los movimientos. Sin migraciones: `MOVIMIENTOS_STOCK` y las columnas ya existen.
- **web:** lista, formulario y detalle del insumo; revisión y detalle del comprobante; «Configurar alertas».
- **ocr:** sin cambios.
