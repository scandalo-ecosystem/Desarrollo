# Propuesta: exportar-excel

## Why

Los locales ya llevan sus números en Excel (supuesto R-08), y hoy los reportes solo se ven en pantalla. Iteración 7, cambio 3 de 3, el último. Cubre CU-31 y RD-4.

## What Changes

En el plan avanzado, el Dueño y el Encargado descargan en Excel los tres reportes que ya existen: costos y márgenes por plato, evolución de precios de insumos y compras por proveedor. Los números son los mismos que se ven en pantalla.

En la pestaña «Alertas» se agrega el recuadro «Reportes en Excel» (Figma 13, Manual 10.3), con una flecha por reporte. En el plan básico el recuadro se ve bloqueado, y el backend responde 403.

**Puntos a confirmar (la especificación no los fija):**

1. **Qué trae cada planilla.**
   - **A (recomendada):** dos hojas. «Resumen» es la tabla de la pantalla. «Detalle» trae cada cambio de costo o de precio con su fecha o, en compras, cada insumo comprado a cada proveedor. Sirve para armar gráficos y cuentas propias.
   - **B:** solo la tabla de la pantalla. Más simple, pero para ver la evolución hay que volver a Scandalo.
2. **Desde dónde se descarga y con qué período.** Figma muestra un período fijo por reporte: mes actual, últimos 6 meses y mes actual.
   - **A (recomendada):** el recuadro de Figma con esos períodos y, además, un botón «Descargar Excel» en la pestaña «Reportes», que baja el reporte abierto con el período elegido.
   - **B:** solo el recuadro de Figma. No permite bajar, por ejemplo, el mes anterior.

**Queda afuera:** gráficos dentro de la planilla, PDF, CSV y envío por correo.

## Capabilities

### New Capabilities
- `reportes/excel`: descarga de los reportes como planilla de Excel.

### Modified Capabilities

Ninguna.

## Impact

- **backend:** módulo `rd`, con `GET /reportes/{tipo}?periodo=&formato=xlsx` (Arquitectura, API REST). Solo lee, sin migraciones. Suma una biblioteca de código abierto para escribir Excel, `fastexcel`, sin costo.
- **web:** recuadro en «Alertas» y botón en «Reportes».
- **ocr:** sin cambios.
