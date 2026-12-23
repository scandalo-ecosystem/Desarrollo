# Diseño: usuarios-del-negocio

## Context

`INVITACIONES` y `USUARIO_NEGOCIOS` existen desde V1, con todas las columnas necesarias. `NegocioActivo` trae el rol y el plan de la membresía en cada solicitud. `CanalCorreo` con `CorreoBrevo` ya envía el resumen diario.

## Goals / Non-Goals

**Goals:** sumar personas con un rol sin exponer datos del negocio a quien no fue invitado, y que nunca quede un negocio sin Dueño ni con más de 5 personas.
**Non-Goals:** datos y plan del negocio, eliminar el negocio, varios roles por persona.

## Decisions

- **Token:** 32 bytes al azar en el enlace; en la base se guarda solo su SHA-256, que ocupa los 64 caracteres de la columna. Quien lea la base no puede aceptar invitaciones. Reenviar genera un token nuevo, invalida el anterior y renueva los 7 días.
- **El token va en el fragmento del enlace** (`/invitacion#…`), que el navegador no manda al servidor ni a otros sitios. La web lo guarda en `sessionStorage` hasta aceptar, para conservarlo durante el ingreso o el registro, y viaja en el cuerpo de la solicitud. Si la verificación del correo se abre en otra pestaña, basta con volver a tocar el enlace de la invitación.
- **Rutas:** `GET /negocios/{id}/usuarios`, `PUT` y `DELETE /negocios/{id}/usuarios/{usuarioId}`, `POST /negocios/{id}/invitaciones` (Arquitectura), `PUT` y `DELETE /negocios/{id}/invitaciones/{invitacionId}`, `POST …/reenviar`, `POST /invitaciones/ver` y `POST /invitaciones/aceptar`. El `{id}` tiene que ser el negocio activo; si no, 404 (CP-12).
- **`ver` es pública** y devuelve negocio, rol y si sirve, nunca otras personas. Token desconocido o cancelado: 404, con el mismo texto.
- **Límite de 5 y al menos un Dueño:** cada operación bloquea la fila del negocio (`for no key update`) antes de contar, así dos solicitudes a la vez no se pasan. Se vuelve a controlar al aceptar.
- **Vencida:** se decide con `vence_at` al leer; el estado `VENCIDA` se escribe cuando se la usa o se la reemplaza. No hace falta otra tarea programada.
- **V16:** índice único sobre `(negocio_id, lower(email))` para las `PENDIENTE`.
- **Correo:** se guarda la invitación y después se envía. Si Brevo falla, la invitación queda y la pantalla avisa que se puede reenviar. Sin clave de Brevo, como en las PC de desarrollo, avisa lo mismo.
- **Abuso:** las invitaciones comparten los 300 correos diarios con el resumen. Tope de 20 envíos por negocio y por día, contando reenvíos, en memoria.
- **Web:** ruta `/negocio/usuarios` con guarda de Dueño. En plan básico se ve bloqueada, con el aviso del plan. Quien pierde el acceso mientras trabaja recibe 403 y la web recarga su lista de negocios.

## Risks / Trade-offs

- [La persona se registra con otro correo] → La pantalla muestra a qué correo se envió, en parte tapado, y ofrece cambiar de cuenta.
- [Un segundo Dueño puede quitar al primero] → Es lo que implica el rol; el selector pide confirmación y lo explica.
- [Correo en spam por no tener dominio propio] → «Reenviar» y el aviso de revisar spam. Se arregla con el dominio.
