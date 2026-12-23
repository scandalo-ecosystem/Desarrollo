# ingesta/consulta Specification

## Purpose

Consulta de los comprobantes cargados y anulación de los confirmados, sin perder la trazabilidad de los precios.

## Requirements

### Requirement: ID-5 Filtros de la lista
El sistema SHALL permitir acotar la lista por fecha del comprobante y por proveedor, combinados con el estado y el buscador.

#### Scenario: Fecha y proveedor
- **WHEN** el usuario filtra del 01/01/2026 al 31/01/2026 y elige Mayorista Central
- **THEN** ve solo sus comprobantes de enero, con ambos días incluidos, y puede quitar los filtros

#### Scenario: Rango al revés
- **WHEN** la fecha desde es posterior a la fecha hasta
- **THEN** el sistema lo avisa y no cambia la lista

### Requirement: ID-5 Detalle del comprobante
El sistema SHALL mostrar el detalle de un comprobante confirmado o anulado, con su archivo original si lo tiene, sin permitir editarlo.

#### Scenario: Factura confirmada
- **WHEN** el Encargado toca el ojo de la factura MM-002154
- **THEN** ve proveedor, CUIT, número, fecha, total, ítems con su insumo, los precios que registró, quién la confirmó y cuándo, y puede ver el original

#### Scenario: Cargado a mano
- **WHEN** abre uno sin archivo
- **THEN** ve los mismos datos, sin la imagen ni «Ver original»

#### Scenario: CP-12.1 Otro negocio o rol
- **WHEN** pide el detalle o la anulación un usuario de otro negocio o un Cocinero
- **THEN** el sistema responde 404 o 403, respectivamente, y nada cambia

### Requirement: ID-5 Anular un comprobante
El sistema SHALL permitir anular un comprobante confirmado en una sola operación: queda «Anulado», sus precios dejan de contar en el historial y cada insumo cuyo costo vigente salió de él vuelve al anterior. El comprobante no SHALL borrarse.

#### Scenario: CP-06.1 Anular la factura de CP-05.1
- **WHEN** se anula la factura MM-002154, que llevó la harina de $ 960 a $ 980
- **THEN** queda «Anulado», la harina vuelve a $ 960 y los demás insumos vuelven a su costo anterior

#### Scenario: Aviso previo
- **WHEN** toca «Anular»
- **THEN** antes de confirmar lee «Harina 000 vuelve de $ 980 a $ 960 por kg»

#### Scenario: Precio posterior
- **WHEN** después de esa factura la harina pasó a $ 1.000 por otra factura o un ajuste manual
- **THEN** sigue en $ 1.000

#### Scenario: Sin precio anterior
- **WHEN** esa factura le dio a la sal su primer precio
- **THEN** la sal queda sin precio

#### Scenario: Remito
- **WHEN** se anula un remito
- **THEN** queda «Anulado» y ningún precio cambia

#### Scenario: Estado que no se anula
- **WHEN** se intenta anular uno que no está «Confirmado», o dos personas lo anulan a la vez
- **THEN** el sistema responde 409 a la que no corresponde y los precios se revierten una sola vez

#### Scenario: Volver a cargarlo
- **WHEN** se carga y confirma otra vez la factura anulada
- **THEN** se acepta, porque la anulada no cuenta como repetida

### Requirement: RNF-12 Trazabilidad de la anulación
El sistema SHALL conservar los datos del comprobante anulado, los precios que había registrado y quién lo anuló y cuándo.

#### Scenario: Consultar un anulado
- **WHEN** el usuario abre un comprobante anulado
- **THEN** ve sus datos y quién lo anuló y cuándo, sin la opción «Anular»

### Requirement: ID-5 Gasto del mes por categoría
El sistema SHALL mostrar cuánto se gastó en el mes: el total de las facturas confirmadas, repartido por categoría de insumo según sus ítems, con las seis mayores a la vista y el resto en «Otros». Lo facturado que no es de ningún insumo SHALL ir aparte como «IVA y otros conceptos».

#### Scenario: Reparto
- **WHEN** una factura de $ 545.233,18 tiene ítems por $ 467.540: carnes $ 156.360, almacén $ 105.860, lácteos $ 96.335, frutas y verduras $ 50.185, aceites $ 31.600 y huevos $ 27.200
- **THEN** el total es $ 545.233,18, se ven las seis categorías e «IVA y otros conceptos» por $ 77.693,18
- **AND** los porcentajes suman 100

#### Scenario: Más de seis categorías
- **WHEN** hay compras en más de seis categorías
- **THEN** las que siguen se suman en «Otros»

#### Scenario: Facturas con descuento
- **WHEN** los ítems suman más que lo facturado
- **THEN** el total sigue siendo lo facturado y se aclara cuánto hay de descuentos

#### Scenario: Lo que no suma
- **WHEN** hay remitos, facturas anuladas o de otro mes
- **THEN** no cuentan
- **AND** un ítem que quedó afuera cuenta en el total, pero en ninguna categoría

#### Scenario: Mes sin compras
- **WHEN** no hay facturas confirmadas en el mes
- **THEN** el panel lo dice
