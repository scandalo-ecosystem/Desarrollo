## ADDED Requirements

### Requirement: AN-1 Alerta de stock bajo
En el plan avanzado, cuando el stock de un insumo queda por debajo de su mínimo, por un movimiento o por un cambio del mínimo, el sistema SHALL generar una alerta de advertencia, con una sola abierta por insumo.

#### Scenario: Límites
- **WHEN** con mínimo 10 kg el stock queda en 10 kg o en 9,999 kg
- **THEN** no hay alerta o hay una de advertencia, respectivamente

#### Scenario: Texto
- **WHEN** quedan 4 kg de queso mozzarella y el mínimo es 10 kg
- **THEN** la alerta dice «Stock bajo: Queso mozzarella» y «Quedan 4 kg y el mínimo es 10 kg.»

#### Scenario: Sigue bajo
- **WHEN** el stock vuelve a cambiar y sigue debajo del mínimo
- **THEN** se actualiza el texto de la misma alerta, sin volver a marcarla sin leer

#### Scenario: Se repone
- **WHEN** una compra lleva el stock al mínimo o más, o se baja o se quita el mínimo
- **THEN** la alerta queda resuelta

#### Scenario: Insumo sin registrar o sin mínimo
- **WHEN** el insumo no tiene movimientos o no tiene mínimo
- **THEN** no se genera alerta

#### Scenario: Plan básico
- **WHEN** el negocio pasa al plan básico
- **THEN** sus alertas de stock abiertas quedan resueltas y no se generan nuevas
