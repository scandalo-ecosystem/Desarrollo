# Diseño: recuperar-contrasena

## Context

Supabase Auth ya maneja las cuentas (`registro-con-correo`, `ingreso-con-correo`); el backend habla con él por `ClienteAuthSupabase` con la clave publicable y guarda los intentos en `INTENTOS_INGRESO`. Supabase ofrece `POST /auth/v1/recover` (manda el correo con el enlace) y `PUT /auth/v1/user` (cambia la contraseña con el token del usuario). El enlace vuelve a la web con los tokens en el fragmento de la URL (`#access_token=…&refresh_token=…&type=recovery`) o con el error (`#error_code=otp_expired`). Las URL de retorno `http://localhost:4200/**` y `https://scandalo-web.vercel.app/**` ya están permitidas.

## Goals / Non-Goals

**Goals:** pedir el enlace sin revelar cuentas; cambiar la contraseña con la regla de SG-1.1; desbloquear el ingreso.
**Non-Goals:** correos en español (Brevo), cambio de contraseña desde el perfil (cambio 6).

## Decisions

- **`POST /auth/recuperar {email}` → 204 siempre** (salvo datos inválidos, 400). Normaliza el correo y llama a `/auth/v1/recover?redirect_to={WEB_URL}/nueva-contrasena`. Si Supabase falla o limita la cantidad de correos, se registra en el log y se responde 204 igual: un 429 de Supabase revelaría que el correo existe. Alternativa descartada: la web llamando directo a Supabase, que deja la lógica repartida y no permite reiniciar los intentos.
- **`POST /auth/nueva-contrasena {tokenAcceso, contrasena}`** (pública en Spring Security, porque el token de recuperación llega en el cuerpo y no es una sesión de la web): valida la regla con `ReglaContrasena` (400 con lo que falta), llama a `PUT /auth/v1/user` con ese token (401 de Supabase → 401 «El enlace venció o ya se usó. Pedí uno nuevo.»), obtiene el correo con `GET /auth/v1/user`, reinicia los intentos de ese correo y cierra la sesión de recuperación (`/auth/v1/logout`). Responde 204.
- **Web:** `/nueva-contrasena` lee el fragmento una sola vez y lo borra de la barra de direcciones (`history.replaceState`) para que el token no quede en el historial. Sin token o con `error_code`, muestra el aviso de enlace vencido. La regla de la contraseña es la misma de `regla-contrasena.ts`.
- **Vigencia:** se comprueba en el panel de Supabase que «Email OTP Expiration» sea 3600 s (es el valor por defecto) y se anota en `docs/SERVICIOS.md`.

## Risks / Trade-offs

- [El correo de Supabase admite 2 por hora y sale en inglés] → La prueba real se hace con la cuenta del usuario y un solo pedido; los correos en español quedan atados a Brevo.
- [Las sesiones abiertas en otros dispositivos siguen activas después del cambio] → Supabase las mantiene hasta que venzan; cerrar todas las sesiones es parte del perfil (cambio 6).
