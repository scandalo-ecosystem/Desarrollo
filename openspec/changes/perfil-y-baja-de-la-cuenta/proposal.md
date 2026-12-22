# Propuesta: perfil-y-baja-de-la-cuenta

## Why

La persona tiene que poder corregir sus datos, cambiar su contraseña, llevarse una copia de sus datos personales y eliminar la cuenta (SG-7; derechos de acceso, rectificación y supresión de la Ley 25.326, Responsabilidad legal). Hoy el nombre al pie del menú no lleva a ningún lado. Iteración 1 (Seguridad y cuentas). Cubre CU-06, SG-7 y el cierre de sesión desde el perfil (CU-07, SG-9).

## What Changes

- **Pantalla «Mi perfil»** (`/perfil`, Figma 14): se abre tocando el nombre al pie del menú y, en el celular, desde la barra superior.
- **Datos personales:** cambiar el nombre; el correo se ve y no se puede cambiar.
- **Contraseña:** pide la actual, la nueva y repetirla, con la regla de SG-1.
- **Notificaciones:** activar o desactivar el resumen diario por correo (`recibe_resumen`). El envío del correo llega con Alertas (AN-3).
- **Tus negocios:** lista con el rol en cada uno.
- **Tus datos:** descarga de los datos personales.
- **Eliminar la cuenta:** bloqueada si es el único Dueño de algún negocio, con el aviso de Figma. Si no, borra la cuenta en Supabase Auth, las membresías y los datos personales.
- **Sesión:** botón «Cerrar sesión».

**Aprobados por el usuario el 2026-12-22 (la especificación no los fija):**
1. **Borrar la cuenta en Supabase necesita la clave secreta** (`service_role` o `sb_secret_…`), que hoy el backend no usa. La carga el usuario como `SUPABASE_CLAVE_SECRETA`, en Render y en su PC; la IA no la ve.
2. **Qué pasa con lo que la persona cargó:** los comprobantes y movimientos son del negocio y se conservan. La fila de `USUARIOS` no se borra: queda anónima («Cuenta eliminada», sin correo ni foto). El mismo correo se puede volver a registrar.
3. **«Eliminar el negocio» no está en ninguna iteración**, y sin eso un Dueño único no puede dar de baja su cuenta. Se propone sumarlo a la iteración 6, con la configuración del negocio, antes de tener usuarios reales. En este cambio queda solo el bloqueo con su aviso.
4. **Confirmar la baja:** ventana «¿Eliminar tu cuenta?», «Se borran tus datos personales y perdés el acceso a todos los negocios. No se puede deshacer. Para confirmar, escribí tu correo.», con «Eliminar mi cuenta» y «Cancelar». Después vuelve a «Ingresá a tu cuenta» con «Tu cuenta quedó eliminada.»
5. **Descarga:** archivo `scandalo-mis-datos.json` con nombre, correo, foto, fecha de alta, fecha del consentimiento, resumen diario, negocios y roles.
6. **Contraseña actual incorrecta:** «La contraseña actual no es correcta.» Cuenta como intento fallido y al quinto bloquea 15 minutos, igual que el ingreso. Si no coinciden: «Las contraseñas no coinciden.»
7. **Avisos al guardar:** «Guardamos tus cambios.» y «Tu contraseña quedó cambiada.»
8. **Sin negocio también hay perfil:** un enlace «Mi perfil» en la pantalla del alta del negocio, para que quien todavía no creó ninguno pueda descargar sus datos o eliminar la cuenta.

**Queda afuera:** la configuración del negocio al tocarlo en la lista (iteración 6), la foto (llega con Google, cambio 7; mientras tanto se ven las iniciales) y el envío del resumen diario (AN-3).

## Capabilities

### New Capabilities
- `seguridad/perfil`: datos personales, contraseña, preferencias, descarga de datos y baja de la cuenta.

### Modified Capabilities
- Ninguna.

## Impact

- **backend:** `sg` (servicio y controlador del perfil, cliente de administración de Supabase Auth). Variable nueva `SUPABASE_CLAVE_SECRETA`, solo con el nombre en `.env.example`. Sin migración.
- **web:** pantalla `/perfil`, enlaces en el menú, la barra del celular y el alta del negocio, y aviso en `/ingresar`.
- **Servicios:** el usuario carga la clave secreta en Render.
