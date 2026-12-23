## MODIFIED Requirements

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
