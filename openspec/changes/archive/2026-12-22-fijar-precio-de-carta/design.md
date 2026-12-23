# Diseño: fijar-precio-de-carta

## Context

`platos.precio_carta` e `historial_costos_plato.precio_carta` y `margen_real_pct` existen desde V3, sin usar. `Escandallo` hace las cuentas y `POST /platos/calculo` las devuelve sin guardar.

## Goals / Non-Goals

**Goals:** margen y food cost en el dominio del backend, reutilizables por el recálculo (cambio 3) y las alertas (iteración 5).
**Non-Goals:** eventos, alertas y promedios.

## Decisions

- **Migración V11:** `alter table public.platos add column precio_carta_at timestamptz`. No está en el diccionario de datos: queda en `DECISIONES-DESARROLLO.md`, como las columnas de V10.
- **Dominio:** un objeto `Margen` nace del costo por porción sin redondear, el precio de carta y el margen objetivo. Da el margen real y el food cost (costo ÷ precio) con 2 decimales, `HALF_UP`, y el nivel: `EN_RANGO`, `BAJO` (hasta 10 puntos menos) o `CRITICO`. El nivel se decide con el margen redondeado, que es el que se guarda; así la pantalla y las alertas no se contradicen. Sin costo o sin precio no hay margen: `null`.
- **API:** `PUT /platos/{id}/precio-carta` con `{precio}`, solo Dueño. No va en `PUT /platos/{id}`: ese guardado es del Encargado y no debe pisar el precio.
- **Simulador:** `POST /platos/calculo` recibe además `precioCarta` (el vigente) y `precioNuevo`, y devuelve los dos márgenes, los dos food cost y la diferencia en puntos. La web no calcula: usa la misma pausa y descarta las respuestas viejas, igual que con la receta. La pantalla muestra un decimal.
- **Listado:** cada tarjeta suma `precioCarta`, `margenReal` y `nivel`. `GET /platos` acepta `orden=margen_asc` o `margen_desc`, que deja solo los platos con margen; «Ver todos» lo combina con el filtro de activos. El orden sale de la base y el valor mostrado, del dominio.
- **Paneles:** `GET /platos/margenes` devuelve `{menores, mayores}` en una sola consulta. Con menos de 6 platos se reparten: los menores toman la mitad, redondeada hacia arriba. Si falla, el Menú funciona igual sin los paneles.
- **Historial:** se agrega un renglón cuando cambia el costo por porción o el precio de carta, siempre que haya costo. `margen_real_pct` es `numeric(5,2)`: un margen por debajo de −999,99% se guarda con ese tope; en pantalla se ve el real.
- **Bloqueos:** aplicar el precio bloquea solo el plato. No hace falta bloquear los insumos: si uno cambia a la vez, el recálculo (cambio 3) espera al plato y agrega su renglón después.
- **Validación:** precio mayor que cero y dentro de `numeric(14,2)`. La base admite 0, pero con 0 no hay margen.

## Risks / Trade-offs

- [Hasta el cambio 3, el margen de la lista puede quedar viejo si cambia un insumo] → La iteración se publica completa.
- [El Dueño aplica un precio mientras otra persona guarda la receta] → Son guardados separados: ninguno pisa al otro.
