## ADDED Requirements

### Requirement: SG-1.2 Registro con Google
El sistema DEBERÁ (SHALL) permitir crear la cuenta con Google importando solo el nombre, el correo y la foto de perfil. La cuenta queda activa sin correo de verificación.

#### Scenario: CP-02.1 Cuenta de Google nueva
- **WHEN** la persona toca «Continuar con Google», elige una cuenta que no está registrada y acepta los permisos
- **THEN** el sistema pide la aceptación de los Términos y Condiciones y la Política de Privacidad
- **AND** al aceptarla guarda el usuario con el nombre, el correo y la foto de Google, y lo lleva al alta del negocio

#### Scenario: Correo ya registrado con contraseña
- **WHEN** una persona con cuenta verificada «ana@ejemplo.com» ingresa con la cuenta de Google del mismo correo
- **THEN** entra a la misma cuenta, con sus negocios y su nombre sin cambios
- **AND** su contraseña sigue sirviendo

#### Scenario: Correo registrado sin verificar
- **WHEN** alguien registró «ana@ejemplo.com» con una contraseña sin verificar el correo, y la dueña de ese correo ingresa con Google
- **THEN** la contraseña cargada antes no permite ingresar a la cuenta
- **AND** el sistema le pide su propia aceptación de los documentos legales

### Requirement: Aceptación expresa en el primer ingreso con Google
El sistema DEBERÁ (SHALL) registrar la fecha y hora de la aceptación de los documentos legales antes de crear el usuario (SG-1), y NO DEBERÁ registrar una aceptación que la persona no dio.

#### Scenario: Sin aceptar
- **WHEN** la persona volvió de Google y todavía no aceptó los documentos
- **THEN** el botón «Continuar» está deshabilitado
- **AND** el backend responde 403 a cualquier pantalla de la aplicación y no crea el usuario

#### Scenario: Aceptación
- **WHEN** marca la casilla y toca «Continuar»
- **THEN** el usuario queda guardado con `consentimiento_at` igual a la hora del servidor

#### Scenario: Cancelar
- **WHEN** toca «Cancelar»
- **THEN** la cuenta recién creada se borra de Supabase Auth, no queda ningún dato en la base y vuelve a la pantalla de ingreso

#### Scenario: Cancelar con una cuenta en uso
- **WHEN** llega un pedido de cancelar de alguien que ya aceptó los documentos
- **THEN** el backend responde 409 y no borra nada

### Requirement: SG-1.4 Error con Google
El sistema DEBERÁ (SHALL) mostrar “No pudimos ingresar con Google. Intentá nuevamente.” cuando no se concede el permiso o falla la conexión, sin crear ninguna cuenta en Scandalo.

#### Scenario: CP-02.2 Permiso no concedido
- **WHEN** la persona no concede los permisos en la pantalla de Google
- **THEN** vuelve a Scandalo y ve “No pudimos ingresar con Google. Intentá nuevamente.”

#### Scenario: CP-02.3 Falla de conexión
- **WHEN** falla la conexión durante el ingreso
- **THEN** ve el mismo mensaje y no se crea ningún usuario
