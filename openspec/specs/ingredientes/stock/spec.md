# ingredientes/stock Specification

## Purpose

Saber cuánto hay de cada insumo en el plan avanzado y de dónde salió cada cambio.

## Requirements

### Requirement: IN-4 Stock actual
En el plan avanzado, el sistema SHALL mostrar el stock actual de cada insumo en su unidad, y SHALL actualizarlo con cada movimiento guardando el stock resultante.

#### Scenario: Lista de insumos
- **WHEN** el Encargado abre Insumos y hay 7 kg de queso, con mínimo 10 kg
- **THEN** ve «7 kg» marcado como stock bajo, y puede filtrar la lista por «Stock bajo»

#### Scenario: Sin movimientos
- **WHEN** un insumo no tiene ningún movimiento
- **THEN** su stock dice «Sin registrar» y no cuenta como stock bajo

#### Scenario: Stock negativo
- **WHEN** los movimientos dejan un insumo en -2 kg
- **THEN** se ve «-2 kg» en rojo, con «Revisá el stock: quedó en negativo.»

#### Scenario: Cocinero (CP-11)
- **WHEN** el Cocinero abre Insumos
- **THEN** ve el stock de cada uno, sin precios, y en cada insumo puede «Registrar merma» y «Hacer recuento», pero no editarlo ni eliminarlo

### Requirement: IN-4 Stock inicial
El sistema SHALL permitir al Dueño y al Encargado cargar cuánto hay de un insumo que todavía no tiene movimientos.

#### Scenario: Cargar lo que hay
- **WHEN** se edita la harina, sin movimientos, y se pone stock actual 25 kg
- **THEN** su stock queda en 25 kg y sus movimientos muestran «Stock inicial», con quién y cuándo

#### Scenario: Ya tiene movimientos
- **WHEN** la harina ya tiene movimientos
- **THEN** el formulario muestra el stock sin permitir cambiarlo, y si llega una solicitud con ese dato el sistema responde 409

#### Scenario: Valor inválido
- **WHEN** se escribe 0 o un número negativo
- **THEN** no se guarda y se ve «El stock tiene que ser mayor que cero. Si no hay, dejalo vacío.»

#### Scenario: Unidad
- **WHEN** se intenta cambiar la unidad de un insumo con movimientos de stock
- **THEN** el sistema responde 409 y no cambia nada

#### Scenario: Eliminar
- **WHEN** se elimina un insumo que solo tiene su stock inicial
- **THEN** desaparece junto con ese movimiento

### Requirement: IN-4 Entrada por compra
Al confirmar una factura o un remito en el plan avanzado, el sistema SHALL sumar al stock de cada insumo la cantidad de sus ítems, en la misma operación.

#### Scenario: Ejemplo de Dominio
- **WHEN** hay 7 kg de queso y se confirma una factura con 5 kg
- **THEN** quedan 12 kg y un movimiento de entrada de 5 kg que lleva a esa factura

#### Scenario: CP-05.1 Factura con cuatro ítems
- **WHEN** se confirma la factura MM-002154, con harina, aceite, arroz y sal
- **THEN** cada uno suma su cantidad y tiene un movimiento de entrada

#### Scenario: Remito
- **WHEN** se confirma un remito
- **THEN** el stock sube y ningún precio cambia

#### Scenario: IN-7 Unidades e insumo repetido
- **WHEN** el comprobante trae 500 g y 2 kg del mismo insumo, que se mide en kg
- **THEN** hay un solo movimiento, de 2,5 kg

#### Scenario: Ítem afuera
- **WHEN** un ítem quedó afuera del comprobante
- **THEN** no suma stock

#### Scenario: Falla a mitad de camino
- **WHEN** falla la confirmación
- **THEN** no cambian ni los precios ni el stock

#### Scenario: Plan básico
- **WHEN** se confirma un comprobante con plan básico
- **THEN** no hay movimientos de stock

### Requirement: IN-4 Factura y remito de la misma compra
Si otro comprobante confirmado, del mismo proveedor y del otro tipo, sumó stock de algún insumo en común y tiene hasta 30 días de diferencia, el sistema SHALL preguntar antes de confirmar si la mercadería ya entró.

#### Scenario: Ya entró
- **WHEN** el remito R-0001 sumó 5 kg de queso, se confirma la factura de esa compra y se elige «Sí, ya entró»
- **THEN** la factura actualiza los precios y el stock no cambia

#### Scenario: Es otra compra
- **WHEN** se elige «No, es otra compra»
- **THEN** la factura suma su cantidad al stock

#### Scenario: Primero la factura
- **WHEN** la factura se confirmó antes y ahora se confirma el remito
- **THEN** se hace la misma pregunta

#### Scenario: Sin respuesta
- **WHEN** llega una confirmación sin responder y hay un comprobante que coincide
- **THEN** el sistema responde 409 con ese comprobante y no guarda nada

#### Scenario: No coincide
- **WHEN** el otro comprobante es de otro proveedor, está anulado, no sumó stock o tiene más de 30 días de diferencia
- **THEN** no se pregunta

### Requirement: ID-5 Reversión del stock al anular
Al anular un comprobante, el sistema SHALL descontar con un movimiento de reversión lo que ese comprobante sumó, en cualquier plan.

#### Scenario: CP-06.1 Anular la factura de CP-05.1
- **WHEN** se anula la factura MM-002154
- **THEN** cada insumo descuenta lo que esa factura había sumado, con un movimiento de reversión, y los de entrada se conservan

#### Scenario: Aviso previo
- **WHEN** se toca «Anular» en una factura que sumó 5 kg de queso y hay 12 kg
- **THEN** antes de confirmar se lee «Queso mozzarella baja de 12 kg a 7 kg»

#### Scenario: Ya se usó
- **WHEN** quedan 3 kg y se anula una compra de 5 kg
- **THEN** se permite y el stock queda en -2 kg

#### Scenario: No había sumado
- **WHEN** se anula un comprobante confirmado con «Sí, ya entró» o antes de tener el plan avanzado
- **THEN** el stock no cambia

#### Scenario: Dos anulaciones a la vez
- **WHEN** dos personas anulan el mismo comprobante
- **THEN** el stock se descuenta una sola vez

### Requirement: RNF-12 Movimientos de stock
El sistema SHALL mostrar los movimientos de cada insumo, del más nuevo al más viejo, con fecha, tipo, cantidad, stock resultante, quién lo hizo y su origen. Los movimientos no SHALL modificarse.

#### Scenario: Rastrear un cambio
- **WHEN** el Encargado abre el queso y toca una entrada
- **THEN** llega al comprobante que la originó

#### Scenario: Cocinero
- **WHEN** el Cocinero pide los movimientos
- **THEN** los recibe sin comprobantes ni proveedores

#### Scenario: Otro negocio (CP-12)
- **WHEN** se piden los movimientos de un insumo de otro negocio
- **THEN** el sistema responde 404

### Requirement: SG-8 Stock en el plan básico
En un negocio con plan básico que tuvo el avanzado, el sistema SHALL conservar el stock y sus movimientos solo para consulta.

#### Scenario: Después de bajar de plan
- **WHEN** el negocio pasó al básico y se abre un insumo con movimientos
- **THEN** se ven su stock y sus movimientos, con la fecha del último y la etiqueta «Plan avanzado», y no se pueden cambiar

#### Scenario: Nunca tuvo el avanzado
- **WHEN** ningún insumo del negocio tiene movimientos
- **THEN** la lista no muestra la columna de stock
