# ingredientes/gestion Specification

## Purpose

Insumos de cada negocio con su categoría, su unidad y su costo vigente, que usan los comprobantes, las recetas y los pedidos.

## Requirements

### Requirement: IN-1 Alta y edición de ingredientes
El sistema SHALL permitir al Dueño y al Encargado dar de alta y modificar ingredientes con nombre (obligatorio, hasta 120 caracteres), categoría (de base o propia del negocio), unidad de medida (kg, g, L, ml o unidad), costo unitario opcional y, en el plan avanzado, stock mínimo y stock deseado. Si no se elige una categoría, SHALL quedar en otros.

#### Scenario: Alta con precio
- **WHEN** el Encargado crea «Queso mozzarella», Lácteos, kg, $ 6.330
- **THEN** el insumo aparece en la lista con ese precio
- **AND** su historial tiene un renglón de $ 6.330 con origen AJUSTE_MANUAL y el usuario que lo cargó

#### Scenario: Alta sin categoría ni precio
- **WHEN** se crea «Perejil» en unidad, sin categoría ni precio
- **THEN** queda en Otros, figura «Sin precio» y no tiene historial

#### Scenario: Datos inválidos
- **WHEN** se guarda sin nombre, sin unidad o con precio 0 o negativo
- **THEN** el sistema responde 400 y no guarda
- **AND** la pantalla muestra «Escribí el nombre del insumo.», «Elegí la unidad.» o «El precio tiene que ser mayor que cero.»

#### Scenario: Nombre repetido
- **WHEN** ya existe «Limón» y se crea «limon» en el mismo negocio
- **THEN** el sistema responde 409 con «Ya tenés un insumo con ese nombre.»
- **AND** otro negocio sí puede crear su «Limón»

#### Scenario: Cambio de unidad
- **WHEN** se cambia la unidad de un insumo que tiene precios o está en una receta o en un pedido
- **THEN** el sistema responde 409 con «No se puede cambiar la unidad porque el insumo ya tiene precios o está en una receta o en un pedido.»

#### Scenario: Stock en el plan avanzado
- **WHEN** en el plan avanzado se cargan stock mínimo 5 y stock deseado 3
- **THEN** el sistema responde 400 con «El stock deseado no puede ser menor que el mínimo.»

#### Scenario: Stock en el plan básico
- **WHEN** en el plan básico llega una solicitud con stock mínimo o deseado
- **THEN** el sistema responde 403 y la pantalla no muestra esos campos

#### Scenario: Categorías de base
- **WHEN** se abre la lista de categorías
- **THEN** ofrece Carnes, Pescados y mariscos, Fiambres, Lácteos, Huevos, Frutas y verduras, Harinas y pastas, Especias y condimentos, Aceites, Almacén, Bebidas, las propias del negocio y Otros

#### Scenario: Categoría propia
- **WHEN** se elige «Nueva categoría…» y se escribe «Frutos secos»
- **THEN** el insumo queda en esa categoría y el negocio la puede volver a elegir y filtrar
- **AND** otro negocio no la ve

#### Scenario: Categoría que ya existe
- **WHEN** se escribe «FRUTOS SECOS» o «especias y CONDIMENTOS»
- **THEN** se usa la que ya existe, sin distinguir mayúsculas ni acentos

#### Scenario: Categoría inválida
- **WHEN** el nombre está vacío o pasa los 40 caracteres
- **THEN** no se guarda y se ve «Escribí el nombre de la categoría.» o «El nombre de la categoría puede tener hasta 40 caracteres.»

### Requirement: IN-1 Eliminación de ingredientes
El sistema SHALL permitir eliminar un ingrediente que no esté en ningún plato ni tenga compras registradas. Si está en algún plato, SHALL avisar en cuáles.

#### Scenario: Insumo en una receta
- **WHEN** se elimina un insumo usado en «Milanesa napolitana» y «Pizza mozzarella»
- **THEN** el sistema responde 409 con «No se puede eliminar porque está en estos platos: Milanesa napolitana, Pizza mozzarella.»

#### Scenario: Insumo con compras
- **WHEN** se elimina un insumo que figura en un comprobante
- **THEN** el sistema responde 409 con «No se puede eliminar porque tiene compras registradas.»

#### Scenario: Insumo sin uso
- **WHEN** se elimina un insumo que solo tiene ajustes manuales y se confirma el aviso
- **THEN** desaparece de la lista junto con esos ajustes

### Requirement: IN-1 Consulta de ingredientes
El sistema SHALL listar los ingredientes del negocio activo por nombre, con búsqueda, filtro por categoría y paginado. El Cocinero SHALL recibirlos sin costos.

#### Scenario: Búsqueda y filtro
- **WHEN** se busca «limon» con la categoría Verduras
- **THEN** aparece «Limón» y no los insumos de otras categorías

#### Scenario: Sin resultados
- **WHEN** ningún insumo coincide
- **THEN** la pantalla muestra «No encontramos insumos con esa búsqueda.»

#### Scenario: Negocio sin insumos
- **WHEN** el negocio todavía no tiene insumos
- **THEN** la pantalla muestra «Todavía no cargaste insumos.» y el botón «Nuevo insumo»

#### Scenario: Cocinero
- **WHEN** un Cocinero pide la lista
- **THEN** la respuesta no trae precios y la pantalla no muestra botones para crear, editar, eliminar ni actualizar precios
- **AND** si intenta cualquiera de esas acciones, el sistema responde 403

#### Scenario: Insumo de otro negocio
- **WHEN** se edita o elimina un insumo de otro negocio, o se incluye en una actualización de precios
- **THEN** el sistema responde 404 y no cambia nada

### Requirement: IN-2 Ajuste manual del costo unitario
El sistema SHALL permitir al Dueño y al Encargado modificar a mano el costo unitario de uno o varios ingredientes. Cada cambio SHALL quedar en el historial como ajuste manual, con el usuario y la fecha.

#### Scenario: Varios precios juntos
- **WHEN** se cambian la harina de $ 980 a $ 1.050 y el arroz de $ 1.320 a $ 1.400, y se guarda
- **THEN** los dos quedan con su precio nuevo y un renglón cada uno en el historial, con origen AJUSTE_MANUAL

#### Scenario: Precio sin cambios
- **WHEN** se guarda un insumo con el mismo precio que tenía
- **THEN** el historial no suma ningún renglón

#### Scenario: Un precio inválido entre varios
- **WHEN** uno de los precios enviados es 0 o negativo
- **THEN** el sistema responde 400 y no cambia ninguno

### Requirement: IN-7 Conversión de unidades
El sistema SHALL convertir automáticamente entre g y kg y entre ml y L, con decimales exactos, y SHALL rechazar la conversión entre unidades que no son compatibles.

#### Scenario: Cantidades
- **WHEN** se convierten 250 g a kg y 1,5 L a ml
- **THEN** el resultado es 0,250 kg y 1500 ml

#### Scenario: Precios
- **WHEN** un insumo cuesta $ 8.400 por kg y se pide su precio por gramo
- **THEN** el resultado es $ 8,40

#### Scenario: Unidades incompatibles
- **WHEN** se intenta convertir kg a L o a unidad
- **THEN** el sistema rechaza la conversión
