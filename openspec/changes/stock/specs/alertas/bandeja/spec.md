## ADDED Requirements

### Requirement: AN-2 Acceso al insumo desde la alerta de stock
Una alerta de stock bajo SHALL llevar al insumo, y la bandeja SHALL permitir filtrar por ese tipo.

#### Scenario: Ver insumo
- **WHEN** el Encargado toca «Ver insumo» en «Stock bajo: Queso mozzarella»
- **THEN** se abre el queso, con su stock y sus movimientos, y la alerta queda leída
