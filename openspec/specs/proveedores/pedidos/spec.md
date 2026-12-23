# proveedores/pedidos Specification

## Purpose

Reponer a tiempo: del stock bajo al mensaje que recibe el proveedor.

## Requirements

### Requirement: PP-3 Sugerencia de insumos
En el plan avanzado, el sistema SHALL proponer, para el proveedor elegido, sus insumos con stock por debajo del mínimo, con una cantidad igual al stock deseado menos el actual y el último precio como estimado.

#### Scenario: CP-10.1 Cantidad sugerida
- **WHEN** la mozzarella tiene 4 kg, mínimo 10 kg, deseado 16 kg y último precio $6.330
- **THEN** se sugieren 12 kg a $6.330, con subtotal $75.960

#### Scenario: S-1 Nada por debajo del mínimo
- **WHEN** el proveedor no tiene insumos con stock bajo
- **THEN** el pedido empieza sin insumos tildados

#### Scenario: Sin stock deseado
- **WHEN** un insumo tiene 4 kg, mínimo 10 kg y ningún stock deseado
- **THEN** se sugieren 6 kg

#### Scenario: Insumo sin precio
- **WHEN** un insumo del pedido no tiene precio
- **THEN** muestra «Sin precio» y el total aclara que no lo incluye

#### Scenario: Desde la alerta
- **WHEN** el usuario toca «Armar pedido» en una alerta de stock bajo
- **THEN** se abre un pedido con el proveedor de ese insumo y el insumo sugerido

### Requirement: PP-3 Armado y borrador
El usuario SHALL poder agregar, quitar y modificar insumos, e indicar la entrega, la forma de pago y las observaciones, que son opcionales. Al guardar, el pedido SHALL quedar en Borrador con su total estimado.

#### Scenario: Guardar borrador
- **WHEN** se toca «Guardar borrador»
- **THEN** el pedido queda en Borrador y aparece en los últimos pedidos del proveedor

#### Scenario: E-1 Cantidad inválida
- **WHEN** una cantidad es cero o negativa
- **THEN** no se guarda y el casillero se marca

#### Scenario: Sin insumos
- **WHEN** no hay ningún insumo tildado
- **THEN** no se puede guardar ni enviar

#### Scenario: Fecha de entrega pasada
- **WHEN** la entrega es anterior a hoy
- **THEN** el sistema responde 400 y no guarda nada

#### Scenario: Eliminar un borrador
- **WHEN** se elimina un borrador
- **THEN** desaparece; uno enviado no se puede eliminar ni modificar

#### Scenario: Insumo en un pedido
- **WHEN** se intenta eliminar un insumo que está en un pedido
- **THEN** el sistema responde 409 y explica por qué

### Requirement: PP-4 Mensaje al proveedor
El sistema SHALL mostrar antes de enviar el mismo mensaje que recibirá el proveedor, con los insumos, las cantidades, el nombre del negocio y, si se cargaron, la entrega, el pago y las observaciones, sin precios.

#### Scenario: Sin datos opcionales
- **WHEN** no se cargaron la entrega, el pago ni las observaciones
- **THEN** el mensaje no los menciona

### Requirement: PP-4 Envío por WhatsApp
El sistema SHALL abrir un enlace wa.me con el mensaje armado y pasar el pedido a Enviado con la fecha y el canal.

#### Scenario: CP-10.2 WhatsApp
- **WHEN** se toca «Enviar por WhatsApp»
- **THEN** se abre el chat del proveedor con el mensaje y el pedido queda Enviado por WhatsApp

#### Scenario: No se mandó
- **WHEN** el usuario toca «No lo mandé» en un pedido enviado por WhatsApp
- **THEN** vuelve a Borrador

### Requirement: PP-4 Envío por correo
El sistema SHALL enviar el pedido al correo del proveedor, con respuesta a quien lo envió, y pasarlo a Enviado solo si el correo salió.

#### Scenario: Correo enviado
- **WHEN** el servicio de correo acepta el mensaje
- **THEN** el pedido queda Enviado por correo con la fecha

#### Scenario: CP-10.4 Falla el correo
- **WHEN** el servicio de correo falla
- **THEN** se muestra «No pudimos enviar el correo. Probá de nuevo o usá WhatsApp.» y el pedido sigue en Borrador

#### Scenario: Doble toque
- **WHEN** el mismo envío llega dos veces
- **THEN** el proveedor recibe un solo correo

#### Scenario: Tope diario
- **WHEN** el negocio ya envió 20 pedidos por correo en el día
- **THEN** el sistema no envía otro y propone WhatsApp

### Requirement: PP-4.1 Datos de contacto
El sistema SHALL pedir el teléfono o el correo del proveedor si falta el del canal elegido.

#### Scenario: CP-10.3 Sin teléfono
- **WHEN** se toca «Enviar por WhatsApp» y el proveedor no tiene teléfono
- **THEN** se pide completarlo y el pedido sigue en Borrador sin perder lo cargado

### Requirement: SG-8 Permisos de los pedidos
El sistema SHALL aceptar pedidos solo del Dueño y del Encargado, en el plan avanzado y con proveedores e insumos del negocio activo.

#### Scenario: CP-11.3 Plan básico
- **WHEN** un negocio en plan básico entra a Proveedores
- **THEN** «Nuevo pedido» aparece bloqueado con la indicación del plan avanzado, la API responde 403 y los pedidos anteriores se pueden consultar

#### Scenario: Cocinero (CP-11)
- **WHEN** el Cocinero pide ver o crear un pedido
- **THEN** el sistema responde 403

#### Scenario: Otro negocio (CP-12)
- **WHEN** el pedido, el proveedor o un insumo son de otro negocio
- **THEN** el sistema responde 404
