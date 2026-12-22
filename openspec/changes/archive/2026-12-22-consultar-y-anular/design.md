# Diseño: consultar-y-anular

## Context

`HISTORIAL_PRECIOS.anulado` ya existe y todas las consultas de historial lo descartan. Transacción única en [Diseño, 2.2](../../../docs/especificacion/07-diseno.md). El índice de repetidos solo mira los confirmados.

## Goals / Non-Goals

**Goals:** deshacer una confirmación sin perder datos ni pisar precios más nuevos.
**Non-Goals:** stock, platos, alertas y edición de confirmados.

## Decisions

- **V10:** `comprobantes.anulado_por` (usuario) y `anulado_at`, nulos salvo en los anulados.
- **Volver al anterior:** se marcan `anulado` las filas del comprobante y el costo pasa a ser el de la última fila que sigue contando, o cero («sin precio») si no queda ninguna. Así se cumple el punto 1 sin casos especiales, también si se anulan varias facturas en cualquier orden.
- **Costo sin historial:** si el costo vigente no coincide con la última fila que cuenta, no se toca. No debería pasar, porque todo cambio pasa por `ServicioCostos`.
- **Bloqueos:** primero el comprobante, después los insumos por id, igual que al confirmar.
- **Aviso previo:** el detalle trae, para cada insumo, el costo vigente y el que quedaría. El backend lo vuelve a calcular al anular.
- **Rutas:** `GET /comprobantes/{id}` sigue siendo la revisión, y el detalle va aparte porque muestra otros datos. En «Por revisar» y «Con error», `/facturas/:id` lleva a la revisión.
- **El ojo:** en confirmados y anulados abre el detalle; en los demás sigue abriendo el archivo.
- **Insumos del proveedor:** no se quitan al anular, porque pueden venir de otra compra o haberse cargado a mano.
- **Gasto:** suma los subtotales guardados. Porcentajes enteros que suman 100, con la misma cuenta que el resumen de Insumos. La categoría OTROS se suma a la parte «Otros». Colores validados para daltonismo, cada parte con nombre y monto. El mes es el calendario de Argentina.
- **Proveedores del filtro:** `GET /comprobantes/proveedores` trae los que tienen algún comprobante, también los inactivos, porque sus comprobantes siguen en la lista.
- **En el celular** no va el gasto, como en Figma 05; el detalle muestra primero los datos y después la imagen.

## Risks / Trade-offs

- [Anular una factura vieja no cambia el precio vigente y puede sorprender] → El aviso previo dice «Harina 000 sigue en $ 1.000: su precio es posterior».
- [El gasto no coincide con la suma de los totales por el IVA de las facturas A] → El panel aclara «Según los ítems, sin otros impuestos».
