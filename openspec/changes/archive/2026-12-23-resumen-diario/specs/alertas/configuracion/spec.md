## ADDED Requirements

### Requirement: AN-4 Resumen por correo del negocio
El Dueño SHALL poder activar y desactivar el resumen diario por correo de su negocio, activo por defecto.

#### Scenario: Desactivar para todos
- **WHEN** el Dueño desactiva «Resumen diario por correo» en «Configurar alertas»
- **THEN** nadie recibe por correo las alertas de ese negocio, aunque lo tenga activo en su perfil
