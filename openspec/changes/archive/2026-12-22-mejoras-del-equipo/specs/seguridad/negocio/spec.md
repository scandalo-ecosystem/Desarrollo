## ADDED Requirements

### Requirement: Salida del alta de negocio (SG-2)
El sistema SHALL mostrar el formulario de alta centrado, sin el panel de presentación, y con una forma de salir sin crear el negocio.

#### Scenario: Primer negocio
- **WHEN** quien todavía no tiene negocios toca «Cerrar sesión»
- **THEN** vuelve al ingreso

#### Scenario: Otro negocio
- **WHEN** quien ya tiene un negocio toca «Volver»
- **THEN** vuelve a la pantalla anterior o, si no hay, al Dashboard
