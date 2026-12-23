# Diseño: dashboard

## Context

Cada recálculo ya guarda el costo, el precio y el margen del plato, y cada compra guarda el precio del insumo. `Margen`, el precio sugerido y las alertas ya existen: el dashboard los reúne sin volver a calcularlos de otra forma.

## Goals / Non-Goals

**Goals:** ver la situación de un vistazo, en menos de 2 segundos con 200 platos (RNF-01).
**Non-Goals:** guardar resultados calculados o sumar tablas.

## Decisions

- **Una sola consulta de la web** (`GET /dashboard?dias=30|90|180|365`), como el diagrama de CU-29. Otro valor responde 400.
- **Plato analizado:** activo, con costo y con precio de carta. El food cost promedio es el promedio del food cost de cada plato.
- **Hace 30 días:** el último registro de `HISTORIAL_COSTOS_PLATO` anterior a esa fecha, de los platos que hoy están activos. La base no guarda cuándo se desactivó un plato, así que un plato que salió de la carta no cuenta en ninguno de los dos momentos. Sin datos de entonces se muestra «Sin datos del mes anterior».
- **Variación:** porcentual en costo y precio, en puntos en el food cost y en unidades en los platos. Lleva signo y texto, además del color. Que bajen el costo o el food cost es favorable.
- **Gráfico (opción A):** por cada día, el promedio de la variación de cada insumo contra su precio al comienzo del período. Un insumo que aparece después se compara con su primer precio y hasta entonces cuenta sin cambios, para que sumarlo no mueva la línea. No cuentan los precios anulados. Los días son los de Argentina.
- **Últimas alertas:** las tres más nuevas sin resolver, con las mismas reglas por rol y plan de la bandeja. Se ordenan por fecha, no por severidad.
- **Recomendación de precio:** platos analizados por debajo de su objetivo, primero los más alejados, con el precio sugerido de PC-3. «Ver simulación» abre el escandallo con ese precio en el simulador, sin guardarlo.
- **Recomendación por aumento:** insumos que en 30 días subieron desde el umbral del negocio y se usan en platos activos, primero los que más subieron.
- **Cantidad:** se ven dos recomendaciones; «Ver todas» despliega el resto en la misma pantalla, porque Figma no tiene otra.
- **Stock bajo:** solo en el plan avanzado; en el básico la respuesta no lo incluye.
- **Datos parciales:** con insumos y sin platos se ven el gráfico y las alertas, y en lugar de los indicadores aparece «Creá tu primer plato».

## Risks / Trade-offs

- [El promedio del gráfico no es el gasto real: un insumo caro pesa igual que uno barato] → El texto del gráfico lo aclara; el gasto por proveedor llega con el cambio 2.
- [Un negocio nuevo no tiene con qué comparar] → Se dice, en lugar de mostrar 0%.
- [Consulta pesada con un año de historial] → Se mide con 200 platos y 200 insumos antes de terminar.
