# Diseño: ajustes-y-mermas

## Context

`ServicioStock` es el único lugar que mueve el stock: guarda el movimiento con su resultado y avisa a las alertas. `MOVIMIENTOS_STOCK` no admite cantidad 0 y exige un solo origen; en estos movimientos es el motivo (hasta 120 caracteres). El stock inicial ya se guarda como `AJUSTE_RECUENTO` con motivo «Stock inicial».

## Goals / Non-Goals

**Goals:** registrar en pocos toques, desde el celular de la cocina, y que ninguna pérdida se descuente dos veces.
**Non-Goals:** varios insumos juntos, valorizar la pérdida, lotes, vencimientos y ventas.

## Decisions

- **Una ruta, `POST /ajustes`**, como figura en Arquitectura, con `tipo` (merma o recuento), insumo, cantidad, unidad, motivo y el stock que veía el usuario. Exige plan avanzado y admite los tres roles.
- **El servidor calcula la diferencia del recuento** con el insumo bloqueado. La web no hace la cuenta.
- **Stock visto:** si el stock cambió desde que se abrió la ventana, responde 409, no guarda nada y la web muestra el valor nuevo para confirmar otra vez. Evita que un recuento pise una compra recién confirmada y que un doble toque o un reintento por mala señal descuente dos veces la misma merma.
- **Unidades:** se puede cargar en g un insumo que se mide en kg (IN-7). Se convierte y redondea a 3 decimales en el backend; una merma que redondea a 0 se rechaza.
- **Recuento igual al stock:** no hay movimiento posible, porque la cantidad sería 0. Se responde bien y se dice que coincide.
- **Insumo «Sin registrar»:** no admite merma, porque arrancaría en negativo. El recuento sí, y queda como «Stock inicial»; así el Cocinero también puede hacerlo. Contar 0 no se puede guardar, igual que en el formulario del insumo.
- **Motivo guardado:** «Vencimiento», «Rotura» o el texto escrito. El tipo de movimiento ya dice que es una merma, así que no hacen falta columnas.
- **El Cocinero sigue sin recibir precios ni comprobantes:** la respuesta trae solo el stock que quedó.

## Risks / Trade-offs

- [Se confunde con la merma de la receta] → La receta ya descuenta la cantidad bruta, con cáscaras y recortes. La ventana aclara: «Las cáscaras y los recortes de las recetas no van acá: ya se cuentan en cada plato.»
- [Contar todo el depósito de a uno es lento] → Se acepta por ahora. La ruta puede crecer a varios insumos sin cambiar los datos guardados.
- [Dos personas ajustan el mismo insumo a la vez] → La segunda ve el valor nuevo y confirma de nuevo.
