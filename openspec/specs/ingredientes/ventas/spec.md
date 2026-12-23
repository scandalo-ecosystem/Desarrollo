# ingredientes/ventas Specification

## Purpose

Descontar del stock lo que usa la cocina, a partir de los platos vendidos en el día.

## Requirements

### Requirement: IN-5 Registrar las ventas del día
En el plan avanzado, el sistema SHALL permitir al Dueño y al Encargado anotar cuántas unidades de cada plato se vendieron en un día, y SHALL descontar del stock la cantidad bruta de cada insumo de la receta por cada unidad.

#### Scenario: CU-19 Cierre del día
- **WHEN** hay 12 kg de queso, la receta de la pizza lleva 0,25 kg por porción y se anotan 10 pizzas
- **THEN** quedan 9,5 kg y un movimiento de venta de -2,5 kg con el plato y el día

#### Scenario: Receta de varias porciones
- **WHEN** la receta lleva 2 kg de carne, rinde 4 porciones y se venden 3
- **THEN** se descuentan 1,5 kg

#### Scenario: Se descuenta la cantidad bruta
- **WHEN** la receta lleva 0,250 kg de papas con 20% de merma y se vende 1
- **THEN** se descuentan 0,250 kg

#### Scenario: IN-7 Unidades
- **WHEN** la receta usa 30 g de un insumo que se mide en kg y se venden 10
- **THEN** se descuentan 0,3 kg

#### Scenario: Varios platos con el mismo insumo
- **WHEN** se guardan juntas ventas de pizza y de milanesa, y las dos llevan queso
- **THEN** el queso descuenta las dos, con un movimiento por plato

#### Scenario: Cantidad inválida
- **WHEN** se escribe un número negativo o con decimales
- **THEN** no se guarda nada y el casillero se marca como inválido

#### Scenario: Falla a mitad de camino
- **WHEN** falla el guardado
- **THEN** no cambia ninguna venta ni ningún stock

### Requirement: IN-5 Total del día y correcciones
La cantidad anotada SHALL ser el total del día de cada plato, y al cambiarla el sistema SHALL mover solo la diferencia.

#### Scenario: Se vuelve a cargar a la noche
- **WHEN** al mediodía se anotaron 10 pizzas y a la noche se cambia el total por 25
- **THEN** se descuentan los insumos de 15

#### Scenario: Corregir un error
- **WHEN** se anotaron 100 pizzas en lugar de 10 y se corrige el total
- **THEN** vuelve al stock lo de 90, y los dos movimientos quedan a la vista

#### Scenario: Llevar a cero
- **WHEN** la receta cambió después de anotar 5 pizzas y el total se lleva a 0
- **THEN** vuelve exactamente lo que esa venta había descontado

#### Scenario: Otra persona lo cambió
- **WHEN** el total de un plato cambió desde que se abrió la pantalla
- **THEN** el sistema responde 409, no guarda nada y muestra el total vigente

#### Scenario: Doble envío
- **WHEN** la misma carga llega dos veces
- **THEN** se descuenta una sola vez

### Requirement: IN-5 Día de la venta
El sistema SHALL proponer el día de hoy y SHALL permitir elegir hasta 7 días atrás.

#### Scenario: Cierre después de medianoche
- **WHEN** a la 1:00 se elige el día anterior y se guardan las ventas
- **THEN** quedan con la fecha de ese día

#### Scenario: Fuera de rango
- **WHEN** llega una venta con fecha futura o de hace más de 7 días
- **THEN** el sistema responde 400 y no guarda nada

### Requirement: PC-1 Platos que se ofrecen
La pantalla SHALL ofrecer los platos activos, y los inactivos solo si ya tienen ventas ese día.

#### Scenario: Plato inactivo
- **WHEN** un plato salió de la carta y no tiene ventas ese día
- **THEN** no aparece

#### Scenario: Sin receta
- **WHEN** se anota la venta de un plato sin insumos
- **THEN** se guarda con el aviso «Sin receta: no descuenta stock.»

### Requirement: IN-5 Avisos al guardar
Después de guardar, el sistema SHALL nombrar los insumos que quedaron en negativo y los que no se descontaron por no tener stock registrado.

#### Scenario: Queda en negativo
- **WHEN** hay 1 kg de queso y las ventas usan 2,5 kg
- **THEN** se guarda, el stock queda en -1,5 kg y se nombra el queso

#### Scenario: Insumo sin registrar
- **WHEN** la receta usa orégano, que está «Sin registrar»
- **THEN** la venta se guarda, el orégano sigue «Sin registrar» y se lo nombra

#### Scenario: AN-1 Stock bajo
- **WHEN** las ventas dejan un insumo debajo de su mínimo
- **THEN** aparece la alerta «Stock bajo»

### Requirement: SG-8 Permisos de las ventas
El sistema SHALL aceptar ventas solo del Dueño y del Encargado, en el plan avanzado y sobre platos del negocio activo.

#### Scenario: Cocinero (CP-11)
- **WHEN** el Cocinero intenta ver o registrar ventas
- **THEN** el sistema responde 403 y la web no muestra el botón

#### Scenario: Plan básico
- **WHEN** el negocio pasó al básico
- **THEN** las ventas que ya tenía se pueden ver, y registrar una responde 403

#### Scenario: Otro negocio (CP-12)
- **WHEN** el plato es de otro negocio
- **THEN** el sistema responde 404
