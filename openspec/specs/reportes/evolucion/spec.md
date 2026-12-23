# reportes/evolucion Specification

## Purpose

Reportes del plan avanzado que muestran cómo cambiaron el costo y el margen de cada plato y el precio de cada insumo en un período.

## Requirements

### Requirement: RD-2 Costos y márgenes por plato
El sistema SHALL mostrar, para el período elegido, el costo por porción y el margen de cada plato al comienzo y al final, con su variación, y en gráfico la evolución del plato que se elija. La variación del margen SHALL ir en puntos.

#### Scenario: Plato que perdió margen
- **WHEN** en el período el costo de un plato pasó de $ 3.000 a $ 3.600 con precio de carta $ 10.000
- **THEN** la tabla muestra costo +20,0% y margen de 70,0% a 64,0%, «−6,0 pts»

#### Scenario: Ver la evolución
- **WHEN** el usuario elige ese plato
- **THEN** se ven un gráfico del costo y otro del margen, y los mismos valores en una tabla

#### Scenario: Plato nuevo
- **WHEN** el plato se creó a mitad del período
- **THEN** se compara con su primer costo y se ve desde qué fecha

#### Scenario: Plato sin precio de carta
- **WHEN** el plato tiene costo y no tiene precio
- **THEN** se ve su costo, y «—» en el margen

### Requirement: RD-2 Evolución de precios de insumos
El sistema SHALL mostrar, para el período elegido, el precio de cada insumo al comienzo y al final, con su variación, y en gráfico la evolución del insumo que se elija. Los precios anulados SHALL quedar afuera.

#### Scenario: Aumento
- **WHEN** un insumo pasó de $ 8.000 a $ 9.120 por kg
- **THEN** la tabla muestra los dos precios y «+14,0%»

#### Scenario: Factura anulada
- **WHEN** se anuló la factura que había subido un precio
- **THEN** ese aumento no aparece en la tabla ni en el gráfico

### Requirement: RD-2 Elegir el período
El sistema SHALL ofrecer mes actual (por defecto), mes anterior, últimos 6 meses y últimos 12 meses, contados en días de Argentina.

#### Scenario: Mes anterior
- **WHEN** es 23/12/2026 y se elige «Mes anterior»
- **THEN** el reporte va del 01/11/2026 al 30/11/2026, y un precio de diciembre no cuenta

#### Scenario: Período sin datos
- **WHEN** no hay datos en el período elegido
- **THEN** se ve «No hay datos en este período.» en lugar del gráfico y de la tabla

#### Scenario: Período inválido
- **WHEN** llega a la API un período que no está en la lista
- **THEN** responde 400

### Requirement: RD-2 Acceso a los reportes
Los reportes SHALL estar disponibles para el Dueño y el Encargado de un negocio con plan avanzado.

#### Scenario: CP-11 Plan básico
- **WHEN** un negocio con plan básico abre la pestaña «Reportes»
- **THEN** se ve «Plan avanzado» con «Esta función es del plan avanzado. El Dueño puede cambiar el plan del negocio.», y la API responde 403

#### Scenario: CP-11 Cocinero
- **WHEN** el Cocinero pide un reporte a la API
- **THEN** responde 403

#### Scenario: CP-12 Otro negocio
- **WHEN** se pide la evolución de un plato o de un insumo de otro negocio
- **THEN** responde 404

#### Scenario: Volver al plan avanzado
- **WHEN** un negocio pasó al básico y después retoma el avanzado
- **THEN** los reportes incluyen también lo ocurrido mientras tuvo el básico
