## Why

El equipo pidió ajustes antes de la iteración 5, en el chat y en los issues 14 a 24 de `scandalo-web`. El más importante: el total del gasto del mes sumaba solo los ítems, sin IVA, y no coincidía con las facturas.

## What Changes

- **IN-1:** categorías de base nuevas (Fiambres, Harinas y pastas, Especias y condimentos) y categorías propias de cada negocio. Amplía la enumeración de Diseño, por pedido del usuario del 2026-12-22.
- **ID-5 (CU-12):** el total es lo facturado; hasta seis categorías a la vista, y el IVA y otros conceptos aparte.
- **SG-2 (CU-04):** alta de negocio centrada, sin el panel de presentación y con «Volver» o «Cerrar sesión».
- Menú primero en la barra lateral, modo oscuro arriba a la derecha y colores de la marca en «Variación de precios».
- Página pública en `/`.

## Capabilities

### New Capabilities
- `seguridad/pagina-publica`: presentación de Scandalo para quien no ingresó.

### Modified Capabilities
- `ingredientes/gestion`: categorías de base y propias.
- `ingesta/consulta`: total facturado y reparto.
- `seguridad/negocio`: salida del formulario de alta.

## Impact

Migración V12, `GET /ingredientes/categorias`, `GET /comprobantes/gasto` y las pantallas nombradas. Quedan afuera: compartir negocios (issue 23, es SG-6, iteración 6), el texto legal (issue 22, lo redacta el equipo) y los datos de contacto de la página pública.
