# Diseño: reportes

Con las opciones recomendadas, aprobadas por el usuario el 2026-12-23.

## Context

`HISTORIAL_COSTOS_PLATO`, `HISTORIAL_PRECIOS`, `COMPROBANTES` y `COMPROBANTE_ITEMS` ya tienen los datos. El dashboard dejó hechas la lectura de precios por período y la versión del gráfico que acepta otros valores.

## Goals / Non-Goals

**Goals:** los tres reportes en menos de 2 segundos con 200 platos, 200 insumos y un año de historial (RNF-01).
**Non-Goals:** guardar resultados calculados, sumar tablas o descargar archivos.

## Decisions

- **Rutas:** `tipo` es `costos-margenes`, `precios-insumos` o `compras-proveedor`; `periodo` es `mes-actual`, `mes-anterior`, `6-meses` o `12-meses`. Otro período responde 400 y otro tipo, 404. La lista no trae los puntos de los gráficos: los trae el detalle, para que con 200 platos la respuesta siga siendo chica.
- **Períodos en días de Argentina.** «Mes anterior» termina el último día de ese mes, no hoy.
- **Al comienzo:** el valor vigente al empezar el período. Si el plato o el insumo es más nuevo, el primero que tuvo, con su fecha a la vista.
- **Costo y margen van en dos gráficos.** Uno está en pesos y otro en porcentaje; juntos en un mismo dibujo se leen mal. La variación del margen va en puntos.
- **Un plato sin precio de carta** muestra el costo y «—» en el margen. Los inactivos figuran al final con la etiqueta «Inactivo», porque su historia sigue siendo útil. Sin historial no figuran.
- **Orden:** platos por mayor caída de margen, insumos por mayor aumento y proveedores por monto. Primero lo que pide atención. Hay buscador en platos e insumos.
- **Compras:** facturas confirmadas y no anuladas, por fecha de emisión. El monto del proveedor es la suma de los totales, para que coincida con «Gasto del mes». La diferencia con la suma de los ítems va como «IVA y otros conceptos», igual que ahí.
- **Cantidades:** solo dentro de cada insumo y en su unidad (g y kg se convierten, IN-7). No se suman kilos con litros, así que el proveedor no muestra una cantidad total sino cuántos insumos compró.
- **Variación por proveedor:** compara precios de ese proveedor para el mismo insumo, ya convertidos a la unidad del insumo, ordenados por fecha de la factura; de cada factura cuenta un solo precio. El promedio se hace sobre las variaciones que se ven en pantalla, con un decimal. Un insumo que nunca se le había comprado se compara con su primera compra del período; con una sola compra no tiene variación y no entra en el promedio.
- **Encargado:** ve los tres reportes, márgenes incluidos (CU-30 lo nombra como actor y ya ve los márgenes en el Menú).
- **Gráfico de compras:** barras horizontales con los ocho proveedores de mayor monto y el resto en «Otros». La tabla los tiene a todos.
- **Celular:** cada fila de la tabla pasa a tarjeta, sin desplazamiento horizontal.

## Risks / Trade-offs

- [Quien compra solo con remito no ve esas compras] → El reporte lo aclara: «Cuenta las facturas confirmadas».
- [Una factura vieja cargada tarde] → En compras cuenta por su fecha de emisión; en el precio del insumo, desde que se confirmó, como en su historial.
- [Consultas pesadas con un año de datos] → Se miden antes de terminar.
