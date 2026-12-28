# seguridad/sesion Specification

## Purpose

Permitir que una persona con cuenta verificada ingrese con correo y contraseña, proteger la cuenta contra intentos repetidos y mantener la sesión abierta hasta que la cierre.

## Requirements

### Requirement: SG-3 Inicio de sesión con correo
El sistema DEBERÁ (SHALL) permitir ingresar con correo y contraseña a una cuenta verificada y mantener la sesión iniciada en el dispositivo hasta que el usuario la cierre.

#### Scenario: CP-01.1 Correo y clave correctos
- **WHEN** un usuario con la cuenta verificada ingresa su correo y su contraseña correcta
- **THEN** el sistema inicia la sesión y abre la pantalla de inicio
- **AND** el contador de intentos fallidos de ese correo queda en 0

#### Scenario: SG-3 La sesión sigue abierta
- **WHEN** el usuario cierra el navegador y lo vuelve a abrir en el mismo dispositivo
- **THEN** sigue con la sesión iniciada, sin volver a ingresar

#### Scenario: SG-3 Solicitud sin sesión
- **WHEN** llega al backend una solicitud a un recurso protegido sin token o con un token vencido o inválido
- **THEN** el backend responde 401
- **AND** la web lleva a la pantalla de ingreso si no puede renovar la sesión

### Requirement: SG-3.1 Bloqueo por intentos fallidos
El sistema DEBERÁ (SHALL) responder “Correo o contraseña incorrectos.” ante datos incorrectos, contar los intentos fallidos seguidos de cada correo y bloquear el ingreso por 15 minutos al quinto. Un ingreso correcto reinicia el contador.

#### Scenario: CP-01.2 Clave incorrecta
- **WHEN** el usuario ingresa una contraseña que no corresponde, por primera vez
- **THEN** el sistema muestra “Correo o contraseña incorrectos.”
- **AND** el contador de ese correo queda en 1

#### Scenario: CP-01.3 Cuatro fallidos y después la clave correcta
- **WHEN** el usuario falla cuatro veces seguidas y después ingresa la contraseña correcta
- **THEN** ingresa
- **AND** el contador vuelve a 0

#### Scenario: CP-01.4 Quinto intento fallido seguido
- **WHEN** el usuario falla por quinta vez seguida
- **THEN** el ingreso queda bloqueado 15 minutos
- **AND** aun con la contraseña correcta el backend responde 423 sin consultar a Supabase Auth
- **AND** la pantalla informa a qué hora puede volver a intentar

#### Scenario: CP-01.5 Clave correcta 15 minutos después del bloqueo
- **WHEN** pasaron 15 minutos desde el bloqueo y el usuario ingresa la contraseña correcta
- **THEN** ingresa y el contador vuelve a 0

#### Scenario: SG-3.1 Correo sin cuenta
- **WHEN** alguien ingresa un correo que no tiene cuenta
- **THEN** el sistema responde igual que con una contraseña incorrecta y cuenta el intento, sin revelar que el correo no existe

### Requirement: SG-3.2 Cuenta sin verificar
El sistema DEBERÁ (SHALL) avisar que la cuenta no está verificada cuando el correo y la contraseña son correctos pero el correo no se confirmó, y ofrecer reenviar el correo de verificación.

#### Scenario: CP-01.6 Cuenta sin verificar
- **WHEN** el usuario ingresa con la contraseña correcta de una cuenta que no confirmó el correo
- **THEN** el sistema muestra que la cuenta no está verificada, con la opción de reenviar el correo de verificación
- **AND** no cuenta un intento fallido

#### Scenario: SG-3.2 Reenvío del correo
- **WHEN** el usuario toca la opción de reenviar
- **THEN** Supabase Auth envía un correo de verificación nuevo a esa dirección
- **AND** la pantalla confirma el envío

### Requirement: SG-9 Cierre de sesión
El sistema DEBERÁ (SHALL) permitir cerrar la sesión desde cualquier pantalla con sesión iniciada.

#### Scenario: SG-9 Cerrar sesión
- **WHEN** el usuario toca el botón para cerrar sesión
- **THEN** la sesión se invalida en Supabase Auth y se borra del dispositivo
- **AND** la web lleva a la pantalla de ingreso y ya no puede usar el token anterior para renovar la sesión

### Requirement: Destino después de ingresar
Después de un ingreso correcto, la web SHALL llevar al usuario al alta del negocio si no pertenece a ninguno, o al Dashboard de su primer negocio si pertenece a alguno. La elección entre varios negocios llega con SG-5.

#### Scenario: Usuario con negocio
- **WHEN** el Dueño de «Donato Resto» ingresa con su correo y contraseña
- **THEN** llega al Dashboard de «Donato Resto»

#### Scenario: Usuario sin negocio
- **WHEN** un usuario recién verificado ingresa por primera vez
- **THEN** llega a «Contanos de tu negocio»

### Requirement: Recuperación de contraseña (SG-4)
El sistema SHALL enviar al correo registrado un enlace para definir una contraseña nueva, válido por una hora. La respuesta al pedido SHALL ser la misma exista o no una cuenta con ese correo. La contraseña nueva SHALL cumplir la misma regla del registro (SG-1.1).

#### Scenario: Pedir el enlace
- **WHEN** una persona escribe en «Recuperá tu contraseña» el correo de su cuenta y toca «Enviar enlace»
- **THEN** Supabase Auth le envía el enlace y la pantalla muestra «Si hay una cuenta con ese correo, te enviamos un enlace. Vale por una hora.»

#### Scenario: Correo sin cuenta
- **WHEN** se pide el enlace para un correo que no tiene cuenta
- **THEN** la pantalla muestra el mismo mensaje y la API responde igual que con un correo registrado

#### Scenario: Definir la contraseña nueva
- **WHEN** la persona abre el enlace dentro de la hora, escribe una contraseña que cumple la regla y toca «Guardar contraseña»
- **THEN** la contraseña cambia, la sesión de recuperación se cierra y vuelve a «Ingresá a tu cuenta» con «Tu contraseña quedó cambiada. Ya podés ingresar.»

#### Scenario: Contraseña que no cumple la regla
- **WHEN** la contraseña nueva no tiene números
- **THEN** la pantalla muestra lo que falta, igual que en el registro, y no la guarda

#### Scenario: Enlace vencido o usado
- **WHEN** la persona abre un enlace de más de una hora o que ya usó
- **THEN** ve «El enlace venció o ya se usó. Pedí uno nuevo.» con el enlace para pedir otro

### Requirement: El cambio de contraseña desbloquea el ingreso
Cambiar la contraseña por recuperación SHALL reiniciar los intentos fallidos y el bloqueo de ese correo (Manual 12: «Esperar 15 minutos o recuperar la contraseña»).

#### Scenario: Cuenta bloqueada que recupera la contraseña
- **WHEN** una cuenta bloqueada por 5 intentos fallidos define una contraseña nueva por recuperación
- **THEN** puede ingresar en seguida con la contraseña nueva, sin esperar los 15 minutos

### Requirement: SG-3 Inicio de sesión con Google
El sistema DEBERÁ (SHALL) permitir ingresar con Google, con la autenticación a cargo de Supabase Auth, y mantener la sesión igual que con correo hasta que la persona la cierre.

#### Scenario: CU-02 S-1 Usuario con un negocio
- **WHEN** una persona con cuenta y un negocio toca «Continuar con Google» y se identifica
- **THEN** ve el dashboard de su negocio
- **AND** al volver a abrir la aplicación sigue con la sesión iniciada

#### Scenario: Código usado o vencido
- **WHEN** se abre la dirección de regreso con un código ya usado, vencido o iniciado en otro navegador
- **THEN** la sesión no se inicia y se muestra “No pudimos ingresar con Google. Intentá nuevamente.”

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
