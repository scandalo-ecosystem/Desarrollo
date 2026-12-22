# Diseño: acceso-desarrolladores

## Context

La web publicada en Vercel y el backend de Render son accesibles para cualquiera que tenga la dirección. La identidad la comprueba Supabase Auth. `CuentaVigenteConfig` ya revisa cada solicitud con sesión.

## Goals / Non-Goals

**Goals:** que solo la lista use la versión publicada; saber quién entró; poder quitarlo sin tocar el resto.
**Non-Goals:** reemplazar el ingreso; auditar el uso del producto.

## Decisions

- **Tablas sin `negocio_id`**, como `INTENTOS_INGRESO`: son técnicas y existen antes de elegir un negocio. RLS activado sin políticas en la misma migración, porque V4 solo alcanzó a las tablas de ese momento.
  - `desarrolladores_aut`: `id`, `email` (único, en minúsculas), `nombre` opcional, `activo`, `created_at`.
  - `log_desarrolladores`: `id`, `email`, `evento` (`PASO`, `RECHAZADO`, `INGRESO`, `SOLICITUD_RECHAZADA`), `navegador` (hasta 300 caracteres), `sesion_id` (único), `created_at`, con índice por fecha.
- **`POST /acceso-desarrolladores` `{email}`:** 204 o 403, y anota el resultado. `GET` dice si el control está prendido, para que la web sepa si mostrar la pantalla.
- **Control real en el servidor.** Las rutas públicas que reciben un correo lo comparan con la lista antes de llamar a Supabase. Las solicitudes con sesión comparan el correo del token, ya verificado. Así también queda cubierto el ingreso con Google, que no pasa por el backend. Responden 403 con el detalle `desarrollador_no_autorizado`; la web cierra la sesión y vuelve a la puerta.
- **Un ingreso por sesión:** el evento `INGRESO` se anota con la primera solicitud de cada sesión de Supabase (`session_id` del token). Así también cuenta el ingreso con Google.
- **Cerrar la sesión** queda permitido aunque el correo no esté en la lista.
- **La web recuerda el paso** en `localStorage` solo por comodidad: no da permisos.
- **Limpieza:** al anotar un evento se borran los de más de 90 días.
- **Tope:** hasta 10 rechazos por minuto en total; después la puerta responde 429 sin anotar, para que nadie llene la tabla. Los correos autorizados pasan siempre, y su paso se anota una vez por minuto.

## Risks / Trade-offs

- [La puerta revela si un correo está autorizado] → Es inevitable con este diseño; saberlo no alcanza para entrar.
- [El log guarda correos de personas que no son del equipo] → Solo correo y navegador, por 90 días.
- [El backend gratuito se duerme a los 15 minutos] → La puerta tarda cerca de un minuto en responder la primera vez: la web avisa «Cargando Scandalo… La primera vez puede tardar cerca de un minuto.»
- [La cuenta es la misma en la PC y en la versión publicada, pero las bases son distintas] → Cada uno crea su negocio de nuevo en la publicada. Eliminar la cuenta en un lado la borra de Supabase para los dos.
