# Propuesta: reportes

## Why

El negocio ya guarda cada cambio de costo, de margen y de precio, y cada compra, pero no hay dónde ver cómo evolucionaron. Iteración 7, cambio 2 de 3. Cubre CU-30, RD-2 y RD-3.

## What Changes

En el plan avanzado, para el Dueño y el Encargado, la pantalla «Reportes y alertas» suma la pestaña «Reportes» (Figma 13, Manual 10.3). Se elige el período y uno de tres reportes, cada uno con gráfico y tabla:

- **Costos y márgenes por plato:** costo y margen de cada plato al comienzo y al final del período, con su variación. Al elegir un plato se ven dos gráficos: uno del costo y otro del margen.
- **Evolución de precios de insumos:** lo mismo con el precio de cada insumo, y su gráfico al elegirlo.
- **Compras por proveedor:** cuánto se le compró a cada uno, en cuántas facturas y cuánto variaron sus precios. Al abrir un proveedor se ve cada insumo, con cantidad, monto y variación.

En el plan básico la pestaña se ve con la etiqueta «Plan avanzado», y el backend responde 403.

**Puntos a confirmar (la especificación no los fija):**

1. **Qué períodos se pueden elegir.** Figma nombra «Mes actual» y «Últimos 6 meses».
   - **A (recomendada):** mes actual (por defecto), mes anterior, últimos 6 meses y últimos 12 meses.
   - **B:** además, dos fechas a elección. Más flexible, con más pasos en el celular.
2. **Qué cuenta como compra.**
   - **A (recomendada):** solo las facturas confirmadas, por su total, igual que «Gasto del mes». Un remito y su factura traen la misma mercadería: sumar los dos la contaría dos veces.
   - **B:** también las cantidades de los remitos. Sirve a quien compra solo con remito, pero puede contar dos veces.
3. **Cómo se mide la variación de precios de un proveedor.**
   - **A (recomendada):** el último precio que cobró en el período contra el último que había cobrado antes. El proveedor muestra el promedio de sus insumos, y todos pesan igual, como en el dashboard.
   - **B:** pesa más el insumo en el que más se gastó. Refleja mejor el gasto, pero es más difícil de explicar.
4. **Qué pasa con los reportes al volver al plan básico.** El Manual (11.3) dice que «quedan solo para consulta»; RD-2 y RD-3 los reservan al plan avanzado.
   - **A (recomendada):** la pestaña queda bloqueada. Los datos se siguen guardando y vuelven a verse completos al retomar el avanzado.
   - **B:** quien tuvo el avanzado sigue viendo los reportes hasta el día en que lo dejó. Es lo más fiel al Manual, pero obliga a agregar a la base la fecha del cambio de plan.

**Queda afuera:** la descarga en Excel (cambio 3).

## Capabilities

### New Capabilities
- `reportes/evolucion`: evolución del costo y del margen de cada plato y del precio de cada insumo.
- `reportes/compras`: compras por proveedor en un período.

### Modified Capabilities

Ninguna.

## Impact

- **backend:** módulo `rd`, con `GET /reportes/{tipo}?periodo=` y `GET /reportes/{tipo}/{id}?periodo=` para el detalle. Solo lee. Sin migraciones con la opción 4A; con la 4B, una columna nueva en `NEGOCIOS`.
- **web:** pestañas «Alertas» y «Reportes» en la pantalla existente; se reutiliza el gráfico de precios.
- **ocr:** sin cambios.
