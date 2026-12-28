## ADDED Requirements

### Requirement: RNF-01 Controles de cada solicitud en una consulta
En cada solicitud con sesión, el backend SHALL comprobar con una sola consulta a la base la cuenta, la aceptación de los documentos legales, la lista de desarrolladores (si está activa) y la membresía en el negocio activo, con su rol y plan. El resultado SHALL valer solo para esa solicitud.

#### Scenario: Solicitud válida
- **WHEN** una persona con acceso pide datos de su negocio
- **THEN** los controles hacen una sola consulta a la base, antes de las consultas de los datos

#### Scenario: Se quita el acceso con la sesión abierta
- **WHEN** a una persona se le quita el acceso al negocio y hace otra solicitud con la misma sesión
- **THEN** esa solicitud recibe 403

#### Scenario: Cuenta eliminada con la sesión abierta
- **WHEN** llega una solicitud con el token de una cuenta eliminada
- **THEN** la respuesta es 401 con «Esta cuenta fue eliminada.»

#### Scenario: Fallan varios controles a la vez
- **WHEN** una solicitud no cumple más de un control
- **THEN** la respuesta es la misma que antes del cambio, con el mismo orden de prioridad

#### Scenario: CP-12.2 Negocio ajeno
- **WHEN** una persona indica como negocio activo uno al que no pertenece
- **THEN** la respuesta es 403
