# Propuesta: ingreso-con-correo

## Why

Con la cuenta creada (`registro-con-correo`), la persona tiene que poder entrar a Scandalo y quedarse adentro hasta que salga. Es la puerta de todo lo demás: desde acá el backend sabe quién hace cada solicitud. Iteración 1 (Seguridad y cuentas). Cubre CU-02 (flujo con correo, E-1 y E-2), CU-07, SG-3, SG-3.1, SG-3.2 y SG-9, y los casos CP-01.1 a CP-01.6.

## What Changes

- Pantalla **Ingresá a tu cuenta** (`/ingresar`) según la Figura 3 del Manual y la pantalla 03 de Figma: correo, contraseña con «Mostrar», «¿Olvidaste tu contraseña?» (lleva a `/recuperar`, que se construye en el cambio 5) e «Ingresar».
- `POST /auth/ingresar`: revisa el bloqueo en `INTENTOS_INGRESO`, valida las credenciales con Supabase Auth, cuenta los intentos fallidos y bloquea 15 minutos al quinto seguido; un ingreso correcto reinicia el contador.
- `POST /auth/reenviar-verificacion` para la cuenta sin verificar (SG-3.2), `POST /auth/renovar` para mantener la sesión (SG-3) y `POST /auth/salir` para cerrarla (SG-9).
- El backend valida el JWT de Supabase en cada solicitud que no sea pública; `GET /me` devuelve el usuario. La web guarda la sesión, adjunta el token, lo renueva y vuelve al ingreso si la sesión venció.
- Medición de la memoria del backend en Render (consulta respondida: «Medirla en iteración 1»).

**Textos que la especificación no fija (aprobados por el usuario el 2026-12-21):**
- Bloqueo (CP-01.4 pide «informar cuándo reintentar»): «Por seguridad, el ingreso quedó bloqueado por 15 minutos. Podés volver a intentar a las 21:35.»
- Cuenta sin verificar (SG-3.2): «Tu cuenta todavía no está verificada. Abrí el correo que te enviamos o pedí uno nuevo.» con el botón «Reenviar el correo de verificación», y al reenviar: «Te enviamos un correo nuevo.»

**Pantalla provisoria:** después de ingresar, la persona llega a `/inicio`, con su nombre y el botón para cerrar sesión. El cambio 3 (`alta-del-negocio`) la reemplaza por el alta del negocio o el menú lateral, y el cambio 4 por la elección del negocio (CU-02 pasos 3 y 4, E-3 y CP-01.7).

**Queda afuera:** Google (cambio 7), recuperar la contraseña (cambio 5), negocios del usuario y `GET /me/negocios` (cambios 3 y 4), dashboard (iteración 7).

## Capabilities

### New Capabilities
- `seguridad/sesion`: ingreso con correo y contraseña, bloqueo por intentos, cuenta sin verificar, sesión que se mantiene y cierre de sesión.

### Modified Capabilities
- Ninguna. (El registro suma un dato interno al alta en Supabase, sin cambiar su comportamiento visible.)

## Impact

- **backend:** `sg` (servicio de sesión, repositorio de `INTENTOS_INGRESO`, más llamadas en el cliente de Supabase Auth), `comun` (seguridad con JWT). Dependencia nueva de Spring: `spring-boot-starter-oauth2-resource-server`. Sin migración: la tabla existe desde V1.
- **web:** pantalla de ingreso completa, `/inicio`, servicio de sesión, interceptor y guarda de ruta.
- **Render:** registro periódico de la memoria en los logs.
