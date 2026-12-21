# Diseño: registro-con-correo

## Context

La especificación define el qué (Dominio, SG-1 y CU-01; Arquitectura, sección de seguridad; tabla `USUARIOS` en `docs/especificacion/07b-esquema-de-datos.md`). Arquitectura dice que la web solo habla con el Backend Core, salvo el ingreso con Google, y la tabla de recursos REST no lista el registro: este diseño lo agrega como `POST /auth/registrar`, junto a `POST /auth/ingresar`.

El proyecto de Supabase de desarrollo firma los tokens con ES256 y publica sus claves en `/auth/v1/.well-known/jwks.json`; el registro no necesita la clave `service_role`.

## Goals / Non-Goals

**Goals:** crear la cuenta con una sola solicitud desde la web; dejar la prueba del consentimiento; que un error a mitad de camino se pueda reintentar sin dejar la cuenta trabada.

**Non-Goals:** sesión ni token (cambio 2); Brevo como SMTP (consulta abierta); límites propios de solicitudes por IP (los pone Supabase Auth).

## Decisions

1. **El backend llama a `POST {SUPABASE_URL}/auth/v1/signup` con la clave publicable**, con `redirect_to` a `{WEB_URL}/ingresar?verificada=1` y el nombre en `data`. Alternativa descartada: la API de administración con `service_role`, que crea la cuenta sin enviar el correo de verificación y obliga a guardar un secreto más en el backend.
2. **El correo repetido se detecta en `USUARIOS`** (comparación en minúsculas) antes de llamar a Supabase. Supabase, para no revelar qué correos existen, responde a un correo ya confirmado como si lo hubiera creado; SG-1.3 pide lo contrario, así que la consulta propia es la que decide. El correo se guarda en minúsculas.
3. **Orden: primero Supabase Auth, después `USUARIOS`**, con `insert … on conflict (id) do nothing`. Si la inserción falla, la persona reintenta: Supabase devuelve el mismo id de la cuenta sin confirmar y reenvía el correo, y la fila se crea en el segundo intento. Alternativa descartada: una transacción distribuida, que Supabase Auth no ofrece.
4. **La regla de la contraseña vive en el dominio** (`ReglaContrasena`, con la lista de lo que falta) y la web repite la misma regla solo para avisar antes de enviar. La respuesta 400 trae la lista de faltantes con los mismos textos.
5. **Cliente HTTP con `RestClient` de Spring** detrás de una interfaz `ClienteAuth`, para simularlo en las pruebas sin red. Sin bibliotecas nuevas.
6. **Web:** componente independiente con formularios reactivos; el panel naranja con el logo se arma como componente de diseño reutilizable para ingreso, recuperación y alta del negocio.

## Risks / Trade-offs

- [El correo integrado de Supabase entrega 2 mensajes por hora y solo a las direcciones del equipo del proyecto] → alcanza para probar en desarrollo; Brevo queda como consulta abierta y no cambia el código.
- [Supabase limita los registros por IP y todas las solicitudes salen de la IP de Render] → en desarrollo no se nota; se anota para la medición de la iteración 8.
- [La fila de `USUARIOS` puede faltar si la inserción falló y la persona nunca reintentó] → el cambio 2 (ingreso) crea la fila si falta, con los datos del token.

## Migration Plan

Sin migración. Variables nuevas en Render y en `.env.example`. En el panel de Supabase: URL del sitio = URL de Vercel; redirecciones permitidas = Vercel y `http://localhost:4200/**`.
