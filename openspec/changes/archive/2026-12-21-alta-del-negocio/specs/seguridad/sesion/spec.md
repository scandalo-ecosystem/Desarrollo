## ADDED Requirements

### Requirement: Destino después de ingresar
Después de un ingreso correcto, la web SHALL llevar al usuario al alta del negocio si no pertenece a ninguno, o al Dashboard de su primer negocio si pertenece a alguno. La elección entre varios negocios llega con SG-5.

#### Scenario: Usuario con negocio
- **WHEN** el Dueño de «Donato Resto» ingresa con su correo y contraseña
- **THEN** llega al Dashboard de «Donato Resto»

#### Scenario: Usuario sin negocio
- **WHEN** un usuario recién verificado ingresa por primera vez
- **THEN** llega a «Contanos de tu negocio»
