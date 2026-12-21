# Propuesta: registro-con-correo

## Why

Es el primer paso de cualquier persona en Scandalo: sin cuenta no se llega al alta del negocio ni al resto de los módulos. Iteración 1 (Seguridad y cuentas). Cubre CU-01 subflujo S-1, SG-1, SG-1.1 y SG-1.3, y las excepciones E-1, E-2 y E-4 de CU-01. No tiene CP propio: CP-01 y CP-02 son de ingreso.

## What Changes

- Pantalla **Creá tu cuenta** (`/registro`) según la Figura 1 del Manual y la pantalla 01 de Figma: correo, contraseña con «Mostrar», aceptación de los Términos y Condiciones y la Política de Privacidad, y el aviso de verificación.
- Recurso público `POST /auth/registrar` en el backend: valida la contraseña y la aceptación, rechaza un correo ya registrado y crea la cuenta en Supabase Auth, que envía el correo de verificación.
- Fila en `USUARIOS` con el mismo id de Supabase Auth, el nombre y `consentimiento_at` (prueba del consentimiento, RNF-06).
- Al tocar el enlace del correo, la cuenta queda verificada y la persona vuelve a la pantalla de ingreso de Scandalo.

**Decisión que se consulta:** CU-01 S-1 pide «nombre, correo y contraseña», y `USUARIOS.nombre` es obligatorio, pero la pantalla de Figma y el Manual solo muestran correo y contraseña. Se propone agregar el campo **Nombre** arriba del correo (recomendado). La alternativa es tomar como nombre la parte del correo antes de la arroba, que se corrige después desde el perfil (SG-7).

**Queda afuera:** el registro con Google (cambio `ingreso-con-google`; el botón no se muestra hasta entonces), el ingreso (cambio 2), el alta del negocio (cambio 3), el reenvío del correo de verificación (SG-3.2, cambio 2), el texto de los Términos y de la Política (los enlaces abren `/terminos` y `/privacidad`, que muestran el título y un aviso hasta que el equipo cargue el texto) y el envío por Brevo (consulta abierta en `ESTADO.md`; mientras tanto, el correo de Supabase).

## Capabilities

### New Capabilities
- `seguridad/registro`: creación de la cuenta de una persona con correo y contraseña, reglas de la contraseña, consentimiento legal y verificación del correo.

### Modified Capabilities
- Ninguna.

## Impact

- **backend:** paquete `sg` (controlador, servicio, repositorio JDBC de `USUARIOS` y cliente HTTP de Supabase Auth). Variables nuevas `SUPABASE_URL`, `SUPABASE_CLAVE_PUBLICA` y `WEB_URL` (sin secretos: la clave publicable ya es pública). Sin migración: la tabla existe desde V1.
- **web:** rutas `/registro`, `/terminos` y `/privacidad`, estilos base de las pantallas de cuenta (panel naranja con el logo).
- **Supabase (desarrollo):** URL del sitio y URLs de redirección permitidas (Vercel y `localhost:4200`).
