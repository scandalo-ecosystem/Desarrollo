## ADDED Requirements

### Requirement: SG-3 Inicio de sesión con Google
El sistema DEBERÁ (SHALL) permitir ingresar con Google, con la autenticación a cargo de Supabase Auth, y mantener la sesión igual que con correo hasta que la persona la cierre.

#### Scenario: CU-02 S-1 Usuario con un negocio
- **WHEN** una persona con cuenta y un negocio toca «Continuar con Google» y se identifica
- **THEN** ve el dashboard de su negocio
- **AND** al volver a abrir la aplicación sigue con la sesión iniciada

#### Scenario: Código usado o vencido
- **WHEN** se abre la dirección de regreso con un código ya usado, vencido o iniciado en otro navegador
- **THEN** la sesión no se inicia y se muestra “No pudimos ingresar con Google. Intentá nuevamente.”
