# reportes/compras Specification

## Purpose

Reporte del plan avanzado que resume lo comprado a cada proveedor en un período.

## Requirements

### Requirement: RD-3 Compras por proveedor
El sistema SHALL resumir, para el período elegido, lo comprado a cada proveedor: monto, cantidad de facturas, insumos comprados y variación de precios, en gráfico y en tabla, de mayor a menor monto. Cuentan las facturas confirmadas, por su fecha de emisión.

#### Scenario: Resumen
- **WHEN** en el mes hay dos facturas confirmadas de Lácteos del Sur por $ 120.000 y $ 80.000
- **THEN** el proveedor figura con $ 200.000 y 2 facturas

#### Scenario: Lo que no cuenta
- **WHEN** hay además una factura anulada, una sin confirmar y un remito
- **THEN** el monto y las cantidades no cambian

#### Scenario: Mismo total que «Gasto del mes»
- **WHEN** el período es el mes actual
- **THEN** la suma de los proveedores coincide con el total de «Gasto del mes» de Facturas

#### Scenario: CP-12 Otro negocio
- **WHEN** se pide el detalle de un proveedor de otro negocio
- **THEN** responde 404

### Requirement: RD-3 Detalle de un proveedor
El sistema SHALL mostrar, por cada insumo comprado a un proveedor, la cantidad en la unidad del insumo, el monto y la variación de precio.

#### Scenario: Unidades distintas
- **WHEN** se compraron 2 kg y 500 g del mismo insumo
- **THEN** la cantidad es 2,5 kg

#### Scenario: IVA y otros conceptos
- **WHEN** las facturas suman $ 200.000 y sus insumos $ 165.000
- **THEN** el detalle cierra con «IVA y otros conceptos» por $ 35.000

### Requirement: RD-3 Variación de precios del proveedor
El sistema SHALL comparar el último precio que el proveedor cobró por cada insumo en el período con el último anterior al período y, si no hay, con el primero del período. La variación del proveedor SHALL ser el promedio de sus insumos con variación, todos con el mismo peso.

#### Scenario: Promedio
- **WHEN** un insumo subió 10% y otro no cambió
- **THEN** el proveedor muestra «+5,0%»

#### Scenario: Otro proveedor
- **WHEN** el mismo insumo se compró más caro a otro proveedor
- **THEN** ese precio no cambia la variación del primero

#### Scenario: Una sola compra
- **WHEN** un insumo se compró una única vez a ese proveedor
- **THEN** su variación es «—» y no entra en el promedio
