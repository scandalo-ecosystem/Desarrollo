## MODIFIED Requirements

### Requirement: IN-4 Stock actual
En el plan avanzado, el sistema SHALL mostrar el stock actual de cada insumo en su unidad, y SHALL actualizarlo con cada movimiento guardando el stock resultante.

#### Scenario: Lista de insumos
- **WHEN** el Encargado abre Insumos y hay 7 kg de queso, con mínimo 10 kg
- **THEN** ve «7 kg» marcado como stock bajo, y puede filtrar la lista por «Stock bajo»

#### Scenario: Sin movimientos
- **WHEN** un insumo no tiene ningún movimiento
- **THEN** su stock dice «Sin registrar» y no cuenta como stock bajo

#### Scenario: Stock negativo
- **WHEN** los movimientos dejan un insumo en -2 kg
- **THEN** se ve «-2 kg» en rojo, con «Revisá el stock: quedó en negativo.»

#### Scenario: Cocinero (CP-11)
- **WHEN** el Cocinero abre Insumos
- **THEN** ve el stock de cada uno, sin precios, y en cada insumo puede «Registrar merma» y «Hacer recuento», pero no editarlo ni eliminarlo
