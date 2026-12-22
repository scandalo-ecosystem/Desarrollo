# ingredientes/historial Specification

## Purpose

Evolución del precio de cada insumo y resumen de los cambios de los últimos 30 días.

## Requirements

### Requirement: IN-3 Historial de precios de un ingrediente
El sistema SHALL mostrar al Dueño y al Encargado, por ingrediente, la evolución del precio en una tabla y un gráfico, con la variación porcentual respecto del precio anterior y el proveedor de cada compra. Los precios anulados SHALL quedar afuera.

#### Scenario: Tabla con variación
- **WHEN** la harina tuvo $ 980 y después $ 1.050, los dos cargados a mano
- **THEN** la tabla muestra primero $ 1.050 con +7,1% y después $ 980 sin variación
- **AND** los dos dicen «Ajuste manual» en la columna Proveedor

#### Scenario: Compra con factura
- **WHEN** un precio viene de una factura de Mayorista Central
- **THEN** su renglón muestra «Mayorista Central»

#### Scenario: Precio anulado
- **WHEN** se anuló el comprobante de un precio
- **THEN** ese precio no aparece y la variación siguiente se calcula contra el anterior no anulado

#### Scenario: Insumo sin precios
- **WHEN** se abre un insumo que nunca tuvo precio
- **THEN** la pantalla muestra «Este insumo todavía no tiene precios.»

#### Scenario: Cocinero
- **WHEN** un Cocinero pide el historial o el resumen
- **THEN** el sistema responde 403 y la pantalla de Insumos no muestra variaciones ni el panel de resumen

#### Scenario: Insumo de otro negocio
- **WHEN** se pide el historial de un insumo de otro negocio
- **THEN** el sistema responde 404

### Requirement: IN-3 Variación de los últimos 30 días
El sistema SHALL mostrar en la lista la variación entre el precio actual y el que regía hace 30 días. Si en ese momento no había precio, SHALL compararlo con el primero posterior.

#### Scenario: Aumento
- **WHEN** un insumo costaba $ 1.000 hace 40 días, $ 1.100 hace 20 y $ 1.200 hoy
- **THEN** la lista muestra +20,0%

#### Scenario: Baja
- **WHEN** un insumo pasó de $ 2.000 a $ 1.938 dentro del período
- **THEN** la lista muestra -3,1%

#### Scenario: Primer precio dentro del período
- **WHEN** el único precio de un insumo se cargó hace 5 días
- **THEN** la lista muestra 0,0% y el insumo cuenta en «Sin cambios»

#### Scenario: Sin precio nuevo
- **WHEN** el último precio de un insumo tiene más de 30 días o nunca tuvo uno
- **THEN** la lista muestra «—» y el insumo cuenta en «Sin actualizar»

### Requirement: IN-3 Resumen de variaciones
El sistema SHALL resumir cuántos ingredientes aumentaron, disminuyeron, siguen sin cambios o están sin actualizar en los últimos 30 días, con su porcentaje sobre el total, y SHALL listar los 5 de mayor aumento.

#### Scenario: Conteos
- **WHEN** hay 8 insumos: 3 aumentaron, 2 disminuyeron, 2 siguen igual y 1 está sin actualizar
- **THEN** el resumen muestra esos números, el total 8 y porcentajes que suman 100

#### Scenario: Ver todos los aumentos
- **WHEN** se toca «Ver todos los aumentos»
- **THEN** la lista muestra solo los que aumentaron, de mayor a menor
- **AND** ofrece «Ver todos los insumos» para volver

#### Scenario: Sin aumentos
- **WHEN** ningún insumo aumentó en 30 días
- **THEN** el panel muestra «Ningún insumo aumentó en los últimos 30 días.»
