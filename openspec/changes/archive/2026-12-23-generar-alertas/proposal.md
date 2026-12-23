# Propuesta: generar-alertas

## Why

Hoy un insumo puede subir 20% o un plato quedar sin margen y nadie se entera hasta abrir la pantalla. Iteración 5 (Alertas y notificaciones), cambio 1 de 4. Cubre CU-26 y CU-27, AN-1 (precio y margen), AN-2 y AN-5, y las pruebas CP-09 y CP-11.4.

## What Changes

- **Alerta de aumento de precio:** Media si el insumo sube 5% o más; Alta si sube 15% o más (el triple del umbral).
- **Alerta de margen:** Media si el plato queda debajo de su margen objetivo; Alta si queda a más de 10 puntos.
- **Pantalla «Reportes y alertas»** (Figma 13): lista por severidad, filtros, resumen, «Marcar todas leídas» y un botón que lleva a los platos afectados o al escandallo.
- **Aviso de alertas sin leer** en el menú lateral y en el celular.
- **Roles:** el Dueño ve todo; el Encargado, todo menos las de margen; el Cocinero no tiene alertas.
- **Revisar** suma la frase de Figma 07: si un plato queda debajo del margen, se genera una alerta.

**Puntos a confirmar (la especificación no los fija):**
1. **Sin repetidas.** Una sola alerta abierta por insumo y una por plato. Si el problema sigue, se actualiza la que ya está, en lugar de sumar otra con cada factura.
2. **Se resuelven solas.** Si el plato vuelve a su margen, o si el precio del insumo baja o se anula la factura, la alerta pasa a «Resueltas» sin tocar nada.
3. **El margen se controla siempre que cambia,** no solo cuando sube un insumo: también al cambiar el precio de carta, el margen objetivo o la receta.
4. **«Leída» y «resuelta» son del negocio, no de cada persona.** Si la lee el Encargado, el Dueño también la ve leída. Es lo que permite la tabla de Diseño.

**Queda afuera:** alertas de comprobantes (cambio 2), pantalla de configuración (cambio 3), resumen por correo (cambio 4), stock bajo (iteración 6, cuando exista el stock) y la pestaña Reportes (iteración 7).

## Capabilities

### New Capabilities
- `alertas/generacion`: cuándo nace, se actualiza y se cierra una alerta.
- `alertas/bandeja`: consulta, filtros, marcas y contador.

### Modified Capabilities
- `seguridad/negocio`: aviso de alertas sin leer en el menú; el Cocinero no ve esa sección.
- `platos/recalculo`: el aviso previo menciona la alerta de margen.

## Impact

- **backend:** módulo `an`, eventos desde `in` y `pc`, filtro de platos por insumo y migración V13 (índice que impide dos alertas abiertas iguales).
- **web:** pantalla de alertas, menú, Menú filtrado por insumo y Revisar.
