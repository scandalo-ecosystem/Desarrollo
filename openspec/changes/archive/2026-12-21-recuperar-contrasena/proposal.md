# Propuesta: recuperar-contrasena

## Why

Quien olvida la contraseña, o quedó bloqueado por los intentos fallidos, necesita volver a entrar sin ayuda (Manual 3.4 y 12: «Esperar 15 minutos o recuperar la contraseña»). Hoy «¿Olvidaste tu contraseña?» lleva a una ruta que no existe. Iteración 1 (Seguridad y cuentas). Cubre CU-03 y SG-4.

## What Changes

- **Pantalla «Recuperá tu contraseña»** (`/recuperar`): se escribe el correo y se pide el enlace (Manual 3.4, pasos 1 y 2).
- **`POST /auth/recuperar`** (pública): pide a Supabase Auth el correo de recuperación con el enlace hacia la web. Responde lo mismo exista o no la cuenta, para no revelar qué correos están registrados.
- **Pantalla «Creá una contraseña nueva»** (`/nueva-contrasena`): el enlace del correo abre esta pantalla con una sesión de recuperación; se escribe la contraseña nueva con las mismas reglas del registro y se guarda (pasos 3 y 4).
- **`POST /auth/nueva-contrasena`**: con el token de recuperación, valida la regla de la contraseña y la cambia en Supabase Auth. Al cambiarla se **reinicia el bloqueo por intentos** de ese correo, como promete el Manual.
- **Validez de una hora (SG-4):** es la vigencia del enlace en Supabase Auth (Authentication → Providers → Email → Email OTP Expiration = 3600 s); se verifica en el panel y se anota.

**Aprobados por el usuario el 2026-12-21 (la especificación no los fija; no hay pantalla en Figma):**
1. **Pedir el enlace:** título «Recuperá tu contraseña», «Escribí el correo de tu cuenta y te mandamos un enlace para crear una contraseña nueva.», botón «Enviar enlace» y «Volver a ingresar». Después de enviar: «Si hay una cuenta con ese correo, te enviamos un enlace. Vale por una hora.»
2. **Contraseña nueva:** título «Creá una contraseña nueva», el campo con «Mostrar» y la ayuda «Al menos 8 caracteres, con letras y números.», botón «Guardar contraseña».
3. **Al guardar:** se cierra la sesión de recuperación y se vuelve a «Ingresá a tu cuenta» con «Tu contraseña quedó cambiada. Ya podés ingresar.», en lugar de entrar directo.
4. **Enlace vencido o usado:** «El enlace venció o ya se usó. Pedí uno nuevo.» con un enlace a `/recuperar`.
5. **Diseño:** las dos pantallas usan el mismo panel de «Ingresá a tu cuenta» (Figma 03).

**Queda afuera:** los correos en español (dependen de configurar Brevo, consulta abierta en `docs/ESTADO.md`; mientras tanto Supabase manda su plantilla en inglés y hasta 2 por hora) y cambiar la contraseña desde el perfil con la sesión iniciada (cambio 6).

## Capabilities

### New Capabilities
- Ninguna.

### Modified Capabilities
- `seguridad/sesion`: recuperación de la contraseña por correo, y el bloqueo por intentos se reinicia al cambiarla.

## Impact

- **backend:** `sg` (servicio y controlador de recuperación, dos llamadas nuevas en el cliente de Supabase Auth, reinicio en `INTENTOS_INGRESO`). Rutas públicas: `/auth/recuperar` y `/auth/nueva-contrasena` (esta última valida el token de recuperación del cuerpo). Sin migración.
- **web:** pantallas `/recuperar` y `/nueva-contrasena`, aviso en `/ingresar`.
- **Supabase:** comprobar la vigencia de 1 hora del enlace en el panel.
