# Propuesta: fijar-precio-de-carta

## Why

El escandallo ya dice cuánto cuesta un plato y a cuánto convendría venderlo. Falta compararlo con el precio al que se vende de verdad: ahí se ve si el plato deja el margen buscado. Iteración 4 (Platos y costeo), cambio 2 de 5. Cubre CU-23, PC-5 y el margen real de PC-3; CP-08.3 y CP-08.4.

## What Changes

- **Escandallo** (Figma 10, Manual 8.2 y 8.3): tarjetas «Precio de carta» y «Margen real», y el panel **«Simular precio»**, que muestra el margen y el food cost con otro precio antes de aplicarlo.
- **Menú** (Figma 09, Manual 8): precio y margen en cada tarjeta, con color, y los paneles «Platos con menor margen» y «Platos con mayor margen».
- El historial de costos del plato guarda también el precio de carta y el margen real.

**Puntos a confirmar (la especificación no los fija o se contradice):**
1. **Fecha «Actualizado» del precio de carta.** Figma la muestra, pero no hay columna para guardarla. Propuesta: agregar `PLATOS.precio_carta_at` (migración V11). Sacarla del historial no alcanza: un plato sin receta no tiene historial, y los importados de la carta (cambio 5) nacen así.
2. **Color del margen.** Figma pinta en verde un 64,8% con objetivo 65%, pero CP-09.4 lo considera en riesgo. Propuesta: los mismos cortes que las alertas (AN-1). Verde si llega al objetivo, naranja si le faltan hasta 10 puntos y rojo si le faltan más.
3. **Paneles de menor y mayor margen.** Hasta 3 platos cada uno, solo activos con precio y costo, y sin repetir un plato en los dos. «Ver todos» ordena la lista por margen. Las flechas de Figma no se incluyen: no está dicho qué comparan.
4. **Adoptar el precio sugerido.** PC-5 lo pide y Figma no dibuja cómo. Propuesta: un botón «Usar el sugerido» en el simulador, que completa el casillero; después se puede redondear y se aplica con el mismo botón.
5. **Encargado.** Ve el precio de carta y el margen real, sin el simulador: la tabla 6.1 le da solo consulta.
6. **Cambios sin guardar.** «Aplicar precio de carta» guarda en el momento solo el precio. Si la receta tiene cambios pendientes, pide guardarlos antes, para no fijar un precio mirando un costo que no quedó guardado. En un plato nuevo, el simulador aparece después del primer guardado.
7. **Precio menor que el costo.** Se acepta, con el margen negativo en rojo: puede ser una promoción.

**Queda afuera:** recalcular los platos al cambiar un precio y la variación de 30 días (cambio 3); alertas de margen en riesgo (iteración 5); food cost promedio del Dashboard (iteración 6); quitar el precio de un plato que ya lo tiene, que la especificación no pide.

## Capabilities

### New Capabilities
- `platos/precio-de-carta`: precio de carta, margen real, simulador y platos con menor y mayor margen.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** módulo `pc` y migración V11, con una columna nueva que admite vacío.
- **web:** pantallas Menú y escandallo.
- **Pruebas:** JUnit, Vitest y Playwright.
