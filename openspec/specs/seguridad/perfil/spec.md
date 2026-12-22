# seguridad/perfil Specification

## Purpose

Permitir que cada persona vea y corrija sus datos personales, cambie su contraseña, descargue una copia de sus datos y elimine su cuenta, según los derechos de la Ley 25.326.

## Requirements

### Requirement: Datos personales (SG-7)
El sistema SHALL permitir modificar el nombre y SHALL mostrar el correo sin permitir cambiarlo. El nombre SHALL ser obligatorio y de hasta 120 caracteres.

#### Scenario: Cambiar el nombre
- **WHEN** la persona cambia su nombre y toca «Guardar cambios»
- **THEN** ve «Guardamos tus cambios.» y el menú muestra el nombre nuevo

#### Scenario: Nombre vacío
- **WHEN** borra el nombre y toca «Guardar cambios»
- **THEN** el sistema no lo guarda y avisa que falta el nombre

### Requirement: Cambio de contraseña (SG-7)
El sistema SHALL pedir la contraseña actual para definir una nueva, y la nueva SHALL cumplir la regla de SG-1. Una contraseña actual incorrecta SHALL contar como intento fallido con el bloqueo de SG-3.1.

#### Scenario: Cambio correcto
- **WHEN** escribe bien la contraseña actual y dos veces una nueva que cumple la regla
- **THEN** la contraseña cambia, ve «Tu contraseña quedó cambiada.» y sigue con la sesión abierta en ese dispositivo

#### Scenario: Contraseña actual incorrecta
- **WHEN** la contraseña actual no es la correcta
- **THEN** ve «La contraseña actual no es correcta.» y la contraseña no cambia

#### Scenario: Quinto intento fallido
- **WHEN** falla por quinta vez seguida la contraseña actual
- **THEN** el cambio y el ingreso con ese correo quedan bloqueados 15 minutos

#### Scenario: Las contraseñas no coinciden
- **WHEN** la nueva y su repetición son distintas
- **THEN** ve «Las contraseñas no coinciden.» y no se envía el cambio

### Requirement: Resumen diario por correo
El sistema SHALL permitir que cada persona active o desactive el resumen diario por correo, sin afectar a los demás usuarios del negocio.

#### Scenario: Desactivar el resumen
- **WHEN** la persona desactiva «Resumen diario por correo»
- **THEN** la preferencia queda guardada y se mantiene al recargar

### Requirement: Descarga de los datos personales (SG-7)
El sistema SHALL entregar a la persona autenticada una copia de sus datos personales, sus negocios y sus roles, y SHALL NOT incluir datos de otras personas.

#### Scenario: Descargar mis datos
- **WHEN** toca «Descargar mis datos»
- **THEN** se descarga `scandalo-mis-datos.json` con sus datos, sus negocios y el rol en cada uno

### Requirement: Baja de la cuenta (SG-7)
El sistema SHALL eliminar la cuenta a pedido de la persona, salvo que sea el único Dueño de un negocio. Al eliminarla SHALL borrar la cuenta en Supabase Auth, las membresías y los datos personales, y SHALL conservar los registros de los negocios sin datos que la identifiquen. Si una parte falla, SHALL NOT quedar una baja a medias en la base.

#### Scenario: Único Dueño
- **WHEN** la persona es la única con rol Dueño en «Donato Resto» y «Donato Delivery»
- **THEN** ve «Sos el único Dueño de Donato Resto y Donato Delivery. Antes de eliminar la cuenta, asigná otro Dueño o eliminá esos negocios.», el botón está deshabilitado y la API rechaza la baja con 409

#### Scenario: Baja confirmada
- **WHEN** una persona que no es única Dueña de ningún negocio escribe su correo en la ventana y confirma
- **THEN** la cuenta se elimina, la sesión se cierra y ve «Tu cuenta quedó eliminada.»

#### Scenario: Token todavía vigente después de la baja
- **WHEN** llega una solicitud con el token de una cuenta eliminada
- **THEN** la API responde 401 y no vuelve a crear el usuario

#### Scenario: Supabase no responde
- **WHEN** falla el borrado en Supabase Auth
- **THEN** la persona ve un aviso para reintentar y sus datos y membresías siguen como estaban

#### Scenario: Volver a registrarse
- **WHEN** alguien se registra con el correo de una cuenta eliminada
- **THEN** se crea una cuenta nueva, sin acceso a los negocios anteriores

### Requirement: Acceso al perfil
El perfil SHALL estar disponible para toda persona con sesión iniciada, tenga o no un negocio, y SHALL permitir cerrar la sesión (SG-9).

#### Scenario: Sin negocio
- **WHEN** una persona sin negocios toca «Mi perfil» en la pantalla del alta
- **THEN** se abre su perfil y puede descargar sus datos o eliminar la cuenta

### Requirement: Foto y forma de ingreso
El sistema DEBERÁ (SHALL) mostrar en «Mi perfil» la foto importada de Google y la forma de ingreso de la cuenta (SG-1.2, SG-7).

#### Scenario: Cuenta solo de Google
- **WHEN** una persona que ingresa solo con Google abre «Mi perfil»
- **THEN** ve su foto, la etiqueta «Ingresa con Google» y «Ingresás con Google, así que tu cuenta de Scandalo no tiene contraseña.» en lugar del formulario

#### Scenario: Cuenta con las dos formas
- **WHEN** una persona que tiene contraseña y también ingresó con Google abre «Mi perfil»
- **THEN** ve «Ingresa con Google o con correo y contraseña» y puede cambiar su contraseña

#### Scenario: Foto que no carga
- **WHEN** la cuenta no tiene foto o la dirección no responde
- **THEN** se muestran las iniciales del nombre
