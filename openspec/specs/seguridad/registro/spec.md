# seguridad/registro Specification

## Purpose

Permitir que una persona cree su cuenta de Scandalo con correo y contraseña, dejando constancia de su consentimiento y verificando que el correo le pertenece.

## Requirements

### Requirement: SG-1 Registro con correo
El sistema DEBERÁ (SHALL) permitir crear una cuenta con nombre, correo electrónico y contraseña (mínimo 8 caracteres, con letras y números), siempre que la persona acepte de forma expresa los Términos y Condiciones y la Política de Privacidad. La cuenta queda registrada en Supabase Auth y en la tabla de usuarios con el mismo identificador y la fecha y hora de la aceptación.

#### Scenario: SG-1 Cuenta creada
- **WHEN** la persona completa nombre, un correo no registrado y la contraseña «Cocina2026», acepta los documentos legales y toca «Crear cuenta»
- **THEN** el sistema crea la cuenta pendiente de verificación
- **AND** guarda el usuario con el mismo identificador de Supabase Auth y `consentimiento_at` con la fecha y hora de la aceptación
- **AND** muestra que se envió un correo para verificar la cuenta

#### Scenario: CU-01 E-4 Sin aceptar los documentos legales
- **WHEN** la persona no marcó la aceptación de los Términos y Condiciones y la Política de Privacidad
- **THEN** el botón «Crear cuenta» queda deshabilitado
- **AND** el backend rechaza con 400 una solicitud que llegue sin la aceptación, sin crear la cuenta

#### Scenario: CU-01 E-2 Contraseña corta
- **WHEN** la persona escribe la contraseña «Coc2026» (7 caracteres)
- **THEN** el sistema indica que falta llegar a 8 caracteres y no crea la cuenta

#### Scenario: CU-01 E-2 Contraseña sin números
- **WHEN** la persona escribe la contraseña «CocinaRica»
- **THEN** el sistema indica que falta al menos un número y no crea la cuenta

#### Scenario: CU-01 E-2 Contraseña sin letras
- **WHEN** la persona escribe la contraseña «12345678»
- **THEN** el sistema indica que falta al menos una letra y no crea la cuenta

### Requirement: SG-1.1 Verificación del correo
El sistema DEBERÁ (SHALL) enviar un correo de verificación al registrarse con correo y mantener la cuenta pendiente hasta que la persona lo confirme.

#### Scenario: SG-1.1 Correo enviado
- **WHEN** se crea una cuenta con correo
- **THEN** Supabase Auth envía a ese correo un enlace de verificación
- **AND** la cuenta no puede ingresar hasta confirmarlo

#### Scenario: SG-1.1 Enlace confirmado
- **WHEN** la persona toca el enlace del correo
- **THEN** la cuenta queda verificada
- **AND** la persona vuelve a la pantalla de ingreso de Scandalo con el aviso de que ya puede ingresar

### Requirement: SG-1.3 Correo ya registrado
El sistema DEBERÁ (SHALL) rechazar el registro con un correo que ya tiene cuenta, sin distinguir mayúsculas y minúsculas, con el mensaje “Ya existe una cuenta con ese correo. Iniciá sesión o recuperá tu contraseña.”

#### Scenario: SG-1.3 Correo repetido
- **WHEN** la persona se registra con «Ana@Ejemplo.com» y ya existe un usuario con «ana@ejemplo.com»
- **THEN** el backend responde 409 sin crear otra cuenta
- **AND** la pantalla muestra “Ya existe una cuenta con ese correo. Iniciá sesión o recuperá tu contraseña.”
