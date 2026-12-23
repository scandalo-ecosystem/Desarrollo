# platos/recalculo Specification

## Purpose

Platos siempre al día: cuando cambia el precio de un insumo se actualizan solos todos los que lo usan.

## Requirements

### Requirement: PC-4 Recálculo automático de los platos
Cuando cambia el costo de uno o más ingredientes, el sistema SHALL recalcular el costo, el precio sugerido y el margen real de todos los platos del negocio que los usan, activos e inactivos, en la misma operación. El precio de carta no SHALL cambiar.

#### Scenario: Ejemplo de Dominio
- **WHEN** una pizza cuesta $ 2.949,50, lleva 0,250 kg de queso, tiene margen objetivo 65% y se vende a $ 8.450, y el queso pasa de $ 7.800 a $ 8.000 por kg
- **THEN** la pizza cuesta $ 2.999,50, su precio sugerido es $ 8.570,00 y su margen real, 64,50%
- **AND** el precio de carta sigue en $ 8.450

#### Scenario: Confirmar una factura (CP-05.1)
- **WHEN** se confirma la factura MM-002154, con harina, aceite, arroz y sal
- **THEN** cada plato que usa alguno de los cuatro queda con su costo nuevo, recalculado una sola vez

#### Scenario: Anular una factura (CP-06.1)
- **WHEN** se anula esa factura
- **THEN** los platos vuelven al costo que da el precio anterior de cada insumo

#### Scenario: Insumo que queda sin precio
- **WHEN** al anular, un insumo queda sin precio
- **THEN** sus platos figuran «Costo incompleto», sin precio sugerido ni margen

#### Scenario: Remito o precio igual
- **WHEN** se confirma un remito, o una factura con los mismos precios que ya regían
- **THEN** ningún plato cambia

#### Scenario: Todo o nada
- **WHEN** el recálculo falla
- **THEN** tampoco cambian el precio del insumo ni el estado del comprobante

#### Scenario: Otro negocio (CP-12)
- **WHEN** cambia un precio en un negocio
- **THEN** los platos de los demás negocios quedan como estaban

#### Scenario: Historial
- **WHEN** el recálculo cambia el costo por porción de un plato
- **THEN** quedan registrados el costo, el precio de carta, el margen real y la fecha

### Requirement: RNF-01 Tiempo del recálculo
El sistema SHALL recalcular 200 platos en menos de 5 segundos (R-02).

#### Scenario: Insumo en todos los platos
- **WHEN** cambia el precio de un insumo que usan 200 platos de 10 ingredientes
- **THEN** los 200 quedan al día en menos de 5 segundos

### Requirement: PC-4 Aviso de los platos afectados
Antes de confirmar o anular un comprobante, el sistema SHALL indicar cuántos platos se van a recalcular y nombrar hasta cinco.

#### Scenario: Pocos platos
- **WHEN** la factura cambia el precio de la harina, que usan la milanesa y la pizza
- **THEN** el aviso dice «Se recalculan 2 platos: Milanesa napolitana y Pizza mozzarella.»

#### Scenario: Más de cinco
- **WHEN** los platos afectados son nueve
- **THEN** nombra cinco y termina en «y 4 más»

#### Scenario: Ninguno
- **WHEN** ningún plato usa los insumos que cambian
- **THEN** el aviso no menciona platos

#### Scenario: No se pueden consultar
- **WHEN** falla la consulta de los platos
- **THEN** el aviso dice «Se recalculan los platos que usan estos insumos.» y se puede confirmar igual

### Requirement: PC-4 Variación del costo en 30 días
El sistema SHALL mostrar en el escandallo la variación entre el costo por porción actual y el que regía hace 30 días. Si en ese momento no había costo, SHALL compararlo con el primero posterior.

#### Scenario: Aumento
- **WHEN** el plato costaba $ 2.000 por porción hace 40 días y hoy cuesta $ 2.094
- **THEN** se ve «+4,7% vs. hace 30 días» en rojo

#### Scenario: Baja
- **WHEN** el costo pasó de $ 2.000 a $ 1.900 dentro del período
- **THEN** se ve «-5,0% vs. hace 30 días» en verde

#### Scenario: Sin cambios
- **WHEN** el costo no cambió en 30 días o el plato tiene un solo costo registrado
- **THEN** se ve «Sin cambios en 30 días»

#### Scenario: Plato sin costo
- **WHEN** el plato no tiene costo
- **THEN** no se muestra una variación

### Requirement: AN-1 Aviso previo de la alerta de margen
Antes de confirmar un comprobante que recalcula platos, el sistema SHALL avisar que puede generarse una alerta.

#### Scenario: Hay platos afectados
- **WHEN** la factura cambia precios que usan 2 platos
- **THEN** el aviso agrega «Si alguno queda debajo del margen objetivo, se genera una alerta.»
