## MODIFIED Requirements

### Requirement: ID-5 Gasto del mes por categoría
El sistema SHALL mostrar cuánto se gastó en el mes: el total de las facturas confirmadas, repartido por categoría de insumo según sus ítems, con las seis mayores a la vista y el resto en «Otros». Lo facturado que no es de ningún insumo SHALL ir aparte como «IVA y otros conceptos».

#### Scenario: Reparto
- **WHEN** una factura de $ 545.233,18 tiene ítems por $ 467.540: carnes $ 156.360, almacén $ 105.860, lácteos $ 96.335, frutas y verduras $ 50.185, aceites $ 31.600 y huevos $ 27.200
- **THEN** el total es $ 545.233,18, se ven las seis categorías e «IVA y otros conceptos» por $ 77.693,18
- **AND** los porcentajes suman 100

#### Scenario: Más de seis categorías
- **WHEN** hay compras en más de seis categorías
- **THEN** las que siguen se suman en «Otros»

#### Scenario: Facturas con descuento
- **WHEN** los ítems suman más que lo facturado
- **THEN** el total sigue siendo lo facturado y se aclara cuánto hay de descuentos

#### Scenario: Lo que no suma
- **WHEN** hay remitos, facturas anuladas o de otro mes
- **THEN** no cuentan
- **AND** un ítem que quedó afuera cuenta en el total, pero en ninguna categoría

#### Scenario: Mes sin compras
- **WHEN** no hay facturas confirmadas en el mes
- **THEN** el panel lo dice
