# platos/precio-de-carta Specification

## Purpose

Precio al que se vende cada plato, el margen que deja y la simulación de otro precio antes de aplicarlo.

## Requirements

### Requirement: PC-3 Margen real
El sistema SHALL calcular el margen real = (precio de carta − costo por porción) ÷ precio de carta y el food cost = costo por porción ÷ precio de carta, con aritmética decimal exacta y redondeo final a dos decimales. En pantalla SHALL mostrarlos con un decimal.

#### Scenario: Margen de la milanesa (CP-08.3)
- **WHEN** la milanesa napolitana cuesta $ 3.820 por porción y su precio de carta es $ 12.500
- **THEN** el margen real es 69,44% y el food cost es 30,56%
- **AND** la pantalla muestra 69,4% y «Objetivo 65%: en rango»

#### Scenario: Plato sin costo o sin precio
- **WHEN** el plato no tiene precio de carta, no tiene receta o figura «Costo incompleto»
- **THEN** no se muestra un margen

#### Scenario: Precio menor que el costo
- **WHEN** un plato que cuesta $ 1.000 se vende a $ 800
- **THEN** el margen real es −25,00% y se muestra en rojo

### Requirement: PC-5 Fijación del precio de carta
El sistema SHALL permitir que solo el Dueño adopte el precio sugerido como precio de carta o fije otro, mayor que cero, y SHALL mostrar el margen real resultante y la fecha del último cambio.

#### Scenario: Aplicar un precio
- **WHEN** el Dueño escribe $ 13.500 y toca «Aplicar precio de carta»
- **THEN** el precio de carta pasa a $ 13.500, con la fecha de hoy en «Actualizado», y el margen real a 71,7%

#### Scenario: Adoptar el sugerido
- **WHEN** el Dueño toca «Usar el sugerido»
- **THEN** el casillero se completa con el precio sugerido
- **AND** el precio de carta no cambia hasta tocar «Aplicar precio de carta»

#### Scenario: Precio inválido
- **WHEN** se aplica un precio de $ 0, negativo o mal escrito
- **THEN** el campo se marca como inválido con «El precio tiene que ser mayor que cero.» y no se guarda

#### Scenario: Encargado
- **WHEN** el Encargado abre un plato
- **THEN** ve el precio de carta y el margen real, sin el simulador
- **AND** si intenta fijar el precio, el sistema responde 403

#### Scenario: Plato de otro negocio (CP-12)
- **WHEN** se fija el precio de un plato de otro negocio
- **THEN** el sistema responde 404

#### Scenario: Receta con cambios sin guardar
- **WHEN** la receta tiene cambios pendientes y se toca «Aplicar precio de carta»
- **THEN** la pantalla pide guardarlos antes y el precio no cambia

#### Scenario: Guardar la receta no toca el precio
- **WHEN** el Encargado guarda cambios en un plato con precio de carta
- **THEN** el precio y su fecha quedan como estaban

#### Scenario: Historial
- **WHEN** cambia el precio de carta de un plato con costo
- **THEN** queda registrado con el costo por porción, el margen real y la fecha
- **AND** si se aplica el mismo precio, no se agrega otro registro

### Requirement: PC-5 Simulación del precio
El sistema SHALL mostrar al Dueño, sin guardar, el margen y el food cost que tendría el plato con otro precio de carta y su diferencia con los actuales.

#### Scenario: Simular un precio (CP-08.4)
- **WHEN** la milanesa se vende a $ 12.500 y el Dueño escribe $ 13.500 en «Nuevo precio de carta»
- **THEN** ve margen 71,7%, «+2,3 pts» y food cost 28,3% (hoy 30,6%)
- **AND** el precio de carta sigue en $ 12.500

#### Scenario: Primer precio
- **WHEN** el plato todavía no tiene precio de carta
- **THEN** el simulador muestra el margen y el food cost, sin compararlos

#### Scenario: Plato sin costo
- **WHEN** el plato no tiene receta o figura «Costo incompleto»
- **THEN** el Dueño puede aplicar el precio, y la pantalla aclara que el margen se verá cuando esté el costo

### Requirement: PC-5 Margen en el Menú
El sistema SHALL mostrar en cada tarjeta el costo, el precio de carta y el margen real, en verde si llega al margen objetivo, en naranja si queda hasta 10 puntos por debajo y en rojo si queda más de 10 puntos por debajo.

#### Scenario: Cortes de color
- **WHEN** el margen objetivo es 65% y los márgenes reales son 65,00%, 64,99%, 55,00% y 54,99%
- **THEN** se ven en verde, naranja, naranja y rojo

#### Scenario: Plato sin precio
- **WHEN** el plato no tiene precio de carta
- **THEN** la tarjeta muestra «Sin precio» y ningún margen

### Requirement: PC-5 Platos con menor y mayor margen
El sistema SHALL destacar en el Menú hasta tres platos activos con menor margen real y hasta tres con mayor margen real, sin repetir un plato en los dos paneles.

#### Scenario: Más de seis platos
- **WHEN** hay ocho platos activos con margen
- **THEN** cada panel muestra tres, ordenados desde el extremo

#### Scenario: Pocos platos
- **WHEN** hay tres platos activos con margen
- **THEN** los dos de menor margen van en un panel y el restante en el otro

#### Scenario: Inactivos y sin margen
- **WHEN** un plato está inactivo, o no tiene precio o costo
- **THEN** no aparece en los paneles

#### Scenario: Ver todos
- **WHEN** se toca «Ver todos» en «Platos con menor margen»
- **THEN** la lista muestra los platos activos con margen, de menor a mayor, y permite volver al orden habitual
