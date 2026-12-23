# Diseño: armar-escandallo

## Context

Columnas en `docs/especificacion/07b-esquema-de-datos.md`; clases Plato e ItemReceta en la figura 4 de Diseño; secuencia en la figura 10 de Dominio. `Unidad`, `Decimales`, `NegocioActivo` y la rosca de la web ya existen.

## Goals / Non-Goals

**Goals:** un solo lugar para el cálculo (el dominio del backend), listo para que el cambio 3 recalcule con las mismas clases.
**Non-Goals:** precio de carta, margen real, eventos y consulta del Cocinero.

## Decisions

- **Dominio:** `ItemReceta` (cantidad, unidad, merma, precio y unidad del insumo) y `Plato` (rendimiento, margen e ítems) calculan sin base ni Spring. Se redondea solo el resultado, `HALF_UP` a 2 decimales (PC-3): el costo del plato se suma sin redondear, así que puede diferir en centavos de la suma de los renglones a la vista. Las divisiones usan `DECIMAL128`.
- **Costo mientras se carga:** la figura 10 deja el paso 5 en la web, pero la web no calcula costos. `POST /platos/calculo` recibe la receta en edición y devuelve los costos sin guardar; la web lo llama con una pausa corta y descarta las respuestas viejas. Alternativa descartada: repetir la cuenta en TypeScript, con el riesgo de que dé distinto.
- **API:** `GET /platos?buscar=&categoria=&estado=&pagina=&tamano=`, `GET /platos/{id}`, `POST /platos`, `PUT /platos/{id}` (plato y receta completos en una transacción), `DELETE /platos/{id}`, `POST /platos/{id}/duplicar`, `PUT` y `DELETE /platos/{id}/foto`. Todas exigen Encargado; el Cocinero recibe 403 hasta el cambio 4.
- **Margen y Encargado:** la solicitud lleva el margen opcional. Si falta, 65 en el alta y el que estaba en la edición. Si un Encargado manda otro distinto, 403.
- **`costo_base_calculado` es el costo de la receta completa;** el de la porción se calcula al leer. En 0 significa «sin costo» (sin ítems o incompleto) y la API devuelve `null`, como el precio de los insumos. Un costo que no entra en la columna se rechaza con 400.
- **Historial:** al guardar con costo completo se agrega un renglón si cambió el costo por porción. El precio de carta y el margen real quedan vacíos hasta el cambio 2.
- **El mismo insumo puede estar dos veces** en una receta (por ejemplo, queso en el relleno y para gratinar): la tabla lo admite.
- **Carrera con un ajuste de precio:** al guardar se leen los precios vigentes dentro de la transacción; los que manda la web se ignoran. Los insumos se bloquean en modo compartido y en orden, para que no se borren ni cambien de unidad en el medio.
- **Foto:** la web la achica a 1.200 px antes de subirla, para que las tarjetas carguen rápido; el backend igual controla el tipo por contenido y los 10 MB. Los enlaces firmados se piden todos juntos y duran 1 hora. Al reemplazar, primero se sube la nueva, se guarda la ruta y al final se borra la vieja. Si Storage no responde, los platos se ven sin foto y el resto funciona.
- **`AlmacenArchivos`** pasa de `id` a `comun` y recibe el bucket; `id` lo sigue usando igual.
- **Nombres:** repetidos sin distinguir mayúsculas ni acentos, como los insumos. Al duplicar: «(copia)», «(copia 2)», y se recorta el nombre si pasa los 120 caracteres.

## Risks / Trade-offs

- [Hasta el cambio 3, un plato guardado no se actualiza si cambia un precio] → La iteración se publica completa; el escandallo abierto siempre calcula con los precios vigentes.
- [Dos personas editan el mismo plato a la vez] → Vale el último que guarda, como en Insumos.
- [Una foto puede quedar sin dueño en Storage si falla el borrado final] → Queda en el registro del backend; no se ve ni afecta al plato.
