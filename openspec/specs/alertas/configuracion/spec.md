# alertas/configuracion Specification

## Purpose

Que el Dueño decida qué avisos recibe su negocio y desde qué aumento de precio.

## Requirements

### Requirement: AN-4 Umbral de aumento de precio
El Dueño SHALL poder cambiar el porcentaje de aumento que genera una alerta, entre 1 y 100, con hasta 2 decimales. El valor inicial es 5%.

#### Scenario: Nuevo umbral
- **WHEN** el Dueño lo cambia a 10% y después un insumo sube 9,99%, 10% o 30%
- **THEN** no hay alerta, hay una de advertencia o hay una crítica, respectivamente

#### Scenario: Valor inválido
- **WHEN** ingresa 0, 101, 5,555 o lo deja vacío
- **THEN** no se guarda y se ve «Ingresá un porcentaje entre 1 y 100, con hasta 2 decimales.»

### Requirement: AN-4 Activar y desactivar avisos
El Dueño SHALL poder activar y desactivar los avisos de aumento de precio, de margen en riesgo y, en el plan avanzado, de stock bajo, activos por defecto. Los de comprobantes SHALL estar siempre activos.

#### Scenario: Desactivar
- **WHEN** desactiva los avisos de margen y un plato queda debajo de su objetivo
- **THEN** no se genera alerta de margen, y las de aumento de precio siguen funcionando

#### Scenario: Volver a activar
- **WHEN** los activa otra vez
- **THEN** se avisa desde el cambio siguiente, sin alertas por cambios anteriores

#### Scenario: Alertas ya abiertas
- **WHEN** desactiva un aviso que tiene alertas abiertas
- **THEN** siguen en la bandeja y se resuelven a mano, o solas cuando se corrige lo que las originó

#### Scenario: Comprobantes
- **WHEN** el Dueño mira «Facturas y remitos» en el panel
- **THEN** dice «Siempre activos» y no se puede desactivar

#### Scenario: Stock debajo del mínimo
- **WHEN** el Dueño desactiva «Stock debajo del mínimo» y un insumo queda debajo de su mínimo
- **THEN** no se genera alerta de stock

#### Scenario: Stock en el plan básico
- **WHEN** el negocio tiene plan básico
- **THEN** «Stock debajo del mínimo» se ve bloqueado, con la etiqueta «Plan avanzado», y conserva su valor

#### Scenario: Falla al guardar
- **WHEN** se toca un interruptor y no se puede guardar
- **THEN** vuelve a su valor anterior y se avisa el error

### Requirement: AN-4 Quién configura
Solo el Dueño SHALL ver y cambiar la configuración, y SHALL valer únicamente para su negocio.

#### Scenario: Encargado y Cocinero
- **WHEN** un Encargado o un Cocinero pide ver o cambiar la configuración
- **THEN** el sistema responde 403
- **AND** el Encargado no ve el panel en la bandeja

#### Scenario: Otro negocio (CP-12)
- **WHEN** el Dueño cambia la configuración de un negocio
- **THEN** la de sus otros negocios no cambia

### Requirement: AN-4 Resumen por correo del negocio
El Dueño SHALL poder activar y desactivar el resumen diario por correo de su negocio, activo por defecto.

#### Scenario: Desactivar para todos
- **WHEN** el Dueño desactiva «Resumen diario por correo» en «Configurar alertas»
- **THEN** nadie recibe por correo las alertas de ese negocio, aunque lo tenga activo en su perfil
