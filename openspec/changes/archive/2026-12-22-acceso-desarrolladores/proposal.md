# Propuesta: acceso-desarrolladores

## Why

El usuario pidió el 2026-12-22 que los demás desarrolladores puedan probar la aplicación publicada, sin que quede abierta a cualquiera. **No está en la especificación:** suma dos tablas técnicas a las 20 documentadas. Es una función del entorno de desarrollo, no del producto.

## What Changes

- **Pantalla «Acceso de desarrolladores»** antes de cualquier otra, solo en la aplicación publicada: pide el correo y deja pasar si está autorizado.
- **Tabla `DESARROLLADORES_AUT`:** correos autorizados.
- **Tabla `LOG_DESARROLLADORES`:** quién intentó pasar, cuándo y con qué resultado.
- **Control en el servidor:** registrarse, ingresar, recuperar la contraseña y usar la API requieren un correo de la lista. La pantalla sola no alcanza, porque se puede saltear.
- **Se prende y se apaga** con la variable `ACCESO_DESARROLLADORES`. Apagada por defecto: no cambia nada en la PC ni en producción.

**Aprobados por el usuario el 2026-12-22:**
1. **El correo abre la puerta, no la cuenta.** Después de escribirlo, cada uno ingresa como siempre, con Google o con su contraseña. Alternativa no recomendada: entrar solo con el correo. Cualquiera que conozca el correo de un compañero entraría como si fuera esa persona, y el log no probaría quién fue.
2. **Qué guarda el log:** correo, evento (paso permitido, paso rechazado, ingreso, solicitud rechazada), navegador, fecha y hora. No guarda la dirección IP ni cada pantalla visitada. Se borra a los 90 días.
3. **La lista se maneja desde el panel de Supabase**, sin pantalla propia. Los correos no van en el código ni en git. Sacar a alguien le corta el acceso en la solicitud siguiente.
4. **Textos:** «Acceso de desarrolladores», «Esta versión de Scandalo es de prueba. Escribí tu correo para continuar.», el botón «Continuar» y el error “Este correo no está autorizado para usar la versión de prueba.”
5. **Orden:** primero el merge de la iteración 1 y después este cambio, con su propio PR.

**Queda afuera:** pantalla para administrar la lista, permisos distintos por desarrollador y registro de cada acción dentro de la aplicación.

## Capabilities

### New Capabilities
- `seguridad/acceso-desarrolladores`: puerta de acceso a la versión de prueba publicada.

### Modified Capabilities
- Ninguna.

## Impact

- **backend:** migración V5 con dos tablas; control en el ingreso, el registro, la recuperación y las solicitudes con sesión.
- **web:** una pantalla y una guarda.
- **Servicios:** `ACCESO_DESARROLLADORES` en Render. Cada desarrollador tiene que estar también entre los usuarios de prueba de Google.
- **Documentación:** el equipo decide si suma las dos tablas a Diseño (07b).
