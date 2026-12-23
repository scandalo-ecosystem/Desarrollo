# Diseño: generar-alertas

## Context

`CostosCambiados` ya avisa qué insumos cambiaron, dentro de la misma transacción, y `ServicioRecalculo` lo escucha. `Margen.Nivel` ya usa los cortes de CP-09. La tabla `ALERTAS` y las columnas de `NEGOCIOS` existen desde V1.

## Goals / Non-Goals

**Goals:** que `in` y `pc` no conozcan a `an` (Arquitectura: se comunican por eventos); que el recálculo de 200 platos siga por debajo de 5 s.
**Non-Goals:** comprobantes, configuración, correo y stock.

## Decisions

- **`CostosCambiados` lleva el precio anterior y el nuevo** de cada insumo, el origen y el comprobante. `an` calcula el aumento con el valor sin redondear: 4,99% no alerta y 5,00% sí.
- **Evento nuevo `MargenesCambiados`**, que publica `pc` después de recalcular o de guardar un plato, solo con los platos cuyo margen real, objetivo o estado activo cambió. Lleva nombre, margen y objetivo: `an` no consulta platos. Así tampoco importa el orden en que Spring llama a quienes escuchan `CostosCambiados`.
- **Misma transacción** (ID-3: «en una sola operación»). Alternativa descartada: después del commit; un error dejaría un aumento sin aviso y sin rastro.
- **Una alerta abierta por tipo y entidad:** índice único parcial `(negocio_id, tipo_alerta, entidad_id) where not resuelta` y `insert … on conflict do update`, en bloque con `unnest`.
- **Al actualizar, vuelve a «sin leer» y sube su fecha** si es un aumento nuevo que supera el umbral o si el margen pasó de Media a Alta. Un cambio menor solo corrige el texto.
- **Un plato resuelto a mano que sigue en riesgo** genera otra alerta la próxima vez que cambie su margen.
- **Baja del precio:** cierra la alerta de aumento. No guarda desde qué precio subió, porque la tabla no tiene dónde.
- **Eliminar** un insumo o un plato borra sus alertas, para no dejar enlaces rotos.
- **Se respetan `umbral_aumento_pct`, `alerta_precio` y `alerta_margen`** desde ahora; la pantalla para cambiarlos llega en el cambio 3.
- **API:** `GET /alertas` (`severidad`, `tipo`, `leida`, `resuelta`, `pagina`, `tamano`) devuelve la página y las cantidades; `GET /alertas/sin-leer`, el contador; `PATCH /alertas/{id}` marca; `POST /alertas/leidas` marca todas las que ve el rol. `GET /platos` suma `insumo`.
- **Rol:** el filtro va en la consulta. Para el Encargado, una alerta de margen no existe (404); el Cocinero recibe 403.
- **Contador:** se pide al entrar, al cambiar de negocio o de pantalla y después de marcar. Sin consultas periódicas: Render se duerme por falta de uso y así puede hacerlo.

## Risks / Trade-offs

- [El recálculo suma escrituras] → En bloque, y se repite la medición de 200 platos.
- [Los platos que ya estaban en riesgo al publicar no avisan] → Avisan cuando cambie su margen; mientras tanto, el Menú ya los muestra en rojo o naranja.
- [Una baja chica cierra la alerta de un aumento grande] → El historial del insumo conserva los dos cambios.
