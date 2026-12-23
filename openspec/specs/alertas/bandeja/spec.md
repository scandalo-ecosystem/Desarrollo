# alertas/bandeja Specification

## Purpose

Bandeja donde el Dueño y el Encargado ven qué necesita atención, van a corregirlo y lo dan por resuelto.

## Requirements

### Requirement: AN-2 Bandeja de alertas
El sistema SHALL listar las alertas del negocio sin resolver, primero las críticas y, dentro de cada severidad, las más nuevas. La severidad se muestra como Alta, Media o Baja.

#### Scenario: Orden y acceso directo
- **WHEN** hay una alerta crítica de margen de ayer y una de advertencia de precio de hoy
- **THEN** aparece primero la de margen, con «Ver escandallo», y después la de precio, con «Ver platos afectados»

#### Scenario: Platos afectados
- **WHEN** se toca «Ver platos afectados» en la alerta del queso
- **THEN** se abre el Menú solo con los platos que usan queso, y se puede quitar ese filtro

#### Scenario: Filtros
- **WHEN** se elige Sin leer, Alta, Media, Baja, Resueltas o un tipo de alerta
- **THEN** la lista muestra solo esas, y cada filtro de estado y severidad indica cuántas hay

#### Scenario: Sin alertas (E-1)
- **WHEN** no hay alertas sin resolver
- **THEN** se ve «No tenés alertas pendientes.»

### Requirement: AN-2 Marcar alertas
El sistema SHALL permitir marcar una alerta como leída o como resuelta, y todas como leídas. La marca SHALL valer para todo el negocio.

#### Scenario: Resolver
- **WHEN** se marca una alerta como resuelta
- **THEN** sale de la lista y queda en «Resueltas»

#### Scenario: Abrir
- **WHEN** se toca su acceso directo
- **THEN** queda leída

#### Scenario: Marcar todas leídas (S-2)
- **WHEN** el Encargado toca «Marcar todas leídas»
- **THEN** quedan leídas las que él puede ver, y las de margen siguen como estaban

### Requirement: AN-5 Alertas por rol
El Dueño SHALL ver todas las alertas; el Encargado, todas salvo las de margen; el Cocinero, ninguna.

#### Scenario: Alerta de margen (CP-11.4)
- **WHEN** se genera una alerta de margen
- **THEN** la ve el Dueño y no la ven el Encargado ni el Cocinero, tampoco en el contador

#### Scenario: Acceso directo a una alerta ajena
- **WHEN** el Encargado pide marcar una alerta de margen, o alguien pide una de otro negocio
- **THEN** el sistema responde 404

#### Scenario: Cocinero
- **WHEN** el Cocinero pide las alertas
- **THEN** el sistema responde 403

### Requirement: AN-2 Acceso a la revisión desde la alerta
Una alerta de comprobante SHALL llevar a su revisión, y la bandeja SHALL permitir filtrar por ese tipo.

#### Scenario: Revisar
- **WHEN** el Encargado toca «Revisar» en la alerta de una factura leída
- **THEN** se abre la revisión de esa factura y la alerta queda leída

#### Scenario: Con error
- **WHEN** la alerta es de un error de lectura
- **THEN** el botón dice «Cargar a mano» y abre la carga de ese comprobante

#### Scenario: Aviso sin cambiar de pantalla
- **WHEN** termina una lectura mientras se mira Facturas
- **THEN** el número de alertas sin leer se actualiza solo

### Requirement: AN-2 Acceso al insumo desde la alerta de stock
Una alerta de stock bajo SHALL llevar al insumo, y la bandeja SHALL permitir filtrar por ese tipo.

#### Scenario: Ver insumo
- **WHEN** el Encargado toca «Ver insumo» en «Stock bajo: Queso mozzarella»
- **THEN** se abre el queso, con su stock y sus movimientos, y la alerta queda leída
