# seguridad/acceso-desarrolladores Specification

## Purpose

Limita la versión de prueba publicada a los correos autorizados por el equipo y registra los accesos. No forma parte del producto.

## Requirements

### Requirement: Puerta de la versión de prueba
Con el control prendido, el sistema DEBERÁ (SHALL) pedir un correo autorizado antes de mostrar el registro o el ingreso. El correo NO DEBERÁ (SHALL NOT) iniciar una sesión.

#### Scenario: Correo autorizado
- **WHEN** una persona escribe un correo activo de `DESARROLLADORES_AUT`, en mayúsculas o minúsculas
- **THEN** ve la pantalla de ingreso de Scandalo
- **AND** todavía tiene que ingresar con Google o con su contraseña

#### Scenario: Correo no autorizado
- **WHEN** escribe un correo que no está en la lista o está inactivo
- **THEN** no pasa y ve “Este correo no está autorizado para usar la versión de prueba.”

#### Scenario: Control apagado
- **WHEN** `ACCESO_DESARROLLADORES` no está prendida
- **THEN** la pantalla no aparece y la aplicación funciona como siempre

### Requirement: Control en el servidor
Con el control prendido, el backend DEBERÁ (SHALL) rechazar con 403 el registro, el ingreso, la recuperación y toda solicitud con sesión de un correo que no esté autorizado.

#### Scenario: Se saltea la pantalla
- **WHEN** una persona con sesión válida, cuyo correo no está en la lista, llama a la API
- **THEN** recibe 403 y ningún dato

#### Scenario: Se quita a un desarrollador
- **WHEN** se desactiva su correo mientras tiene la sesión abierta
- **THEN** la solicitud siguiente responde 403 y la web vuelve a la puerta

### Requirement: Registro de accesos
El sistema DEBERÁ (SHALL) guardar en `LOG_DESARROLLADORES` el correo, el evento, el navegador y la fecha de cada paso, rechazo e ingreso, y borrarlos a los 90 días. NO DEBERÁ (SHALL NOT) guardar contraseñas, tokens ni la dirección IP.

#### Scenario: Queda registrado
- **WHEN** un correo pasa la puerta, es rechazado o ingresa
- **THEN** hay una fila con ese correo, el evento y la hora del servidor

#### Scenario: Intentos en masa
- **WHEN** hay más de 10 rechazos en un minuto
- **THEN** los siguientes responden 429 y no agregan filas

### Requirement: Vencimiento de la puerta
Con el control prendido, el sistema DEBERÁ (SHALL) volver a pedir el correo autorizado después de 10 minutos sin uso de la aplicación, sin cerrar la sesión.

#### Scenario: Diez minutos sin uso
- **WHEN** una persona vuelve a la aplicación o cambia de pantalla después de más de 10 minutos sin usarla
- **THEN** ve la puerta y tiene que escribir su correo
- **AND** si está autorizado, sigue con la sesión que tenía abierta

#### Scenario: Uso continuo
- **WHEN** la persona usa la aplicación al menos una vez cada 10 minutos
- **THEN** el correo no se vuelve a pedir
