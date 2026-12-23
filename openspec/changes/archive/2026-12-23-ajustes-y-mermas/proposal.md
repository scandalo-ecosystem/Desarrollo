# Propuesta: ajustes-y-mermas

## Why

El stock sube con las compras, pero todavía no hay forma de descontar lo que se vence o se rompe, ni de corregirlo cuando lo contado no coincide. Sin eso, el número deja de ser confiable a los pocos días. Iteración 6, cambio 4 de 7. Cubre CU-20 e IN-6, y el permiso del Cocinero de la tabla de roles de Dominio.

## What Changes

Solo en el plan avanzado, para el Dueño, el Encargado y el Cocinero:

- **Registrar merma:** cuánto se perdió y por qué. Se descuenta del stock.
- **Hacer recuento:** cuánto hay en realidad. El sistema calcula la diferencia y deja el stock en lo contado.
- Los dos quedan en los movimientos del insumo, con quién, cuándo y el motivo, y actualizan la alerta de stock bajo.

**Puntos a confirmar (la especificación no los fija y no hay pantalla en Figma):**

1. **Dónde se registra.**
   - **A (recomendada):** en Insumos, en el menú de tres puntos de cada fila: «Registrar merma» y «Hacer recuento». El Cocinero ve solo esas dos opciones. De a un insumo por vez.
   - **B:** una pantalla aparte para cargar varios insumos juntos. Sirve para contar todo el depósito, pero es más trabajo y suma un lugar al menú lateral.
2. **Motivos.**
   - **A (recomendada):** la merma pide elegir «Vencimiento», «Rotura» u «Otra», y con «Otra» hay que escribir cuál. En el recuento, el motivo es opcional: si queda vacío, se guarda «Recuento físico».
   - **B:** motivo obligatorio también en el recuento.
3. **Merma mayor que el stock,** por ejemplo tirar 5 kg cuando figuran 3.
   - **A (recomendada):** se avisa que queda en negativo y se permite. La pérdida es real; lo que está mal es el stock, y se corrige con un recuento.
   - **B:** no se permite hasta hacer un recuento.
4. **Si alguien se equivoca.**
   - **A (recomendada):** no se borra ni se edita; se corrige con un recuento, y los dos movimientos quedan a la vista (RNF-12).
   - **B:** un botón para anular la merma.

**Queda afuera:** cuánta plata se perdió en mermas (iría con los reportes de la iteración 7, si el equipo lo pide), cargar una merma con fecha de otro día, y lotes o fechas de vencimiento.

## Capabilities

### New Capabilities
- `ingredientes/ajustes`: registro de mermas y recuentos.

### Modified Capabilities
- `ingredientes/stock`: el Cocinero puede registrar mermas y recuentos desde Insumos.

## Impact

- **backend:** `POST /ajustes` (Arquitectura, API REST), sobre el servicio de stock que ya existe. Sin migraciones: los tipos de movimiento y la columna `motivo` ya están.
- **web:** menú de la fila en Insumos, dos ventanas y el nombre de estos movimientos en el detalle del insumo.
- **ocr:** sin cambios.
