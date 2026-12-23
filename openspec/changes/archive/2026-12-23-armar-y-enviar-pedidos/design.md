# Diseño: armar-y-enviar-pedidos

## Context

`PEDIDOS_PROVEEDOR` y `PEDIDO_ITEMS` existen desde V3, sin uso. `CanalCorreo` ya manda los resúmenes y las invitaciones por Brevo. Los teléfonos se guardan como «+54 11 5555-1234». Un proveedor con pedidos ya no se puede eliminar.

## Goals / Non-Goals

**Goals:** pasar de la alerta al mensaje en pocos toques, sin pedidos repetidos ni marcados como enviados cuando el correo falló.
**Non-Goals:** recepción, lista general de pedidos y API de WhatsApp Business.

## Decisions

- **Sugerencia:** insumos asociados al proveedor con stock registrado y menor que el mínimo. Cantidad = deseado − actual, también con stock negativo. Los demás insumos del proveedor se muestran destildados. Los «Sin registrar» no se sugieren, porque no se sabe cuánto hay.
- **Los cálculos y el mensaje los hace el backend** (`POST /pedidos/calculo`), como en el escandallo. La vista previa es el mismo texto que se envía.
- **El precio se toma al guardar** del costo vigente y queda en el renglón. Un insumo sin precio va como «Sin precio» y el total aclara que es parcial. El precio nunca viaja en el mensaje.
- **Las cantidades van en la unidad del insumo:** el renglón no guarda otra. Por eso un insumo pedido pasa a tener la unidad fija.
- **Enviar guarda lo que está en pantalla y envía** en una operación, con el pedido bloqueado. Solo un Borrador se envía: un doble toque recibe 409.
- **Correo:** se marca Enviado únicamente si Brevo lo aceptó; si falla, sigue en Borrador (PP-4.2). La clave del envío sale del pedido y de su contenido: reintentar lo mismo no lo manda dos veces, y un borrador corregido sí sale. La plantilla no lleva botón, porque el proveedor no tiene cuenta.
- **WhatsApp:** `https://wa.me/549…?text=…`, con el 9 que piden los celulares argentinos. La pestaña se abre con el toque del usuario y recibe la dirección después; si el navegador la bloquea, queda el enlace a la vista.
- **Texto del usuario** (observaciones, nombres) escapado en el correo y codificado en el enlace.
- **Canales:** se amplía el adaptador que ya existe, según Diseño 2.3: correo y enlace de WhatsApp detrás de la misma interfaz de pedidos.
- **Alerta:** «Armar pedido» lleva al proveedor activo asociado al insumo. Si hay varios, al de la última compra, y se puede cambiar; si no hay ninguno, se elige.
- **Tope diario:** se cuentan los pedidos del negocio enviados hoy por correo, en la hora de Argentina.

## Risks / Trade-offs

- [El teléfono es una línea fija sin WhatsApp] → WhatsApp avisa que el número no existe; con «No lo mandé» se envía por correo.
- [El correo del proveedor está mal escrito] → Brevo lo acepta igual y el rebote no vuelve al sistema. La pantalla muestra la dirección antes de enviar.
- [Se pide dos veces lo mismo mientras el primero viene en camino] → La sugerencia no descuenta lo ya pedido, porque la especificación la calcula con el stock. La pantalla avisa si hay un pedido enviado sin recibir.
