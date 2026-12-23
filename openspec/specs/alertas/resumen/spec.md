# alertas/resumen Specification

## Purpose

Avisar por correo, una vez por día, las alertas críticas nuevas a quien no entró a Scandalo.

## Requirements

### Requirement: AN-3 Resumen diario por correo
Desde las 08:00 de la Argentina, el sistema SHALL enviar a cada Dueño y Encargado un único correo por día con las alertas críticas sin resolver creadas desde su resumen anterior.

#### Scenario: Críticas nuevas
- **WHEN** son las 08:00 y hay dos alertas críticas desde ayer y una de advertencia
- **THEN** el correo muestra las dos críticas, con el nombre del negocio y un botón a «Reportes y alertas»

#### Scenario: Una vez por día
- **WHEN** el servidor se reinicia o vuelve a revisar después de enviar
- **THEN** no se manda otro correo ese día

#### Scenario: Sin novedades
- **WHEN** no hay críticas nuevas, o ya se resolvieron
- **THEN** no se envía correo

#### Scenario: Aparece después del resumen
- **WHEN** se genera una crítica a las 10:00
- **THEN** va en el resumen del día siguiente

#### Scenario: Varios negocios
- **WHEN** una persona tiene críticas nuevas en dos negocios
- **THEN** recibe un solo correo, separado por negocio

#### Scenario: Servidor dormido
- **WHEN** el servidor estaba suspendido a las 08:00
- **THEN** el correo sale cuando vuelve a estar activo ese día

### Requirement: AN-3 Destinatarios
Cada persona SHALL recibir solo lo que puede ver, y el correo SHALL respetar las preferencias del negocio y de la persona.

#### Scenario: Encargado
- **WHEN** hay una crítica de margen y una de aumento de precio
- **THEN** el Encargado recibe solo la de aumento; si solo hay de margen, no recibe correo

#### Scenario: Cocinero
- **WHEN** hay críticas nuevas
- **THEN** el Cocinero no recibe correo

#### Scenario: Desactivado
- **WHEN** la persona lo desactivó en su perfil, o el Dueño lo desactivó para el negocio
- **THEN** no recibe esas alertas por correo, y siguen en la bandeja

#### Scenario: Otro negocio (CP-12)
- **WHEN** hay críticas en un negocio ajeno
- **THEN** no figuran en su correo

### Requirement: AN-3 Falla del envío
Una falla del servicio de correo SHALL NOT perder alertas ni afectar al resto del sistema.

#### Scenario: El servicio falla
- **WHEN** Brevo no responde o rechaza el envío
- **THEN** se reintenta en la revisión siguiente, con las mismas alertas

#### Scenario: Sin precios ni datos ajenos
- **WHEN** se arma el correo
- **THEN** no incluye precios ni las direcciones de otros destinatarios
