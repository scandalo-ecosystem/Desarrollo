## ADDED Requirements

### Requirement: Vencimiento de la puerta
Con el control prendido, el sistema DEBERÁ (SHALL) volver a pedir el correo autorizado después de 10 minutos sin uso de la aplicación, sin cerrar la sesión.

#### Scenario: Diez minutos sin uso
- **WHEN** una persona vuelve a la aplicación o cambia de pantalla después de más de 10 minutos sin usarla
- **THEN** ve la puerta y tiene que escribir su correo
- **AND** si está autorizado, sigue con la sesión que tenía abierta

#### Scenario: Uso continuo
- **WHEN** la persona usa la aplicación al menos una vez cada 10 minutos
- **THEN** el correo no se vuelve a pedir
