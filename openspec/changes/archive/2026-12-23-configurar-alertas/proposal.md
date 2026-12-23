# Propuesta: configurar-alertas

## Why

Los avisos usan siempre los valores iniciales (5% y todos activos), aunque la base ya guarda una configuración por negocio. El Manual (10.1) promete poder cambiarla. Iteración 5, cambio 3 de 4. Cubre CU-28 y AN-4.

## What Changes

- **Panel «Configurar alertas»** en «Reportes y alertas», al costado (Figma 13), solo para el Dueño:
  - **Aumento de precio de un insumo:** se activa o desactiva y se cambia el porcentaje.
  - **Margen debajo del objetivo:** se activa o desactiva.
  - **Facturas y remitos:** «Siempre activos», sin interruptor.
- **Vale para todo el negocio** y solo para ese negocio.
- Los interruptores se guardan al tocarlos; el porcentaje, con «Guardar».

**Puntos a confirmar (la especificación no los fija):**
1. **Porcentaje mínimo: 1%.** La base admite de 0 a 100, pero con 0 cualquier aumento sería crítico, porque el triple de 0 es 0.
2. **El cambio vale de ahí en adelante.** Desactivar un aviso no borra los que ya están, que se cierran como siempre. Activarlo o bajar el porcentaje no crea avisos de cambios anteriores.
3. **Stock y resumen diario todavía no aparecen.** Figma los muestra en el panel, pero aún no existen y un interruptor sin efecto confunde. El resumen llega con el cambio 4 y el stock, con la iteración 6.

**Diferencias con Figma:** dice «5% o más» y no «Más de 5%», porque la regla incluye el 5% exacto (AN-1). Comprobantes no lleva interruptor, porque no se puede desactivar (AN-4).

**Queda afuera:** la baja personal del resumen, que ya está en «Mi perfil».

## Capabilities

### New Capabilities
- `alertas/configuracion`: qué avisos recibe el negocio y desde qué aumento.

### Modified Capabilities

Ninguna.

## Impact

- **backend:** `GET` y `PUT /alertas/configuracion`. Sin migración: las columnas existen desde V1.
- **web:** panel en «Reportes y alertas».
- **ocr:** sin cambios.
