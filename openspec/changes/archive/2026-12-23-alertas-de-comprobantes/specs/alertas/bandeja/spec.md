## ADDED Requirements

### Requirement: AN-2 Acceso a la revisión desde la alerta
Una alerta de comprobante SHALL llevar a su revisión, y la bandeja SHALL permitir filtrar por ese tipo.

#### Scenario: Revisar
- **WHEN** el Encargado toca «Revisar» en la alerta de una factura leída
- **THEN** se abre la revisión de esa factura y la alerta queda leída

#### Scenario: Con error
- **WHEN** la alerta es de un error de lectura
- **THEN** el botón dice «Cargar a mano» y abre la carga de ese comprobante

#### Scenario: Aviso sin cambiar de pantalla
- **WHEN** termina una lectura mientras se mira Facturas
- **THEN** el número de alertas sin leer se actualiza solo
