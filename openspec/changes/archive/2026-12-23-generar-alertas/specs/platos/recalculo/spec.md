## ADDED Requirements

### Requirement: AN-1 Aviso previo de la alerta de margen
Antes de confirmar un comprobante que recalcula platos, el sistema SHALL avisar que puede generarse una alerta.

#### Scenario: Hay platos afectados
- **WHEN** la factura cambia precios que usan 2 platos
- **THEN** el aviso agrega «Si alguno queda debajo del margen objetivo, se genera una alerta.»
