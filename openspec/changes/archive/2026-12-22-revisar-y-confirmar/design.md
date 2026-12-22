# Diseño: revisar-y-confirmar

## Context

El servicio OCR deja ítems en `COMPROBANTE_ITEMS`, con `dudoso`, y las dudas del encabezado en `TAREAS_OCR.resultado`. `ServicioCostos.actualizar` es el único camino para cambiar un costo. Transacción única e índice de repetidos en Diseño 2.2 y 4.7.

## Goals / Non-Goals

**Goals:** que nada cambie sin confirmar, que confirmar sea todo o nada y que se vea antes qué va a pasar.
**Non-Goals:** platos, alertas y stock.

## Decisions

- **V9:** `comprobante_items.excluido boolean not null default false`, y el CHECK de confirmado exige `monto_total` solo si es factura.
- **`GET /comprobantes/{id}`:** datos, ítems, dudas, proveedor leído, sugerencias y costo vigente de cada insumo. El archivo se pide aparte, con su enlace de 60 segundos. Solo «Por revisar»; en otro estado → 409.
- **`PUT` (borrador) y `POST …/confirmar`** reciben el mismo cuerpo. Confirmar guarda y confirma en una transacción, así no se confirma una versión distinta de la que se ve. El borrador acepta datos incompletos. Los ítems que manda el pedido reemplazan a los guardados.
- **Bloqueos:** primero el comprobante, después los insumos ordenados por id, como en el ajuste manual.
- **Repetido:** se avisa al abrir y se rechaza al confirmar con 409. El índice único cubre dos confirmaciones a la vez. La fecha del mensaje es la de carga del comprobante ya confirmado.
- **Número:** se compara sin espacios y en mayúsculas. «3-12345» y «0003-00012345» se consideran distintos: igualarlos puede confundir proveedores con otra numeración.
- **Sugerencia,** en este orden: (1) el insumo que se vinculó a la misma descripción en el último comprobante confirmado del proveedor; (2) el insumo cuyas palabras están todas en la descripción, sin acentos ni «de», «del», «la»; gana el de más palabras y, si empatan, no se sugiere ninguno. Las palabras se comparan en singular y un nombre de una sola palabra tiene que ser la primera de la descripción («Sal» no es «MANTECA SIN SAL»). Solo con unidades compatibles. Viene elegida y dice «Coincide con tu insumo».
- **Unidades (IN-7):** cantidad y precio se guardan como los ve el usuario y se convierten a la unidad del insumo al confirmar. Kilos contra unidades no se puede vincular: se pide corregir la cantidad y la unidad.
- **Precio:** subtotal ÷ cantidad en la unidad del insumo, `HALF_UP` a 2 decimales. Al corregir cantidad o precio se recalcula el subtotal.
- **Historial:** cada factura agrega una fila por insumo, también si el precio no cambió, porque IN-3 muestra cada compra. El ajuste manual sigue sin repetir precios iguales.
- **Para confirmar:** proveedor activo, número, fecha que no sea futura, total si es factura, y al menos un ítem incluido. Cada ítem incluido lleva insumo, cantidad y, si es factura, precio mayor que cero.
- **Proveedor creado después de leer:** al abrir se vuelve a buscar por el CUIT leído.
- **Proveedor inactivo con ese CUIT:** se ofrece activarlo, porque crear otro con el mismo CUIT no está permitido.
- **Imagen:** rotarla cambia solo la vista. Los PDF se muestran en un marco; en el celular, con el botón «Ver original». El celular muestra primero la imagen y después los datos.
- **Salir sin guardar:** pide confirmación si hay cambios.

## Risks / Trade-offs

- [Una sugerencia equivocada cambia el precio de otro insumo] → El recuadro muestra cada precio anterior y nuevo; una variación del 50% o más se resalta.
- [Dos personas revisan el mismo comprobante] → Vale lo último guardado; al confirmar, el segundo recibe 409.
- [Error de cantidad del OCR en un remito, sin precios para detectarlo] → Los ítems se ven al lado de la imagen. El riesgo pesa cuando entre el stock (iteración 6).
