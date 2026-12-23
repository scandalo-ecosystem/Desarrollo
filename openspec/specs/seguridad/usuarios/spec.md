# seguridad/usuarios Specification

## Purpose

Que el Dueño sume a las personas que trabajan en su negocio, cada una con su rol, y administre sus accesos.

## Requirements

### Requirement: Usuarios del negocio (SG-6)
El sistema SHALL mostrar al Dueño las personas del negocio con su nombre, correo y rol, las invitaciones pendientes con sus días hasta vencer y cuántos lugares del plan están ocupados. SHALL exigir el rol Dueño y el plan avanzado.

#### Scenario: Lista
- **WHEN** el Dueño de «Donato Resto», con otras dos personas y una invitación pendiente, abre «Usuarios»
- **THEN** ve las tres personas, la invitación como «Pendiente» con «Vence en 5 días» y «4 de 5 usuarios del plan»

#### Scenario: Encargado
- **WHEN** un Encargado pide la lista a la API
- **THEN** recibe 403 con «Tu rol no permite hacer esto.»

#### Scenario: Plan básico
- **WHEN** el Dueño de un negocio con plan básico abre «Usuarios»
- **THEN** la ve bloqueada con el aviso del plan avanzado, y la API responde 403

#### Scenario: Otro negocio (CP-12)
- **WHEN** el Dueño del negocio A pide los usuarios del negocio B
- **THEN** recibe 404

### Requirement: Invitar por correo (CU-05)
El Dueño SHALL poder invitar a una persona con su correo y el rol Encargado o Cocinero. El sistema SHALL enviarle un enlace que vence a los 7 días, y SHALL permitir reenviarlo, cambiarle el rol y cancelarlo. Las personas y las invitaciones vigentes SHALL sumar 5 como máximo.

#### Scenario: Invitación enviada
- **WHEN** el Dueño invita a pablo.sosa@correo.com como Cocinero
- **THEN** la invitación queda «Pendiente», con «Vence en 7 días», y sale el correo

#### Scenario: E-1 Límite alcanzado
- **WHEN** hay 5 lugares ocupados e invita a otra persona
- **THEN** no se crea la invitación y el sistema ofrece quitar a alguien

#### Scenario: E-2 Ya pertenece
- **WHEN** invita el correo de alguien que ya está en el negocio
- **THEN** no se crea la invitación y se avisa que ya pertenece

#### Scenario: Ya invitada
- **WHEN** invita un correo que ya tiene una invitación vigente
- **THEN** no se crea otra y se avisa que se puede reenviar

#### Scenario: E-3 Vencida
- **WHEN** pasaron 7 días y el Dueño toca «Reenviar»
- **THEN** sale un enlace nuevo por otros 7 días y el anterior deja de servir

#### Scenario: Falla el correo
- **WHEN** Brevo no acepta el envío
- **THEN** la invitación queda pendiente y se avisa que no salió y que se puede reenviar

### Requirement: Aceptar la invitación (CU-05)
Quien recibe el enlace SHALL ver el nombre del negocio y el rol ofrecido, y SHALL poder aceptar ingresando o registrándose con el correo invitado. Al aceptar SHALL quedar en el negocio con ese rol. Cada invitación SHALL servir una sola vez.

#### Scenario: Persona sin cuenta
- **WHEN** abre el enlace, crea su cuenta con ese correo y acepta
- **THEN** entra a «Donato Resto» como Cocinero, sin pasar por el alta de un negocio

#### Scenario: Persona con cuenta
- **WHEN** abre el enlace con la sesión iniciada y acepta
- **THEN** el negocio aparece en su menú con el rol ofrecido

#### Scenario: Otro correo
- **WHEN** intenta aceptar con una cuenta de otro correo
- **THEN** no entra al negocio y se le pide usar el correo invitado

#### Scenario: Enlace vencido, cancelado o usado
- **WHEN** abre un enlace que ya no sirve
- **THEN** ve que la invitación no está disponible y que puede pedirle otra al Dueño

### Requirement: Cambiar el rol y quitar el acceso (SG-6)
El Dueño SHALL poder cambiar el rol de una persona, también a Dueño, y quitarle el acceso, con una confirmación. Los cambios SHALL valer desde la solicitud siguiente. El negocio SHALL conservar siempre al menos un Dueño.

#### Scenario: S-1 Cambiar el rol
- **WHEN** el Dueño pasa a Martín Ríos de Cocinero a Encargado y confirma
- **THEN** Martín puede cargar comprobantes sin volver a ingresar

#### Scenario: S-2 Quitar el acceso
- **WHEN** el Dueño quita el acceso a Laura Gómez y confirma
- **THEN** Laura deja de ver el negocio, y lo que cargó se conserva

#### Scenario: E-4 Único Dueño
- **WHEN** el único Dueño intenta quitarse el acceso o cambiarse el rol
- **THEN** no se permite y se le pide asignar antes otro Dueño

#### Scenario: Dos cambios a la vez
- **WHEN** los dos Dueños de un negocio se quitan el acceso al mismo tiempo
- **THEN** uno de los dos cambios se rechaza y queda un Dueño
