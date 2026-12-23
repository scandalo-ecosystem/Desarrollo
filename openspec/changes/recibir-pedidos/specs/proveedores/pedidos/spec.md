## ADDED Requirements

### Requirement: PP-5 Pedido de un comprobante
En el plan avanzado, el sistema SHALL ofrecer en la revisión de un comprobante los pedidos enviados a ese proveedor en los últimos 30 días, y permitir indicar que no corresponde a ninguno.

#### Scenario: Un solo pedido
- **WHEN** el proveedor tiene un solo pedido enviado y comparte algún insumo con el comprobante
- **THEN** la revisión lo trae elegido y el usuario lo puede cambiar

#### Scenario: Varios pedidos
- **WHEN** el proveedor tiene dos pedidos enviados
- **THEN** la revisión los ofrece sin elegir ninguno

#### Scenario: Sin pedidos
- **WHEN** el proveedor no tiene pedidos enviados
- **THEN** la revisión no pregunta nada

### Requirement: PP-5 Recepción del pedido
Al confirmar el remito o la factura de un pedido, el sistema SHALL registrar las cantidades recibidas y pasar el pedido a Completado, en la misma operación que el stock y los precios.

#### Scenario: Recepción
- **WHEN** se confirma un remito vinculado a un pedido enviado
- **THEN** el pedido queda Recibido, con la fecha, lo recibido de cada insumo y el enlace al comprobante

#### Scenario: Otra unidad
- **WHEN** se pidieron 2 kg y el remito dice 1.500 g
- **THEN** se registran 1,5 kg recibidos

#### Scenario: Pedido ya recibido
- **WHEN** otra persona completó o reabrió ese pedido antes de confirmar
- **THEN** el sistema responde 409 y no guarda nada

#### Scenario: Mercadería que ya había entrado
- **WHEN** el usuario indica que la mercadería ya entró con otro comprobante
- **THEN** el pedido se completa y el stock no se suma otra vez

### Requirement: PP-5 Diferencias con lo pedido
El sistema SHALL mostrar, para cada insumo de un pedido recibido, lo pedido, lo recibido y la diferencia.

#### Scenario: Faltante
- **WHEN** se pidieron 12 kg y llegaron 10 kg
- **THEN** muestra «Faltaron 2 kg»

#### Scenario: No vino
- **WHEN** un insumo pedido no está en el comprobante
- **THEN** muestra «No vino» y el pedido queda Recibido

#### Scenario: Fuera del pedido
- **WHEN** el comprobante trae un insumo que no se pidió
- **THEN** aparece como «No lo habías pedido» con su cantidad

### Requirement: PP-5 Anulación de la recepción
Al anular el comprobante de un pedido, el sistema SHALL devolver el pedido a Enviado y borrar lo recibido.

#### Scenario: Anular
- **WHEN** se anula la factura que completó un pedido
- **THEN** el pedido vuelve a Enviado y se puede vincular a otro comprobante

### Requirement: SG-8 Permisos de la recepción
El sistema SHALL aceptar el vínculo solo en el plan avanzado y con un pedido del mismo negocio y proveedor.

#### Scenario: Plan básico (CP-11.3)
- **WHEN** un negocio en plan básico confirma un comprobante
- **THEN** no se le ofrecen pedidos, y si la solicitud trae uno el sistema responde 403

#### Scenario: Otro negocio (CP-12)
- **WHEN** el pedido es de otro negocio o de otro proveedor
- **THEN** el sistema responde 404

### Requirement: SG-7 Pedidos en la descarga
La descarga de la información del negocio SHALL incluir una planilla con sus pedidos y lo pedido y recibido de cada insumo.

#### Scenario: Descargar
- **WHEN** el Dueño descarga la información de un negocio con pedidos
- **THEN** el archivo trae la planilla de pedidos, sin datos de otros negocios
