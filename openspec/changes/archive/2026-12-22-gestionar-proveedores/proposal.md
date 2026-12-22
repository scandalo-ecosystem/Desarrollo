# Propuesta: gestionar-proveedores

## Why

Cada factura pertenece a un proveedor, y el proveedor explica de dónde sale cada precio. Hace falta antes de la ingesta (iteración 3) y de los pedidos (iteración 6). Cierra la iteración 2 (Ingredientes y proveedores). Cubre CU-13, PP-1 y PP-2.

## What Changes

- Pantalla **Proveedores** (Figma 11, Manual 9.1): lista con CUIT, WhatsApp, cantidad de insumos, última compra y estado; buscador por razón social o CUIT y filtro por estado.
- **Detalle** al costado: contacto, observaciones, insumos que se le compran y últimos comprobantes.
- **Alta, edición, desactivación y reactivación.**
- **Insumos de cada proveedor**, editables a mano. Al confirmar facturas se completan solos (iteración 3).
- **Compras del último mes por proveedor**, en barras.

**Puntos a confirmar (la especificación no los fija):**
1. **CUIT obligatorio y sin repetir** dentro del negocio, también entre los inactivos. Lo asegura un índice único nuevo (migración V7).
2. **Teléfono y correo opcionales:** se piden recién al enviar un pedido (PP-4.1). El teléfono es argentino, con código de área; se acepta escrito con 0, 15 o +54.
3. **«Eliminar» solo si no tiene comprobantes ni pedidos,** para corregir una carga equivocada. En los demás casos solo está «Desactivar».
4. **Los insumos se eligen en una lista con casilleros,** desde un botón «Editar insumos». Figma no la dibuja.
5. **«Nuevo pedido» no aparece todavía:** entra con los pedidos, en la iteración 6.
6. **Compras y últimos comprobantes quedan vacíos hasta la iteración 3,** con un texto que lo explica. Suman solo facturas confirmadas de los últimos 30 días.
7. **En el celular,** el detalle ocupa toda la pantalla, y el selector de negocio de arriba suma accesos a Insumos y Proveedores. La barra inferior no cambia. Responde la consulta abierta del 2026-12-22.
8. **Textos nuevos,** en el detalle de los requisitos. Por ejemplo: «Ya tenés un proveedor con ese CUIT: {razón social}.»

**Queda afuera:** crear proveedores desde una factura y abrir el detalle de un comprobante (iteración 3), pedidos (iteración 6) y reporte de compras (iteración 7).

## Capabilities

### New Capabilities
- `proveedores/gestion`: alta, edición, desactivación y consulta de proveedores, sus insumos y sus compras recientes.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** módulo `pp`; migración V7 (índice único de negocio y CUIT); `Cuit` pasa de `sg` a `comun`.
- **web:** pantalla Proveedores en lugar de la página provisoria; accesos en el selector del celular.
- **Pruebas:** JUnit (teléfono, servicio, aislamiento con PostgreSQL en contenedor), Vitest y Playwright.
