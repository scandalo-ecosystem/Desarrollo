# alertas/generacion Specification

## Purpose

Avisar a tiempo cuando un insumo aumenta o un plato queda por debajo de su margen, sin repetir avisos.

## Requirements

### Requirement: AN-1 Alerta de aumento de precio
Cuando el costo de un ingrediente sube respecto del anterior un porcentaje igual o mayor al umbral del negocio (5% por defecto), el sistema SHALL generar una alerta de advertencia, y crítica si sube el triple del umbral o más.

#### Scenario: Límites (CP-09.1 a CP-09.3)
- **WHEN** un insumo sube 4,99%, 5,00% o 15,00%
- **THEN** no hay alerta, hay una de advertencia o hay una crítica, respectivamente

#### Scenario: Texto
- **WHEN** una factura de Lácteos del Sur lleva el queso mozzarella de $ 5.627 a $ 6.330 por kg y lo usan 6 platos
- **THEN** la alerta dice «Queso mozzarella aumentó 12,5%» y «Lácteos del Sur lo facturó a $ 6.330 por kg (antes $ 5.627). Afecta el costo de 6 platos.»

#### Scenario: Ajuste a mano
- **WHEN** el aumento viene de un ajuste manual
- **THEN** la alerta dice «Pasó de $ 5.627 a $ 6.330 por kg. Afecta el costo de 6 platos.»

#### Scenario: Primer precio o remito
- **WHEN** el insumo no tenía precio, o se confirma un remito
- **THEN** no se genera alerta

#### Scenario: Otro aumento
- **WHEN** el insumo tiene una alerta abierta y vuelve a subir por encima del umbral
- **THEN** la misma alerta queda con el aumento nuevo y sin leer

#### Scenario: Baja del precio o factura anulada
- **WHEN** el costo del insumo baja o se anula la factura que lo subió
- **THEN** su alerta queda resuelta y no se genera otra

### Requirement: AN-1 Alerta de margen en riesgo
Cuando cambia el margen real o el objetivo de un plato activo y el real queda por debajo, el sistema SHALL generar una alerta de advertencia, y crítica si queda más de 10 puntos por debajo.

#### Scenario: Límites (CP-09.4 a CP-09.6)
- **WHEN** con objetivo 65% el margen real queda en 64,9%, 55,0% o 54,9%
- **THEN** la alerta es de advertencia, de advertencia o crítica, respectivamente

#### Scenario: Ejemplo de Dominio
- **WHEN** el queso sube 2,6% y la pizza queda con margen 64,5% y objetivo 65%
- **THEN** hay una alerta de margen de advertencia y ninguna de aumento de precio

#### Scenario: Texto
- **WHEN** el salmón grillado queda en 52,7% con objetivo 65%
- **THEN** la alerta dice «Salmón grillado quedó con margen de 52,7%» y «Está 12,3 puntos debajo del margen objetivo de 65%. Revisá el precio de carta o la receta.»

#### Scenario: Precio de carta, objetivo o receta
- **WHEN** el Dueño baja el precio de carta y el plato queda debajo del objetivo
- **THEN** se genera la alerta, igual que si hubiera subido un insumo

#### Scenario: Sigue en riesgo
- **WHEN** el plato ya tiene una alerta abierta y su margen vuelve a cambiar sin alcanzar el objetivo
- **THEN** se actualiza esa alerta
- **AND** vuelve a quedar sin leer solo si pasó de advertencia a crítica

#### Scenario: Vuelve al objetivo
- **WHEN** el margen real alcanza el objetivo, o el plato queda inactivo, sin costo o sin precio de carta
- **THEN** su alerta queda resuelta

#### Scenario: Plato inactivo
- **WHEN** baja el margen de un plato inactivo
- **THEN** no se genera alerta

### Requirement: AN-1 Alertas en la misma operación
El sistema SHALL generar las alertas en la misma operación que las origina y solo para el negocio donde ocurrió.

#### Scenario: Todo o nada
- **WHEN** la operación falla
- **THEN** no cambian ni los precios ni las alertas

#### Scenario: Otro negocio (CP-12)
- **WHEN** cambia un precio en un negocio
- **THEN** los demás negocios no reciben alertas

#### Scenario: Aviso desactivado
- **WHEN** el negocio tiene desactivados los avisos de aumento de precio o de margen
- **THEN** no se generan alertas de ese tipo

#### Scenario: Se elimina el insumo o el plato
- **WHEN** se elimina un insumo o un plato con alertas
- **THEN** sus alertas también se eliminan

### Requirement: AN-1 Alerta de comprobante por revisar
Cuando termina la lectura de una factura o un remito, el sistema SHALL generar una alerta informativa, y de advertencia si hubo un error o si a una factura no se le pudo leer el total. Estas alertas SHALL estar siempre activas.

#### Scenario: Lectura terminada
- **WHEN** termina la lectura de la factura MM-002154 de Mayorista Central, con 4 ítems y 1 dudoso
- **THEN** hay una alerta Baja «Factura MM-002154 lista para revisar» que dice «Mayorista Central. 4 ítems leídos, 1 dudoso.»

#### Scenario: Factura sin total
- **WHEN** se lee una factura y no se encuentra el total
- **THEN** la alerta es Media y dice «No se pudo leer el total: revisala antes de confirmar.»

#### Scenario: Error de lectura (ID-2.2)
- **WHEN** la lectura falla en el tercer intento
- **THEN** hay una alerta Media «No pudimos leer un comprobante»
- **AND** en los dos primeros intentos no se avisa

#### Scenario: No es un comprobante (ID-2.1)
- **WHEN** el archivo no es una factura ni un remito
- **THEN** hay una alerta Media que lo dice

#### Scenario: Sin repetidas
- **WHEN** el mismo comprobante se vuelve a leer
- **THEN** sigue habiendo una sola alerta abierta

#### Scenario: Carta importada
- **WHEN** termina la lectura de una carta
- **THEN** no se genera alerta

### Requirement: AN-1 Cierre de la alerta de comprobante
El sistema SHALL resolver la alerta de un comprobante cuando deja de necesitar atención, en la misma operación.

#### Scenario: Se confirma
- **WHEN** se confirma el comprobante
- **THEN** su alerta queda resuelta

#### Scenario: Se carga a mano
- **WHEN** se guarda a mano un comprobante que tenía un error de lectura
- **THEN** la alerta del error queda resuelta

#### Scenario: Borrador
- **WHEN** se guarda como borrador un comprobante que se había leído bien
- **THEN** su alerta sigue abierta

#### Scenario: Se descarta
- **WHEN** se descarta el comprobante
- **THEN** su alerta se elimina

### Requirement: AN-1 Alerta de stock bajo
En el plan avanzado, cuando el stock de un insumo queda por debajo de su mínimo, por un movimiento o por un cambio del mínimo, el sistema SHALL generar una alerta de advertencia, con una sola abierta por insumo.

#### Scenario: Límites
- **WHEN** con mínimo 10 kg el stock queda en 10 kg o en 9,999 kg
- **THEN** no hay alerta o hay una de advertencia, respectivamente

#### Scenario: Texto
- **WHEN** quedan 4 kg de queso mozzarella y el mínimo es 10 kg
- **THEN** la alerta dice «Stock bajo: Queso mozzarella» y «Quedan 4 kg y el mínimo es 10 kg.»

#### Scenario: Sigue bajo
- **WHEN** el stock vuelve a cambiar y sigue debajo del mínimo
- **THEN** se actualiza el texto de la misma alerta, sin volver a marcarla sin leer

#### Scenario: Se repone
- **WHEN** una compra lleva el stock al mínimo o más, o se baja o se quita el mínimo
- **THEN** la alerta queda resuelta

#### Scenario: Insumo sin registrar o sin mínimo
- **WHEN** el insumo no tiene movimientos o no tiene mínimo
- **THEN** no se genera alerta

#### Scenario: Plan básico
- **WHEN** el negocio pasa al plan básico
- **THEN** sus alertas de stock abiertas quedan resueltas y no se generan nuevas
