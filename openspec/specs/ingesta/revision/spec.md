# ingesta/revision Specification

## Purpose

Control y confirmación de los comprobantes leídos: de los datos propuestos a los precios de los insumos.

## Requirements

### Requirement: ID-3 Revisión de los datos leídos
El sistema SHALL mostrar al Dueño y al Encargado el comprobante «Por revisar» junto a los datos leídos, resaltar los dudosos y permitir corregirlos. Ningún dato SHALL modificar costos antes de confirmar.

#### Scenario: Abrir para revisar
- **WHEN** el Encargado abre un comprobante «Por revisar» con un ítem dudoso
- **THEN** ve la imagen, los datos y ese ítem resaltado

#### Scenario: Guardar borrador
- **WHEN** corrige datos y toca «Guardar borrador»
- **THEN** los encuentra al volver, el comprobante sigue «Por revisar» y ningún precio cambió

#### Scenario: CP-12.1 Otro negocio o rol
- **WHEN** lo pide un usuario de otro negocio o un Cocinero
- **THEN** el sistema responde 404 o 403, respectivamente

### Requirement: ID-3 Vincular ítems a insumos
El sistema SHALL sugerir un insumo para cada ítem según las compras anteriores al mismo proveedor y el nombre, y SHALL permitir elegir otro, crear uno nuevo o dejar el ítem afuera.

#### Scenario: Sugerencia por nombre
- **WHEN** el ítem dice «ARROZ LARGO FINO 1 KG» y existe el insumo Arroz (kg)
- **THEN** aparece elegido, con «Coincide con tu insumo»

#### Scenario: Sugerencia por compra anterior
- **WHEN** el proveedor ya facturó «ACE. GIR. PREMIUM» y se vinculó a Aceite de girasol
- **THEN** la próxima vez aparece elegido Aceite de girasol

#### Scenario: CP-05.4 Ítem sin vincular
- **WHEN** un ítem no tiene insumo
- **THEN** dice «Sin vincular: revisar» y no se puede confirmar hasta vincularlo, crear el insumo o dejarlo afuera

#### Scenario: Unidades que no se convierten
- **WHEN** el ítem está en unidades y el insumo elegido se mide en kg
- **THEN** no se puede confirmar hasta corregir la cantidad y la unidad

### Requirement: ID-3 Confirmar en una sola operación
Al confirmar, el sistema SHALL registrar juntos el comprobante, el historial y el costo de los insumos (solo con facturas) y los insumos que provee el proveedor. Si algo falla, no SHALL quedar nada guardado.

#### Scenario: CP-05.1 Factura con cuatro ítems
- **WHEN** se confirma la factura MM-002154 de Mayorista Central por $ 32.150, con harina, aceite, arroz y sal vinculados
- **THEN** queda «Confirmado», los cuatro insumos toman su precio nuevo (harina, $ 980 por kg), el historial suma cuatro precios y los cuatro figuran entre los insumos del proveedor

#### Scenario: Aviso previo
- **WHEN** la harina cuesta $ 960 y la factura la trae a $ 980
- **THEN** antes de confirmar se lee «Harina 000 pasa de $ 960 a $ 980 por kg (+2,1%)»

#### Scenario: IN-7 Unidad distinta
- **WHEN** la factura trae 0,5 kg a $ 1.780 por kg y el insumo se mide en gramos
- **THEN** su precio queda en $ 1,78 por g

#### Scenario: Insumo repetido
- **WHEN** la factura trae 10 kg de harina a $ 900 y 30 kg a $ 1.000
- **THEN** su precio queda en $ 975 por kg

#### Scenario: Remito
- **WHEN** se confirma un remito sin total
- **THEN** queda «Confirmado» y ningún precio cambia

#### Scenario: Falla a mitad de camino
- **WHEN** falla el guardado del último insumo
- **THEN** el comprobante sigue «Por revisar» y ningún precio cambió

### Requirement: ID-3.1 Comprobante repetido
El sistema SHALL rechazar la confirmación de un comprobante con el mismo proveedor, tipo y número que otro confirmado.

#### Scenario: CP-05.2 Repetido
- **WHEN** se confirma otra factura MM-002154 del mismo proveedor
- **THEN** aparece «Este comprobante ya fue cargado el dd/mm/aaaa» y no se confirma

#### Scenario: Dos confirmaciones a la vez
- **WHEN** dos usuarios confirman al mismo tiempo dos copias de la misma factura
- **THEN** se confirma una sola

### Requirement: ID-3.2 Total que no coincide
El sistema SHALL avisar cuando el total no coincide con la suma de los ítems más los impuestos leídos, sin impedir la confirmación.

#### Scenario: CP-05.3 Diferencia
- **WHEN** los ítems suman $ 31.000 y el total es $ 32.150
- **THEN** aparece un aviso con la diferencia y se puede confirmar

### Requirement: PP-1 Proveedor desde la revisión
El sistema SHALL permitir crear el proveedor con los datos leídos cuando su CUIT no está registrado.

#### Scenario: Proveedor nuevo
- **WHEN** el CUIT leído no es de ningún proveedor
- **THEN** se ofrece crearlo con la razón social y el CUIT ya completos
