# seguridad/pagina-publica Specification

## Purpose

Presentar Scandalo a quien llega a la dirección principal sin haber ingresado, y llevarlo al registro o al ingreso.

## Requirements

### Requirement: Página pública de presentación
El sistema SHALL mostrar en `/`, sin sesión, qué hace Scandalo, cómo funciona, los planes con sus precios, preguntas frecuentes y los enlaces a los documentos legales.

#### Scenario: Visitante
- **WHEN** alguien sin sesión abre la dirección principal
- **THEN** ve la presentación, con «Iniciar sesión» y «Registrarse»

#### Scenario: Con la sesión abierta
- **WHEN** la abre quien ya ingresó
- **THEN** va directo a la aplicación
