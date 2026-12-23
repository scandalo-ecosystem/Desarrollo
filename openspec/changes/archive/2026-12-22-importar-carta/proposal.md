# Propuesta: importar-carta

## Why

Cargar a mano todos los platos de la carta desanima a empezar. Con una foto o un PDF del menú, Scandalo lee los nombres y los precios, el Dueño los revisa y los platos se crean juntos; después solo falta completar cada receta. Iteración 4 (Platos y costeo), cambio 5 de 5. Cubre CU-24 y PC-6. No tiene un CP propio.

## What Changes

- **Subir la carta** (Manual 8.5): desde «Importar desde imagen» en el Menú (Figma 09) o eligiendo «Menú» al cargar un comprobante (Figma 05).
- **Lectura:** la hace el mismo servicio que lee las facturas, por la misma cola. A la IA va solo el texto.
- **Revisión:** una lista con nombre, categoría y precio de cada plato, para corregir, quitar o agregar. Lo dudoso queda marcado.
- **Confirmación:** crea todos los platos con su precio de carta y sin receta, o ninguno si algo está mal.

**Puntos a confirmar (la especificación no los fija y Figma no dibuja la revisión):**
1. **Solo el Dueño.** CU-24 y el Manual lo dan al Dueño, que además es el único que fija precios de carta. El Encargado no ve la opción.
2. **Platos que ya existen.** Aparecen marcados «Ya lo tenés» y no se importan ni cambian de precio. Alternativa: actualizarles el precio; PC-6 solo habla de crear, y un error de lectura pisaría precios buenos.
3. **Categoría.** PC-6 pide nombre y precio. Propuesta: que la IA también sugiera la categoría según los títulos de la carta («Entradas», «Postres»). Sin eso, todos quedarían en «Otros» para acomodar de a uno.
4. **Varios precios por plato** (chica y grande, copa y botella). Un plato por cada precio: «Muzzarella (chica)» y «Muzzarella (grande)», porque tendrán recetas distintas.
5. **Plato sin precio legible.** Se puede importar igual y queda «Sin precio», como los que se crean a mano.
6. **Un archivo por vez**, de hasta 5 páginas si es PDF, y una sola carta en curso por negocio. Si el menú son varias fotos, se importan de a una; los repetidos se detectan solos.
7. **El archivo se borra** al confirmar o descartar. No es un comprobante y no hace falta guardarlo.

**Queda afuera:** leer descripciones o ingredientes para armar la receta; fotos de los platos; actualizar precios de platos existentes; guardar una revisión a medias (si se sale, avisa que se pierden los cambios, pero la lectura sigue disponible).

**Para tener en cuenta:**
- El lector corre en la PC del usuario: con la PC apagada, la carta queda «En proceso». Al publicar hay que actualizarlo.
- El modelo gratuito actual solo puede recibir cartas **ficticias**. Para las reales hace falta DeepSeek con saldo, igual que con las facturas.

## Capabilities

### New Capabilities
- `platos/importar-carta`: importación de la carta desde una foto o un PDF, con revisión.

### Modified Capabilities
Ninguna. La carga de facturas y remitos sigue igual.

## Impact

- **ocr:** la cola toma también las tareas de tipo `MENU`, con sus propias instrucciones para la IA. Rama nueva desde `main`.
- **backend:** módulo `pc`. Sin migración: `TAREAS_OCR` ya admite `MENU` y el rol del lector ya tiene permiso.
- **web:** pantalla nueva de importación, botón en el Menú y opción en la carga de Facturas.
- **Pruebas:** pytest, JUnit, Vitest y Playwright.
