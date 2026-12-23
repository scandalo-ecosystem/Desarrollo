## MODIFIED Requirements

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
