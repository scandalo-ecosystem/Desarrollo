# reportes/dashboard Specification

## Purpose

Primera pantalla del Dueño y del Encargado: muestra de un vistazo los costos, los márgenes y lo que necesita atención en el negocio.

## Requirements

### Requirement: RD-1 Indicadores del negocio
El sistema SHALL mostrar el costo promedio por plato, el food cost promedio, el precio promedio de venta y la cantidad de platos analizados, cada uno con su variación respecto de hace 30 días. Un plato se analiza si está activo y tiene costo y precio de carta; todos pesan igual.

#### Scenario: Promedios
- **WHEN** hay un plato con costo $ 3.000 y precio $ 10.000, y otro con costo $ 5.000 y precio $ 12.500
- **THEN** se ven costo promedio $ 4.000, food cost promedio 35%, precio promedio $ 11.250 y 2 platos analizados

#### Scenario: Variación
- **WHEN** hace 30 días esos platos costaban $ 2.500 y $ 5.500 con los mismos precios
- **THEN** el costo promedio muestra 0% y el food cost promedio muestra «+0,5 pts»

#### Scenario: Sin datos anteriores
- **WHEN** el negocio cargó su primer plato hace una semana
- **THEN** los indicadores se ven con «Sin datos del mes anterior»

#### Scenario: Platos que no cuentan
- **WHEN** un plato está inactivo o no tiene costo o precio de carta
- **THEN** no entra en ningún indicador

#### Scenario: Ir al detalle
- **WHEN** el usuario toca un indicador de platos
- **THEN** se abre el Menú

### Requirement: RD-1 Evolución del costo de insumos
El sistema SHALL mostrar, en gráfico y en tabla, la variación porcentual promedio de los precios de los insumos desde el comienzo del período elegido: 30 días por defecto, 90 días, 6 meses o 12 meses.

#### Scenario: Aumento promedio
- **WHEN** en el período un insumo subió 10% y otro no cambió
- **THEN** el gráfico termina en +5%

#### Scenario: Precio anulado
- **WHEN** se anuló la factura que había subido un precio
- **THEN** ese aumento no aparece

#### Scenario: Cambiar el período
- **WHEN** el usuario elige 90 días
- **THEN** cambia el gráfico y los indicadores siguen comparados con hace 30 días

### Requirement: RD-1 Alertas y mejores márgenes
El sistema SHALL mostrar las tres alertas más nuevas sin resolver que el rol puede ver y hasta cuatro platos con mejor margen, con accesos a la pantalla afectada, a la bandeja y al Menú.

#### Scenario: Alertas del Encargado
- **WHEN** el Encargado abre el dashboard y la alerta más nueva es de margen
- **THEN** no la ve y aparecen las siguientes

#### Scenario: No se marcan leídas
- **WHEN** el usuario abre el dashboard con alertas sin leer
- **THEN** siguen sin leer

#### Scenario: Mejores márgenes
- **WHEN** hay seis platos analizados
- **THEN** se ven los cuatro de mayor margen, de mayor a menor, con costo, precio y margen

### Requirement: RD-1 Recomendaciones
El sistema SHALL recomendar al Dueño el precio que lleva a su margen objetivo a cada plato que está por debajo, y avisar al Dueño y al Encargado qué insumos aumentaron desde el umbral del negocio en 30 días y cuántos platos activos afectan.

#### Scenario: Precio recomendado
- **WHEN** un plato cuesta $ 4.560 por porción, se vende a $ 14.000 y su margen objetivo es 70%
- **THEN** el Dueño ve que con $ 15.200 llega al 70%, y «Ver simulación» abre el simulador con ese precio sin guardarlo

#### Scenario: Insumo que aumentó
- **WHEN** el queso subió 14% y se usa en 6 platos activos
- **THEN** se ve el aumento y los 6 platos afectados, y «Revisar platos» abre el Menú con esos platos

#### Scenario: Encargado
- **WHEN** el Encargado abre el dashboard
- **THEN** ve los insumos que aumentaron y no ve recomendaciones de precio

#### Scenario: Nada para recomendar
- **WHEN** todos los platos están en su objetivo y ningún insumo aumentó
- **THEN** se lee que no hay recomendaciones por ahora

### Requirement: RD-1 Stock bajo
En el plan avanzado, el sistema SHALL mostrar cuántos insumos tienen el stock por debajo de su mínimo.

#### Scenario: Plan avanzado
- **WHEN** hay tres insumos debajo del mínimo
- **THEN** se ve «3» y al tocarlo se abre Insumos solo con esos tres

#### Scenario: Plan básico
- **WHEN** el negocio tiene el plan básico
- **THEN** el indicador no aparece y la API no lo informa

### Requirement: CU-29 Acceso y negocio sin datos
El sistema SHALL mostrar el dashboard al Dueño y al Encargado solo con los datos del negocio activo, y los primeros pasos si todavía no hay datos.

#### Scenario: Negocio sin datos
- **WHEN** el negocio no tiene insumos ni platos
- **THEN** se ofrecen cargar un comprobante y crear un plato

#### Scenario: Insumos sin platos
- **WHEN** hay insumos con precio y ningún plato
- **THEN** se ven el gráfico y las alertas, y se invita a crear el primer plato

#### Scenario: Cocinero
- **WHEN** ingresa un Cocinero
- **THEN** llega al Menú con las recetas, y la API del dashboard le responde 403

#### Scenario: Otro negocio
- **WHEN** alguien pide el dashboard de un negocio al que no pertenece
- **THEN** recibe 403
