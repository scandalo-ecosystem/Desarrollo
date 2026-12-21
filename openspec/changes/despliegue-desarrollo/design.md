# Diseño: despliegue-desarrollo

## Conexión del backend con la base

La conexión directa de Supabase es solo IPv6 en el plan gratuito, y Render no documenta salida por IPv6. El backend usa el **pooler de Supavisor en modo sesión** (puerto 5432, IPv4 en todos los planes). Admite sentencias preparadas y roles propios, con el usuario `scandalo_backend.<ref del proyecto>`. El host se copia del cuadro «Connect» de Supabase.

## Quién aplica las migraciones

Arquitectura 4.2: las migraciones se aplican antes de publicar el backend que las usa. Flyway corre al arrancar el backend, antes de que el chequeo de salud de Render le pase tráfico.

- **Elegido:** Flyway corre como `scandalo_backend`. El usuario crea el rol una sola vez en el editor SQL de Supabase, con LOGIN, BYPASSRLS, su contraseña y permiso CREATE en la base y en el esquema `public`. El rol queda dueño de las tablas. V4 lo encuentra creado y no lo vuelve a crear. Render guarda un solo secreto de la base.
- **Descartado:** correr Flyway como `postgres`. Exige guardar en Render la contraseña de administración del proyecto.

Si Supabase no deja crear el rol con BYPASSRLS, se detiene y se consulta (riesgo de `esquema-inicial`).

## Render

- Dos servicios web Free (`scandalo-ocr` también es web en desarrollo, Arquitectura 4.1), runtime Docker, región Virginia (I-10), chequeo de salud `/estado`.
- Rama: `iter-0-fundaciones` mientras dure la iteración 0; al hacer merge se pasa a `main`, que queda como la rama del entorno de desarrollo.
- Variables: `DB_URL`, `DB_USUARIO`, `CORS_ORIGENES` (las carga la IA) y `DB_CONTRASENA` (la carga el usuario).

## Vercel

- Proyecto `scandalo-web` en Hobby. Se despliega con la CLI desde GitHub Actions (`vercel pull`, `vercel build`, `vercel deploy --prebuilt --prod`), sin la integración de Git, para no depender de cómo trate Hobby a los repositorios privados de una organización.
- Secretos del repositorio: `VERCEL_TOKEN` (lo crea y lo pega el usuario). `VERCEL_ORG_ID` y `VERCEL_PROJECT_ID` son identificadores, no secretos.
- El workflow despliega en cada push a `main` y a mano (`workflow_dispatch`), solo si el CI pasó.

## Verificación

`/estado` del backend y del OCR por HTTPS. La web en Vercel muestra «Backend disponible». La API pública de Supabase, con la clave `anon`, no devuelve filas de `negocios` (CP-12.3). Se miden la memoria del backend en Render y el tiempo de arranque.
