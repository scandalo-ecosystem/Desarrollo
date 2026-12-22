# ingesta/carga-manual Specification

## Purpose

Registro de facturas y remitos completando un formulario, cuando no hay archivo o no se pudo leer.

## Requirements

### Requirement: ID-4 Carga manual
El sistema SHALL permitir al Dueño y al Encargado registrar una factura o un remito completando un formulario, sin archivo, con los mismos controles y efectos que un comprobante leído.

#### Scenario: Factura a mano
- **WHEN** el Encargado carga la factura A-0001 de un proveedor activo, con 25 kg de harina a $ 980 y total $ 24.500, y toca «Confirmar factura»
- **THEN** queda «Confirmado» con origen «Manual», la harina pasa a $ 980 por kg y el historial guarda ese precio con su factura

#### Scenario: Remito a mano
- **WHEN** carga y confirma un remito sin total ni precios
- **THEN** queda «Confirmado» y ningún precio cambia

#### Scenario: Borrador
- **WHEN** completa solo el proveedor y toca «Guardar borrador»
- **THEN** el comprobante queda «Por revisar», se puede seguir después y ningún precio cambió

#### Scenario: Salir sin guardar
- **WHEN** abre el formulario y sale sin guardar
- **THEN** no queda ningún comprobante en la lista

#### Scenario: Datos incompletos
- **WHEN** intenta confirmar sin proveedor, número, fecha o ítems, o una factura sin total
- **THEN** no se guarda nada y el sistema indica qué falta

#### Scenario: ID-3.1 Repetido
- **WHEN** confirma una factura con el mismo proveedor y número que otra confirmada
- **THEN** aparece «Este comprobante ya fue cargado el dd/mm/aaaa», no se confirma y no queda un comprobante nuevo

#### Scenario: ID-3.2 Total con impuestos
- **WHEN** los ítems suman $ 1.000 y el total es $ 1.210
- **THEN** aparece el aviso con la diferencia de $ 210, aclara «Puede ser el IVA u otros impuestos.» y se puede confirmar

### Requirement: ID-2.2 Completar a mano un comprobante con error
El sistema SHALL ofrecer la carga manual en los comprobantes «Con error», conservando su archivo.

#### Scenario: CP-04.4 Lectura fallida
- **WHEN** un comprobante quedó «Con error» y el usuario toca «Cargar a mano»
- **THEN** ve el archivo que subió al lado del formulario vacío, con el tipo que había elegido

#### Scenario: ID-2.1 No parecía una factura
- **WHEN** completa y confirma uno marcado «No parece una factura ni un remito»
- **THEN** ese mismo comprobante queda «Confirmado», sin el mensaje de error y con su archivo

#### Scenario: Salir sin guardar
- **WHEN** abre uno «Con error» y sale sin guardar
- **THEN** sigue «Con error»

### Requirement: ID-4 Permisos de la carga manual
El sistema SHALL aceptar la carga manual solo del Dueño y del Encargado del negocio activo.

#### Scenario: Cocinero
- **WHEN** un Cocinero intenta cargar un comprobante a mano
- **THEN** el sistema responde 403 y no guarda nada

#### Scenario: CP-12.1 Otro negocio
- **WHEN** la carga usa un proveedor o un insumo de otro negocio
- **THEN** el sistema responde 404 y no guarda nada
