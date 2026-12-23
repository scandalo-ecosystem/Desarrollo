# Propuesta: armar-y-enviar-pedidos

## Why

El sistema ya sabe qué insumos están debajo del mínimo, pero reponerlos sigue siendo a mano: mirar la lista, calcular cuánto falta y escribirle al proveedor. Iteración 6, cambio 6 de 7. Cubre CU-14, CU-15, PP-3, PP-4 y CP-10.

## What Changes

Solo en el plan avanzado, para el Dueño y el Encargado:

- **Nuevo pedido** (pantalla 12), desde el proveedor o desde la alerta de stock bajo con «Armar pedido». Propone los insumos de ese proveedor debajo del mínimo, con lo que falta para llegar al stock deseado y el último precio. Se cambian cantidades, se destildan o se suman insumos, y se cargan entrega, pago y observaciones.
- **Vista previa del mensaje**, como en la pantalla: insumos y cantidades, sin precios.
- **Guardar borrador**, **Enviar por WhatsApp** (abre el chat con el mensaje listo) y **Enviar por correo** (lo manda Scandalo).
- **Últimos pedidos** a ese proveedor, con su estado.
- En el plan básico, «Nuevo pedido» se ve bloqueado con la indicación del plan, y los pedidos que ya había solo se consultan.

**Puntos a confirmar (la especificación no los fija):**

1. **WhatsApp: el sistema no puede saber si el usuario tocó «Enviar» dentro de WhatsApp.** El pedido pasa a Enviado al abrirlo, como dice PP-4.
   - **A (recomendada):** un pedido enviado por WhatsApp muestra «Abrir WhatsApp de nuevo» y «No lo mandé», que lo vuelve a Borrador. Agrega un paso que la especificación no menciona.
   - **B:** queda Enviado sin vuelta atrás.
2. **A quién le responde el proveedor si contesta el correo.** El correo sale de `scandalo.avisos@gmail.com`, que nadie del local lee.
   - **A (recomendada):** la respuesta va al correo de quien envió el pedido. El proveedor ve esa dirección, y la pantalla lo avisa antes de enviar.
   - **B:** el correo dice «No respondas a este mensaje» y no muestra ninguna dirección.
3. **Insumo debajo del mínimo sin stock deseado cargado.** Recomendado: se sugiere lo que falta para llegar al mínimo. Alternativa: aparece con la cantidad vacía.
4. **Borrar y corregir.** Recomendado: un borrador se puede cambiar y eliminar; uno enviado no se cambia ni se borra. Alternativa: los borradores tampoco se eliminan.
5. **Tope de correos.** Brevo gratis permite 300 por día para todo el sistema, incluidas las verificaciones de cuenta. Recomendado: hasta 20 pedidos por correo por día y por negocio; después, WhatsApp. Alternativa: sin tope.

**Queda afuera:** recibir el pedido y ver las diferencias (`recibir-pedidos`, el cambio siguiente), los días de reparto como dato aparte (salen de las observaciones del proveedor) y una pantalla con los pedidos de todos los proveedores, que no está en el diseño.

## Capabilities

### New Capabilities
- `proveedores/pedidos`: armado, borrador y envío de pedidos.

### Modified Capabilities

Ninguna.

## Impact

- **backend:** módulo de pedidos en Proveedores: `POST /pedidos/sugerido` y `POST /pedidos/{id}/enviar` (Arquitectura), más alta, edición, consulta, cálculo y baja del borrador. Sin migraciones: las tablas existen. Un insumo que está en un pedido ya no se puede eliminar ni cambiar de unidad.
- **web:** pantalla de pedido, botón y últimos pedidos en Proveedores, «Armar pedido» en la alerta de stock bajo.
- **Brevo:** los pedidos usan la cuenta y la clave que ya están en Render.
- **ocr:** sin cambios.
