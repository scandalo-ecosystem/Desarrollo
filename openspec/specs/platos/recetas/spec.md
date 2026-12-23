# platos/recetas Specification

## Purpose

Recetas para la cocina: el Cocinero ve qué lleva cada plato y cuánto, sin costos ni precios.

## Requirements

### Requirement: PC-7 Lista de recetas
El sistema SHALL mostrar al Cocinero los platos activos del negocio por nombre, con foto y categoría, búsqueda, filtro por categoría y paginado, sin costos, precios ni márgenes.

#### Scenario: Menú del Cocinero
- **WHEN** el Cocinero abre el Menú
- **THEN** ve los platos activos con su foto y categoría
- **AND** no ve costo, precio, margen ni las opciones para crear, duplicar o importar platos

#### Scenario: Plato sin receta
- **WHEN** un plato activo no tiene insumos cargados
- **THEN** figura en la lista con «Sin receta»

#### Scenario: Orden por margen
- **WHEN** el Cocinero pide a la API los platos ordenados por margen
- **THEN** recibe 403

### Requirement: PC-7 Receta de un plato
El sistema SHALL mostrar al Cocinero los insumos de cada receta con su cantidad y unidad, por orden alfabético, y cuántas porciones rinde, sin costos ni precios.

#### Scenario: Abrir una receta (CP-11.1)
- **WHEN** el Cocinero abre la milanesa napolitana
- **THEN** ve para cuántas porciones es y cada insumo con su cantidad y unidad
- **AND** no ve costos, precios, márgenes ni opciones para editar

#### Scenario: Pedido directo a la API (CP-11.2)
- **WHEN** el Cocinero pide el plato directamente a la API
- **THEN** la respuesta no incluye ningún costo, precio ni margen, tampoco vacíos

#### Scenario: Insumo con merma
- **WHEN** la receta lleva 0,250 kg de papas con 20% de merma
- **THEN** se ven 0,250 kg y 0,200 kg limpios

#### Scenario: Plato inactivo o de otro negocio (CP-12)
- **WHEN** el Cocinero pide un plato inactivo o de otro negocio
- **THEN** recibe 404 y la pantalla dice «No encontramos este plato.»

#### Scenario: Dueño y Encargado
- **WHEN** el Dueño o el Encargado abren el mismo enlace
- **THEN** ven el escandallo completo, como siempre
