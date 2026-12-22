# proveedores/gestion Specification

## Purpose

Proveedores de cada negocio: sus datos de contacto, qué insumos se le compran a cada uno y sus compras recientes.

## Requirements

### Requirement: PP-1 Alta y edición de proveedores
El sistema SHALL permitir al Dueño y al Encargado dar de alta y modificar proveedores con razón social (hasta 150 caracteres), CUIT, teléfono de WhatsApp, correo para pedidos, rubro (hasta 60) y observaciones (hasta 300). La razón social y el CUIT SHALL ser obligatorios, y el CUIT no SHALL repetirse en el negocio.

#### Scenario: Alta con los datos mínimos
- **WHEN** el Encargado carga una razón social y un CUIT válido
- **THEN** el proveedor queda activo y elegido en la lista, con «Sin correo» y «—» en WhatsApp

#### Scenario: Datos obligatorios
- **WHEN** falta la razón social
- **THEN** el sistema muestra «Escribí la razón social.» y no guarda

#### Scenario: CUIT inválido
- **WHEN** el CUIT falta o su dígito verificador no corresponde
- **THEN** el sistema muestra «El CUIT no es válido. Revisá los 11 números.» y no guarda

#### Scenario: CUIT repetido
- **WHEN** ya hay un proveedor con ese CUIT, activo o inactivo
- **THEN** el sistema muestra «Ya tenés un proveedor con ese CUIT: {razón social}.» y no guarda

#### Scenario: El mismo CUIT en otro negocio
- **WHEN** otro negocio ya tiene un proveedor con ese CUIT
- **THEN** el proveedor se guarda igual

#### Scenario: Formas de escribir el teléfono
- **WHEN** se escribe «011 15 5555-1234», «+54 9 11 5555-1234» o «11 5555-1234»
- **THEN** los tres se guardan como el mismo número y el detalle muestra «+54 11 5555-1234»

#### Scenario: Teléfono o correo inválido
- **WHEN** el teléfono no tiene 10 números con el código de área, o el correo no tiene formato de correo
- **THEN** el sistema muestra «Escribí el teléfono con código de área, por ejemplo 11 5555-1234.» o «Escribí un correo válido.» y no guarda

### Requirement: PP-1 Desactivar y eliminar proveedores
El sistema SHALL permitir desactivar y volver a activar un proveedor. Un proveedor con comprobantes o pedidos no SHALL eliminarse.

#### Scenario: Desactivar
- **WHEN** el usuario confirma «Desactivar»
- **THEN** el proveedor pasa a «Inactivo», deja de verse con el filtro «Activos» y conserva sus datos, insumos y comprobantes
- **AND** el detalle ofrece «Activar»

#### Scenario: Eliminar una carga equivocada
- **WHEN** el usuario confirma eliminar un proveedor sin comprobantes ni pedidos
- **THEN** el proveedor se borra y los insumos siguen existiendo

#### Scenario: Proveedor con comprobantes
- **WHEN** se pide eliminar un proveedor con comprobantes o pedidos
- **THEN** el sistema responde 409 con «Un proveedor con comprobantes o pedidos no se elimina: desactivalo.»
- **AND** la pantalla no ofrece «Eliminar»

### Requirement: PP-1 Lista de proveedores
El sistema SHALL listar los proveedores por razón social, con CUIT, WhatsApp, cantidad de insumos, última compra y estado, buscarlos por razón social o CUIT y filtrarlos por estado (Activos, Inactivos o Todos; al entrar, Activos).

#### Scenario: Búsqueda
- **WHEN** se busca «lacteos» o «30712345»
- **THEN** aparece «Lácteos del Sur S.R.L.», sin importar tildes, mayúsculas ni guiones

#### Scenario: Totales
- **WHEN** hay 6 proveedores y 5 están activos
- **THEN** debajo de la lista dice «6 proveedores · 5 activos»

#### Scenario: Lista vacía
- **WHEN** el negocio no tiene proveedores
- **THEN** la pantalla muestra «Todavía no tenés proveedores.» y el botón «+ Nuevo proveedor»

#### Scenario: Celular
- **WHEN** se elige un proveedor en una pantalla de 360 px
- **THEN** el detalle ocupa la pantalla, sin desplazamiento horizontal, y «Atrás» vuelve a la lista

### Requirement: PP-2 Ingredientes por proveedor
El sistema SHALL registrar qué ingredientes provee cada proveedor y permitir editar esa relación.

#### Scenario: Editar los insumos
- **WHEN** el usuario tilda «Manteca» y «Ricota», destilda «Crema de leche» y guarda
- **THEN** el detalle muestra los insumos tildados y la lista actualiza la cantidad

#### Scenario: Un insumo con varios proveedores
- **WHEN** dos proveedores venden el mismo insumo
- **THEN** el insumo figura en los dos

#### Scenario: Insumo de otro negocio
- **WHEN** se intenta asociar un insumo de otro negocio
- **THEN** el sistema responde 404 y no cambia nada

### Requirement: PP-1 Compras recientes por proveedor
El sistema SHALL mostrar los 3 últimos comprobantes confirmados del proveedor elegido y los 5 proveedores con más compras en facturas confirmadas de los últimos 30 días.

#### Scenario: Compras del último mes
- **WHEN** un proveedor tiene dos facturas confirmadas de $ 100.000 y $ 64.200 en el período, un remito y una factura anulada
- **THEN** su barra dice $ 164.200

#### Scenario: Remito sin importe
- **WHEN** entre los últimos comprobantes hay un remito con total cero
- **THEN** dice «Sin importe»

#### Scenario: Sin compras
- **WHEN** no hay facturas confirmadas en el período
- **THEN** la pantalla muestra «Cuando confirmes facturas, acá vas a ver cuánto le compraste a cada proveedor.»

### Requirement: PP-1 Acceso a proveedores por rol y negocio
El sistema SHALL permitir Proveedores solo al Dueño y al Encargado, en los dos planes, y solo con datos del negocio activo.

#### Scenario: Cocinero
- **WHEN** un Cocinero pide proveedores
- **THEN** el sistema responde 403 y el menú no muestra la sección

#### Scenario: CP-12 Proveedor de otro negocio
- **WHEN** se consulta, modifica, desactiva o elimina un proveedor de otro negocio
- **THEN** el sistema responde 404

#### Scenario: Accesos en el celular
- **WHEN** el Encargado abre el selector de negocio en el celular
- **THEN** encuentra también los accesos a Insumos y Proveedores
