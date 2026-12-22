# Propuesta: cargar-a-mano

## Why

A veces no hay foto, o la lectura falla. Hoy esa compra no se puede registrar y sus precios quedan viejos. Este cambio permite cargarla completando un formulario. Es el cuarto de la iteración 3. Cubre CU-11, ID-4 y la salida que piden ID-2.1, ID-2.2 y CP-04.4 cuando un comprobante no se pudo leer.

## What Changes

- **«Cargar a mano»** en Facturas, debajo de los botones para subir archivos, en computadora y celular. Abre un formulario vacío con proveedor, tipo, número, fecha, total e ítems.
- **«Cargar a mano» en los comprobantes «Con error»**, para completar los datos mirando la foto que ya se subió.
- **El mismo formulario de «Revisar»**, con sus controles: aviso de precios que cambian, comprobante repetido, total que no coincide, borrador, y crear un insumo o un proveedor sin salir (Manual 6.4: «se revisa y confirma igual que uno leído»).

**Puntos a confirmar (la especificación no los fija):**
1. **Confirmar en un solo paso.** Los datos los escribe el usuario, así que puede confirmar desde el mismo formulario. No hace falta guardar y volver a abrir.
2. **Nada se guarda hasta tocar «Guardar borrador» o «Confirmar».** Si se abre el formulario y se sale, no queda un comprobante vacío en la lista.
3. **En uno «Con error» se conserva la foto** y se completa ese mismo comprobante, en lugar de crear otro. Al guardar un borrador pasa a «Por revisar».
4. **Impuestos.** En una factura A los ítems van sin IVA y el total lo incluye, así que el aviso de diferencia va a aparecer. No agrego un campo de impuestos: el aviso aclara «Puede ser el IVA u otros impuestos.» y no impide confirmar.
5. **Lugar y textos de los botones.** Figma no los dibuja.

**Queda afuera:** volver a intentar la lectura de un comprobante con error, adjuntar una foto a uno cargado a mano, y la consulta y anulación (cambio 5). Platos, alertas y stock se suman en sus iteraciones, igual que en `revisar-y-confirmar`.

## Capabilities

### New Capabilities
- `ingesta/carga-manual`: registro de facturas y remitos completando un formulario.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** alta de un comprobante sin archivo, como borrador o ya confirmado; la revisión acepta también los «Con error». Sin migración.
- **web:** página `/facturas/nueva`, que reutiliza la de revisar, y accesos en la carga y en la lista.
- **ocr y servicios:** sin cambios.
