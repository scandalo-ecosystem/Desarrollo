# Diseño: ingreso-con-google

## Context

El ingreso con correo pasa por el Backend Core para contar intentos. Arquitectura fija que Google va directo entre el navegador y Supabase Auth, con la clave pública. La sesión de Scandalo (token de acceso, de renovación y vencimiento) se renueva y se cierra por el backend. `ServicioUsuarios.actual` crea la fila de `USUARIOS` cuando falta y, si los metadatos no traen `consentimiento_at`, usa la hora actual.

## Goals / Non-Goals

**Goals:** CP-02 completa; que no exista un usuario en la base sin aceptación expresa; que un mismo correo no duplique cuentas.
**Non-Goals:** librería `supabase-js`, vincular cuentas a mano, acceso a otros datos de Google.

## Decisions

- **Flujo con PKCE, sin sumar una librería.** La web genera el verificador, lo guarda en `sessionStorage`, va a `/auth/v1/authorize?provider=google` y vuelve a `/ingreso-google?code=…`. Ahí canjea el código en `/auth/v1/token?grant_type=pkce` y guarda la sesión como la del ingreso con correo. El código dura 5 minutos y sirve una vez. Alternativa descartada: el flujo implícito, que deja los tokens en la dirección.
- **Errores:** se leen `error`, `error_code` y `error_description` tanto de la consulta como del fragmento, porque la documentación de Supabase no es clara sobre dónde llegan. Cualquier error, un código ausente, un verificador perdido o una falla de red muestran el texto de SG-1.4 en `/ingresar`. El detalle no se le muestra a la persona.
- **Falta la aceptación:** `GET /me` y toda ruta que necesite al usuario responden 403 con el detalle `falta_consentimiento` cuando no hay fila ni `consentimiento_at` en los metadatos. La web lleva a `/aceptar-documentos`. La pantalla consulta `GET /me/consentimiento`. `POST /me/consentimiento` `{aceptaDocumentos: true}` guarda la aceptación en los metadatos de la cuenta y crea la fila con la hora del servidor, el nombre (`full_name` o `name`) y la foto (`avatar_url` o `picture`).
- **Cancelar:** `DELETE /me/consentimiento` borra la cuenta en Supabase con el adaptador de la baja, y solo si Supabase confirma que la aceptación no consta; si consta, responde 409. Nunca puede borrar una cuenta en uso.
- **Foto:** se acepta solo una dirección `https` de `googleusercontent.com`. La web la pide sin enviar la página de origen y, si no carga, muestra las iniciales.
- **Forma de ingreso:** sale de `app_metadata.providers` del token, que la persona no puede modificar. `GET /me/perfil` devuelve `conGoogle` y `conContrasena`.

## Risks / Trade-offs

- [Alguien registra el correo de otra persona sin verificarlo, y después esa persona entra con Google] → Supabase dice que quita las identidades sin confirmar al vincular, pero no detalla qué pasa con la contraseña. Se prueba con Supabase real antes de terminar: la contraseña anterior no tiene que servir. Si sirve, se frena el cambio y se consulta.
- [En ese mismo caso, la fila ya trae la aceptación de quien hizo el registro] → La aceptación se guarda también en los metadatos de la cuenta. Si la cuenta entra solo con Google y ahí no consta, se pide aunque exista la fila, y al aceptar se reemplazan el nombre, la foto y la fecha. Confirmado con Supabase real el 2026-12-22: al vincular borra la contraseña y los metadatos del registro sin verificar, y un ingreso posterior con Google conserva la aceptación propia.
- [La clave publicable queda en el código de la web] → Es pública por diseño; RLS está activado sin políticas, así que no da acceso a ninguna tabla.
- [En modo de prueba, un correo que no está en la lista recibe un error de Google] → Se documenta; se publica la aplicación antes de tener usuarios reales.
