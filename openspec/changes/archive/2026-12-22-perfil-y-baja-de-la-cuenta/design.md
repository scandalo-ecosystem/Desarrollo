# Diseño: perfil-y-baja-de-la-cuenta

## Context

El backend habla con Supabase Auth con la clave publicable. Esa clave alcanza para cambiar la contraseña con el token de la persona, pero no para borrar una cuenta: `DELETE /auth/v1/admin/users/{id}` pide la clave secreta. Las tablas de comprobantes, movimientos, pedidos y ajustes referencian a `USUARIOS`, varias con la columna obligatoria, así que borrar la fila rompería la historia del negocio. `GET /me` crea la fila de `USUARIOS` cuando falta, y un token ya emitido se sigue aceptando hasta que vence.

## Goals / Non-Goals

**Goals:** el perfil de Figma 14; una baja real en Supabase y en la base; que una falla no deje la baja a medias.
**Non-Goals:** eliminar un negocio o asignar otro Dueño (iteración 6), foto, envío del resumen.

## Decisions

- **API:** `GET /me/perfil`, `PATCH /me` `{nombre?, recibeResumen?}`, `POST /me/contrasena` `{actual, nueva}`, `GET /me/datos` y `DELETE /me` `{email}`. El usuario sale siempre del token; ninguna ruta recibe un id.
- **Baja con clave secreta de Supabase**, usada solo en el adaptador que borra la cuenta. Alternativa descartada: una función SQL que borre en `auth.users`; evita el secreto, pero depende del esquema interno de Supabase y no se puede probar contra la base local. Sin la clave cargada, el backend arranca igual y `DELETE /me` responde 503.
- **Fila anónima en lugar de borrarla:** nombre «Cuenta eliminada», correo `eliminada-{id}@cuenta.invalid`, sin foto y sin resumen. Mantiene las referencias, libera el correo y permite reconocer la baja: con esa fila, el backend responde 401 y no recrea el usuario. El control va en un punto común a todas las rutas con sesión.
- **Orden de la baja, en una transacción:** bloquear las filas Dueño de sus negocios, comprobar que no sea el único, borrar membresías e intentos de ingreso, anonimizar, y por último llamar a Supabase. Si Supabase falla, la transacción se deshace. Si Supabase ya no tiene la cuenta (404), se toma como borrada, para que reintentar funcione.
- **Contraseña actual:** se verifica con el mismo camino que el ingreso, con el contador y el bloqueo de `INTENTOS_INGRESO`; la sesión que abre esa verificación se cierra. El cambio se hace con el token de la persona. Queda por comprobar contra Supabase real si las sesiones de otros dispositivos se cierran.
- **Web:** `/perfil` va dentro del marco con una guarda que pide solo la sesión. Sin negocio, el marco oculta las secciones de Administración.

## Risks / Trade-offs

- [La clave secreta da acceso total al proyecto de Supabase] → Solo en variables de entorno del backend, nunca en la web, en los logs ni en el repositorio.
- [Supabase borra la cuenta y después falla la confirmación de la transacción] → Muy poco probable; la persona ya no puede ingresar y la fila se anonimiza a mano. Queda registrado en el log con el id, sin el correo.
- [Un Dueño único no puede darse de baja hasta la iteración 6] → No hay usuarios reales antes; se anota como requisito previo a la puesta en producción.
