## ADDED Requirements

### Requirement: AN-2 Aviso de alertas sin leer en el menú
La web SHALL indicar en el menú lateral y en el celular cuántas alertas sin leer hay en el negocio activo, y SHALL ocultar esa sección al Cocinero.

#### Scenario: Con alertas sin leer
- **WHEN** hay 4 alertas sin leer
- **THEN** «Reportes y alertas» muestra un 4, y en el celular lo muestran «Alertas» y la campana de arriba

#### Scenario: Todas leídas
- **WHEN** no quedan alertas sin leer
- **THEN** no se ve ningún número

#### Scenario: Cambio de negocio
- **WHEN** se elige otro negocio
- **THEN** el número es el de ese negocio

#### Scenario: Cocinero
- **WHEN** ingresa un Cocinero
- **THEN** no ve la sección de alertas ni la campana
