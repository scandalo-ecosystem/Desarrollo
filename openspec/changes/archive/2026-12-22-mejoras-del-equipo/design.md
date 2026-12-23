## Context

`ingredientes.categoria` era una enumeración cerrada con un `check`. El gráfico mostraba tres categorías y juntaba el resto en «Otros», así que Verduras no se veía.

## Decisions

- **La categoría propia se guarda con su nombre en `ingredientes.categoria`**, sin tabla nueva: existe mientras un insumo la use. Una tabla aparte solo haría falta para renombrarlas o darles orden.
- Se reusa la que ya existe, comparando sin mayúsculas ni acentos con los códigos, los nombres de base y las propias.
- **Total = suma de `monto_total`** de las facturas confirmadas del mes. La diferencia con los ítems se muestra como «IVA y otros conceptos»: incluye los ítems que quedaron afuera. Si es negativa, se informa como descuento y no se dibuja.
- Seis colores fijos, validados para daltonismo en claro y en oscuro; «Otros» y el IVA, en gris.

## Risks / Trade-offs

- Un insumo cargado como Despensa (harina, orégano) no cambia solo a las categorías nuevas: lo edita el usuario.
