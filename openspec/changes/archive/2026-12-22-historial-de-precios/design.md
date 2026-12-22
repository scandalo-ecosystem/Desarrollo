# Diseño: historial-de-precios

## Context

`HISTORIAL_PRECIOS` ya guarda cada precio con origen, comprobante y `anulado` (07b). El proveedor sale del comprobante. Hay un índice por ingrediente y fecha.

## Goals / Non-Goals

**Goals:** una sola definición de variación para la lista, el resumen y el orden por aumento.
**Non-Goals:** alertas, reportes y comparación entre proveedores.

## Decisions

- **Variación en el dominio:** `Variacion.entre(anterior, actual)` da el porcentaje con 1 decimal (`HALF_UP`) y su tipo. Si redondeado da 0,0%, es «Sin cambios». Se usa en las filas de la tabla y en los 30 días.
- **Período:** los últimos 30 días exactos hasta ahora, según el reloj del servidor.
- **Precio de referencia:** el último renglón no anulado anterior al período; si no hay, el primero del período. Se resuelve en una consulta por página con `lateral`, no una por insumo.
- **API:** `GET /ingredientes` suma `variacion` y `evolucion` (los precios del período más el de referencia, hasta 12 puntos) y acepta `orden=aumento`, que trae solo los que aumentaron. `GET /ingredientes/resumen` devuelve los cuatro conteos y los 5 mayores aumentos. `GET /ingredientes/{id}/historial?pagina=` devuelve el insumo, los renglones de a 20 y los puntos del gráfico (hasta 100, los más recientes). Todas, salvo la lista, exigen Encargado.
- **Anulados:** no aparecen ni cuentan.
- **Porcentajes del resumen:** enteros que suman 100 (resto mayor), porque se muestran juntos.
- **Gráficos:** SVG propio en Angular. La evolución es una línea escalonada, porque un precio rige hasta el siguiente, con fechas a escala, valor al pasar el dedo o el mouse y la tabla debajo como alternativa. Los colores se comprueban con un validador de contraste y daltonismo; cada dato lleva también texto o signo.

## Risks / Trade-offs

- [El orden por aumento calcula la variación de todos los insumos del negocio] → Se mide con 1.000 insumos y 20 precios cada uno; límite, el de RNF-01.
- [Muchos insumos «Sin actualizar» al empezar] → Es correcto: avisa qué precios conviene revisar.
