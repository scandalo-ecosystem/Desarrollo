## ADDED Requirements

### Requirement: AN-1 Alerta de comprobante por revisar
Cuando termina la lectura de una factura o un remito, el sistema SHALL generar una alerta informativa, y de advertencia si hubo un error o si a una factura no se le pudo leer el total. Estas alertas SHALL estar siempre activas.

#### Scenario: Lectura terminada
- **WHEN** termina la lectura de la factura MM-002154 de Mayorista Central, con 4 ítems y 1 dudoso
- **THEN** hay una alerta Baja «Factura MM-002154 lista para revisar» que dice «Mayorista Central. 4 ítems leídos, 1 dudoso.»

#### Scenario: Factura sin total
- **WHEN** se lee una factura y no se encuentra el total
- **THEN** la alerta es Media y dice «No se pudo leer el total: revisala antes de confirmar.»

#### Scenario: Error de lectura (ID-2.2)
- **WHEN** la lectura falla en el tercer intento
- **THEN** hay una alerta Media «No pudimos leer un comprobante»
- **AND** en los dos primeros intentos no se avisa

#### Scenario: No es un comprobante (ID-2.1)
- **WHEN** el archivo no es una factura ni un remito
- **THEN** hay una alerta Media que lo dice

#### Scenario: Sin repetidas
- **WHEN** el mismo comprobante se vuelve a leer
- **THEN** sigue habiendo una sola alerta abierta

#### Scenario: Carta importada
- **WHEN** termina la lectura de una carta
- **THEN** no se genera alerta

### Requirement: AN-1 Cierre de la alerta de comprobante
El sistema SHALL resolver la alerta de un comprobante cuando deja de necesitar atención, en la misma operación.

#### Scenario: Se confirma
- **WHEN** se confirma el comprobante
- **THEN** su alerta queda resuelta

#### Scenario: Se carga a mano
- **WHEN** se guarda a mano un comprobante que tenía un error de lectura
- **THEN** la alerta del error queda resuelta

#### Scenario: Borrador
- **WHEN** se guarda como borrador un comprobante que se había leído bien
- **THEN** su alerta sigue abierta

#### Scenario: Se descarta
- **WHEN** se descarta el comprobante
- **THEN** su alerta se elimina
