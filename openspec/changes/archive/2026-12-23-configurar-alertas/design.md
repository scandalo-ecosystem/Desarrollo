# Diseño: configurar-alertas

## Context

`NEGOCIOS` tiene `umbral_aumento_pct`, `alerta_precio`, `alerta_margen`, `alerta_stock` y `resumen_diario` (V1). `GeneradorAlertas` ya lee los tres primeros en cada cambio de costo o margen; falta poder modificarlos.

## Goals / Non-Goals

**Goals:** que el Dueño cambie el umbral y los avisos de precio y margen, y que rija desde el cambio siguiente.
**Non-Goals:** stock, correo y configuración por usuario.

## Decisions

- **`GET` y `PUT /alertas/configuracion`**, con `{ umbral, precio, margen }`. La especificación no fija la ruta de CU-28; va junto a `/alertas`. El `PUT` lleva los tres valores: la pantalla ya los tiene. Descartado: un endpoint por interruptor.
- **Rol:** ambos exigen Dueño (403 al resto). El negocio sale de la membresía (CP-12).
- **Umbral:** de 1 a 100, con hasta 2 decimales (`numeric(5,2)`), en `BigDecimal`. La restricción de la base no cambia: el mínimo es una regla del servicio. Fuera de rango, 400 con «Ingresá un porcentaje entre 1 y 100, con hasta 2 decimales.»
- **Sin efecto hacia atrás:** guardar no crea ni cierra alertas. `GeneradorAlertas` ya cierra antes de mirar si el tipo está activo, así que una alerta abierta se resuelve aunque el aviso esté desactivado.
- **`alerta_stock` y `resumen_diario` no se devuelven** hasta que existan sus funciones.
- **Web:** componente propio dentro de la bandeja, con `role="switch"` como en «Mi perfil». Si falla al guardar, el interruptor vuelve a su valor y se muestra el error. El campo del porcentaje se deshabilita con el aviso apagado y conserva su valor. En el celular queda debajo de la lista.

## Risks / Trade-offs

- [Dos Dueños cambian a la vez] → Queda lo último que se guardó; son tres valores y se ven al recargar.
- [Con un umbral alto no hay avisos de subas chicas repetidas] → Es lo pedido en AN-1: se compara con el precio anterior.
