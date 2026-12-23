# Propuesta: consultar-recetas

## Why

El Cocinero necesita la receta de cada plato para prepararlo siempre igual, pero no tiene que ver costos ni precios. Hoy el Menú le dice «Las recetas para la cocina todavía no están disponibles». Iteración 4 (Platos y costeo), cambio 4 de 5. Cubre CU-25, PC-7, CP-11.1 y CP-11.2.

## What Changes

- **Menú del Cocinero:** la lista de platos con foto y categoría, buscador y categorías. Sin costo, precio, margen ni botones para crear, duplicar o editar.
- **Receta:** foto, nombre, para cuántas porciones rinde y los insumos con su cantidad. Pensada para el celular, que es lo que hay en la cocina.
- **Backend:** al Cocinero, los platos le llegan sin ningún costo ni precio. No alcanza con esconderlos en la pantalla.
- Dueño y Encargado siguen viendo lo mismo que hoy.

**Puntos a confirmar (la especificación no los fija y Figma no dibuja estas pantallas):**
1. **Solo platos activos.** El Cocinero no ve los que salieron de la carta.
2. **Merma.** Si un insumo la tiene, se muestran la cantidad que se toma y la que queda limpia: «0,250 kg · limpio: 0,200 kg». No es un dato de costos y en la cocina sirve.
3. **Insumos por orden alfabético.** En el escandallo van del que más cuesta al que menos; con ese orden, el Cocinero podría deducir qué es lo más caro.
4. **Platos sin receta.** Aparecen en la lista con «Sin receta», para que se note que falta cargarla.

**Queda afuera:** instrucciones de preparación, que no están en el modelo de datos; calcular la receta para otra cantidad de porciones; imprimirla; registrar mermas (CU-20, iteración 6).

**Para tener en cuenta:** todavía no se puede invitar a un Cocinero (SG-6, iteración 6). Hasta entonces esto se prueba en local, cambiando el rol en la base de prueba.

## Capabilities

### New Capabilities
- `platos/recetas`: consulta de recetas para la cocina, sin costos ni precios.

### Modified Capabilities
Ninguna. Crear, modificar, duplicar y eliminar platos sigue vedado al Cocinero.

## Impact

- **backend:** consultas de `pc`. Sin migración.
- **web:** Menú y una pantalla nueva de receta.
- **Pruebas:** JUnit, Vitest y Playwright.
