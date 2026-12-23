# platos/escandallo Specification

## Purpose

Platos de la carta con su receta, su costo y el precio sugerido que respeta el margen objetivo.

## Requirements

### Requirement: PC-1 Alta y edición de platos
El sistema SHALL permitir al Dueño y al Encargado dar de alta y modificar platos con nombre (obligatorio, hasta 120 caracteres), categoría (entradas, platos principales, guarniciones, postres, bebidas u otros), rendimiento en porciones (entero mayor que cero), margen objetivo (entre 0% y 95%) y estado activo o inactivo. Si no se elige una categoría, SHALL quedar en otros. Solo el Dueño SHALL poder fijar el margen objetivo; sin uno indicado, el plato SHALL nacer con 65%.

#### Scenario: Plato sin ingredientes (CU-21 E-2)
- **WHEN** el Encargado guarda «Flan casero», Postres, 8 porciones, sin insumos
- **THEN** el plato queda activo, con margen objetivo 65%
- **AND** figura sin costo ni precio sugerido

#### Scenario: Márgenes en el límite (CP-07.1)
- **WHEN** el Dueño guarda un plato con margen objetivo 0% y otro con 95%
- **THEN** los dos se aceptan

#### Scenario: Márgenes fuera de rango (CP-07.2)
- **WHEN** el Dueño guarda un plato con margen objetivo −1% o 95,01%
- **THEN** el campo se marca como inválido con «El margen tiene que estar entre 0% y 95%.» y no se guarda

#### Scenario: Rendimiento cero (CP-07.6)
- **WHEN** se guarda un plato con 0 porciones
- **THEN** el campo se marca como inválido con «Las porciones tienen que ser 1 o más.» y no se guarda

#### Scenario: El Encargado cambia el margen
- **WHEN** el Encargado manda un margen distinto del que tiene el plato
- **THEN** el sistema responde 403 y no guarda
- **AND** la pantalla le muestra el margen sin permitir editarlo

#### Scenario: Nombre repetido
- **WHEN** ya existe «Risotto de hongos» y se crea «risotto de hongos» en el mismo negocio
- **THEN** el sistema responde 409 con «Ya tenés un plato con ese nombre.»
- **AND** otro negocio sí puede crear el suyo

#### Scenario: Plato inactivo
- **WHEN** se marca un plato como inactivo
- **THEN** conserva su receta y su historial de costos y figura como «Inactivo»

#### Scenario: Cocinero
- **WHEN** el Cocinero crea, modifica o elimina un plato
- **THEN** el sistema responde 403

#### Scenario: Plato de otro negocio (CP-12)
- **WHEN** se abre, modifica, duplica o elimina un plato de otro negocio, o se usa en una receta un insumo de otro negocio
- **THEN** el sistema responde 404

### Requirement: PC-2 Receta del plato
El sistema SHALL permitir armar la receta agregando ingredientes con su cantidad bruta (mayor que cero), su unidad y el porcentaje de merma (entre 0% y 99%), y SHALL mostrar el costo de cada ítem mientras se carga, sin guardar.

#### Scenario: Costo mientras se carga
- **WHEN** se agrega carne vacuna a $ 8.400 por kg y se escribe 0,200 kg
- **THEN** la pantalla muestra $ 1.680 en ese renglón y actualiza el costo del plato, antes de guardar

#### Scenario: Mermas en el límite (CP-07.3)
- **WHEN** se guardan ítems con merma 0% y 99%
- **THEN** se aceptan

#### Scenario: Merma del 100% (CP-07.4)
- **WHEN** se escribe una merma de 100%
- **THEN** el campo se marca como inválido con «La merma tiene que estar entre 0% y 99%.» y no se guarda

#### Scenario: Cantidad mínima (CP-07.5)
- **WHEN** se guarda un ítem con cantidad 0,001
- **THEN** se acepta
- **AND** con cantidad 0 el campo se marca como inválido con «La cantidad tiene que ser mayor que cero.»

#### Scenario: Insumo inexistente (CU-21 S-1)
- **WHEN** el insumo buscado no existe y se elige crearlo
- **THEN** se crea en el momento y queda agregado a la receta, sin perder lo cargado

#### Scenario: Unidad de otra magnitud
- **WHEN** se carga en litros un insumo que se compra por kilo
- **THEN** el sistema responde 400 y no guarda
- **AND** la pantalla solo ofrece las unidades convertibles

#### Scenario: Salir sin guardar
- **WHEN** hay cambios sin guardar y se sale de la pantalla
- **THEN** la web pide confirmar antes de perderlos

### Requirement: PC-3 Cálculo del costo y del precio sugerido
El sistema SHALL calcular, con aritmética decimal exacta y redondeo final a dos decimales: costo del ítem = cantidad bruta × costo unitario vigente; costo del plato = suma de los ítems; costo por porción = costo del plato ÷ rendimiento; precio sugerido = costo por porción ÷ (1 − margen objetivo); cantidad neta = cantidad bruta × (1 − merma), como dato informativo.

#### Scenario: Milanesa napolitana (CP-08.1)
- **WHEN** se guarda la milanesa napolitana con sus nueve ingredientes de la pantalla 10 y rendimiento 1
- **THEN** el costo del plato es $ 3.820,00

#### Scenario: Precio sugerido (CP-08.2)
- **WHEN** ese plato tiene margen objetivo 65%
- **THEN** el precio sugerido es $ 10.914,29

#### Scenario: Merma informativa (CP-08.6)
- **WHEN** la receta lleva 0,250 kg de papas a $ 1.600 por kg con 20% de merma
- **THEN** la cantidad neta es 0,200 kg y el costo del ítem es $ 400,00

#### Scenario: Varias porciones
- **WHEN** una receta cuesta $ 1.000 y rinde 3 porciones, con margen objetivo 65%
- **THEN** el costo por porción es $ 333,33 y el precio sugerido es $ 952,38

#### Scenario: Insumo sin precio
- **WHEN** un insumo de la receta figura «Sin precio»
- **THEN** el plato se guarda y figura «Costo incompleto», sin costo ni precio sugerido
- **AND** la pantalla marca ese insumo

#### Scenario: Historial del costo
- **WHEN** se guarda un plato con el costo completo y cambió su costo por porción
- **THEN** queda registrado el costo nuevo con su fecha
- **AND** si el costo no cambió, no se agrega otro registro

### Requirement: IN-7 Conversión de unidades en la receta
El sistema SHALL convertir automáticamente entre g y kg y entre ml y L cuando la unidad de la receta difiere de la del ingrediente.

#### Scenario: Gramos de un insumo por kilo (CP-08.5)
- **WHEN** la receta lleva 200 g de carne y el ingrediente está en kg a $ 8.400
- **THEN** el costo del ítem es $ 1.680,00

### Requirement: PC-1 Foto del plato
El sistema SHALL permitir agregar, cambiar y quitar una foto del plato, opcional, JPG o PNG de hasta 10 MB, y SHALL mostrarla solo a usuarios del negocio.

#### Scenario: Foto válida
- **WHEN** se elige una foto JPG o PNG de hasta 10 MB
- **THEN** se ve en la tarjeta y en el escandallo del plato

#### Scenario: Archivo no admitido
- **WHEN** se elige un PDF, un archivo de más de 10 MB o uno que no es una imagen aunque su nombre termine en .jpg
- **THEN** el sistema lo rechaza con «La foto debe ser JPG o PNG de hasta 10 MB.» y el plato conserva la que tenía

#### Scenario: Storage no disponible
- **WHEN** el almacenamiento de archivos no responde
- **THEN** los platos se listan y se editan igual, sin la foto

### Requirement: PC-1 Duplicado de platos
El sistema SHALL permitir copiar un plato con su receta, su categoría, sus porciones y su margen objetivo, sin su foto ni su precio de carta.

#### Scenario: Primera y segunda copia
- **WHEN** se duplica dos veces «Milanesa napolitana»
- **THEN** quedan «Milanesa napolitana (copia)» y «Milanesa napolitana (copia 2)», activas y con la misma receta
- **AND** cambiar una copia no modifica el original

### Requirement: PC-1 Eliminación de platos
El sistema SHALL permitir eliminar un plato que no tenga ventas registradas, junto con su receta, su historial de costos y su foto, después de confirmarlo.

#### Scenario: Plato sin ventas
- **WHEN** se elimina un plato y se confirma el aviso
- **THEN** desaparece del menú y sus insumos quedan como estaban

#### Scenario: Plato con ventas
- **WHEN** se elimina un plato con ventas registradas
- **THEN** el sistema responde 409 con «No se puede eliminar porque tiene ventas registradas. Podés marcarlo como inactivo.»

### Requirement: PC-1 Consulta de platos
El sistema SHALL listar los platos del negocio activo por nombre, con búsqueda, filtro por categoría y por estado, y paginado.

#### Scenario: Búsqueda y filtros
- **WHEN** se busca «salmon» con la categoría Platos principales y el estado Activos
- **THEN** aparece «Salmón grillado» si está activo, y no los platos de otras categorías

#### Scenario: Sin resultados
- **WHEN** ningún plato coincide
- **THEN** la pantalla muestra «No encontramos platos con esa búsqueda.»

#### Scenario: Negocio sin platos
- **WHEN** el negocio todavía no tiene platos
- **THEN** la pantalla muestra «Todavía no cargaste platos.» y el botón para crear el primero
