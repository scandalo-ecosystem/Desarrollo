# Diseño: gestionar-proveedores

## Context

`PROVEEDORES`, `PROVEEDORES_INGREDIENTES` y `COMPROBANTES` existen desde V2 (07b). `Cuit` ya valida el dígito verificador (SG-2). Pantalla: Figma 11.

## Goals / Non-Goals

**Goals:** dejar lista la relación proveedor-insumo que usan la ingesta y los pedidos.
**Non-Goals:** enlace wa.me, envío de correos y pedidos.

## Decisions

- **CUIT único:** índice único `(negocio_id, cuit)` en V7. El servicio lo comprueba antes para dar el mensaje; el índice cubre dos altas simultáneas. El CUIT se puede corregir aunque haya comprobantes.
- **Teléfono:** `Telefono` en el dominio saca espacios, guiones, `+54`, el 9, el 0 inicial y el 15 después del código de área. Tienen que quedar 10 números; se guarda `+54` y esos 10. Al mostrarlo se separan el código de área y el número. Cómo se arma el enlace de WhatsApp se decide con los pedidos.
- **Insumos del proveedor:** se guarda la lista completa. Lo que se destilda queda con `activo = false`, y vuelve a activarse si se tilda o si entra otra compra. Todos los insumos tienen que ser del negocio activo; si no, 404 y no se guarda nada.
- **Eliminar:** borra el proveedor y su relación con insumos en una transacción. Con comprobantes en cualquier estado o con pedidos responde 409.
- **Última compra, últimos comprobantes y compras:** salen de comprobantes confirmados. La última compra es la mayor `fecha_emision`; el detalle trae los 3 últimos. Las barras suman facturas de los últimos 30 días y muestran los 5 proveedores con más compras.
- **Letra de la factura:** Figma muestra «Factura A», pero la tabla no guarda la letra: se muestra «Factura» y el número.
- **API:** `GET /proveedores?buscar=&estado=&pagina=` (de a 20, con total y activos), `POST /proveedores`, `GET|PUT|DELETE /proveedores/{id}`, `PUT /proveedores/{id}/estado`, `PUT /proveedores/{id}/ingredientes` y `GET /proveedores/compras`. Todas exigen Encargado.
- **Pantalla:** el elegido va en la dirección (`/proveedores?ver=…`), así «Atrás» funciona en el celular. Las barras usan un solo color y naranja para el elegido, con el importe escrito al lado.

## Risks / Trade-offs

- [Un proveedor sin CUIT no se puede cargar] → La tabla y PP-1 lo piden; es también lo que identifica al proveedor en la factura.
- [Figma muestra un inactivo con el filtro «Activos»] → Se toma como ejemplo de estilo: con «Activos» se ven solo activos.
