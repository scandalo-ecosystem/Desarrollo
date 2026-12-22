## ADDED Requirements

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
