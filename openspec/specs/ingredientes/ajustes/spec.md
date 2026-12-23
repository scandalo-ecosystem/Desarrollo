# ingredientes/ajustes Specification

## Purpose

Registrar en el plan avanzado lo que se pierde y lo que se cuenta, para que el stock coincida con lo que hay.

## Requirements

### Requirement: IN-6 Registrar una merma
En el plan avanzado, el sistema SHALL permitir al Dueño, al Encargado y al Cocinero registrar una pérdida de un insumo con su cantidad y su motivo (vencimiento, rotura u otra), y SHALL descontarla del stock.

#### Scenario: Vencimiento
- **WHEN** hay 12 kg de queso y el Cocinero registra una merma de 2 kg por vencimiento
- **THEN** quedan 10 kg y un movimiento de merma de -2 kg con el motivo, quién y cuándo

#### Scenario: Otro motivo
- **WHEN** se elige «Otra» sin escribir cuál
- **THEN** no se guarda y se pide el motivo

#### Scenario: IN-7 Otra unidad
- **WHEN** se registra una merma de 500 g de un insumo que se mide en kg
- **THEN** se descuentan 0,5 kg

#### Scenario: Más de lo que hay
- **WHEN** figuran 3 kg y se registra una merma de 5 kg
- **THEN** antes de guardar se avisa que el stock queda en -2 kg, y si se confirma se guarda

#### Scenario: Cantidad inválida
- **WHEN** la cantidad es 0, negativa o tan chica que redondea a 0
- **THEN** no se guarda y el campo se marca como inválido

#### Scenario: Insumo sin registrar
- **WHEN** el insumo no tiene movimientos de stock
- **THEN** no se puede registrar una merma y se ofrece hacer un recuento

### Requirement: IN-6 Hacer un recuento
En el plan avanzado, el sistema SHALL permitir al Dueño, al Encargado y al Cocinero cargar la cantidad contada de un insumo, y SHALL dejar el stock en esa cantidad con un movimiento por la diferencia y su motivo.

#### Scenario: Falta mercadería
- **WHEN** figuran 10 kg de harina y se cuentan 8,5 kg
- **THEN** el stock queda en 8,5 kg y hay un movimiento de recuento de -1,5 kg

#### Scenario: Corregir un negativo
- **WHEN** figuran -2 kg y se cuentan 0
- **THEN** el stock queda en 0 y hay un movimiento de recuento de +2 kg

#### Scenario: Sin motivo
- **WHEN** no se escribe el motivo
- **THEN** el movimiento guarda «Recuento físico»

#### Scenario: Coincide
- **WHEN** lo contado es igual al stock
- **THEN** no se agrega ningún movimiento y se avisa que coincide

#### Scenario: Primer recuento
- **WHEN** un insumo está «Sin registrar» y se cuentan 25 kg
- **THEN** su stock queda en 25 kg y el movimiento dice «Stock inicial»

### Requirement: IN-6 Ajustes sin duplicar
El sistema SHALL rechazar un ajuste si el stock del insumo cambió desde que el usuario lo vio, sin guardar nada.

#### Scenario: Entró una compra mientras se contaba
- **WHEN** se abre el recuento con 10 kg, se confirma una compra de 5 kg y después se guarda el recuento
- **THEN** el sistema responde 409, el stock sigue en 15 kg y la ventana muestra el valor nuevo para confirmar otra vez

#### Scenario: Doble envío
- **WHEN** la misma merma llega dos veces
- **THEN** se descuenta una sola vez

### Requirement: RNF-12 Ajustes rastreables
Las mermas y los recuentos no SHALL modificarse ni eliminarse; un error SHALL corregirse con un recuento, y los dos movimientos quedan a la vista.

#### Scenario: Ver el motivo
- **WHEN** el Encargado abre un insumo con una merma por rotura
- **THEN** ve «Merma», «Rotura», la cantidad, lo que quedó, quién y cuándo

### Requirement: AN-1 Alerta después de un ajuste
Un ajuste SHALL abrir, actualizar o cerrar la alerta de stock bajo igual que cualquier otro movimiento.

#### Scenario: Una merma deja el stock bajo
- **WHEN** hay 12 kg con mínimo 10 kg y se registra una merma de 3 kg
- **THEN** aparece la alerta «Stock bajo» con 9 kg

### Requirement: SG-8 Permisos de los ajustes
El sistema SHALL aceptar ajustes solo en el plan avanzado y sobre insumos del negocio activo.

#### Scenario: Plan básico (CP-11)
- **WHEN** llega un ajuste de un negocio con plan básico
- **THEN** el sistema responde 403 y no cambia nada, y la web no muestra las opciones

#### Scenario: Otro negocio (CP-12)
- **WHEN** el insumo es de otro negocio
- **THEN** el sistema responde 404
