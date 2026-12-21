# Tareas: despliegue-desarrollo

## 1. Supabase

- [x] 1.1 Crear el proyecto `scandalo-dev` (São Paulo, Free); el usuario genera y guarda la contraseña de la base.
- [x] 1.2 Crear los buckets privados `comprobantes` y `platos` con sus límites.
- [x] 1.3 El usuario corre en el editor SQL el alta del rol `scandalo_backend` (script en `scandalo-backend/docs/rol-backend.sql`, sin la contraseña).

## 2. Render

- [x] 2.1 El usuario autoriza Render en la organización de GitHub.
- [x] 2.2 Crear `scandalo-backend` (Docker, Free, Virginia, `/estado`) con sus variables; el usuario pega `DB_CONTRASENA`.
- [x] 2.3 Crear `scandalo-ocr` (Docker, Free, Virginia, `/estado`).
- [x] 2.4 Comprobar que las migraciones se aplicaron en `scandalo-dev` y medir memoria y arranque. (Arranque: 67 s. Memoria: Render Free no la muestra; queda como consulta en `docs/ESTADO.md`.)

## 3. Vercel

- [x] 3.1 Crear el proyecto `scandalo-web` (Hobby) y el token; el usuario pega `VERCEL_TOKEN` en los secretos del repositorio.
- [x] 3.2 Workflow de despliegue en `scandalo-web` y `apiUrl` de producción con la URL de Render.
- [x] 3.3 `CORS_ORIGENES` del backend con la URL de Vercel.

## 4. Verificación

- [x] 4.1 La web publicada muestra «Backend disponible» en el navegador.
- [x] 4.2 La API pública de Supabase con la clave `anon` no devuelve datos (CP-12.3).
- [x] 4.3 `docs/SERVICIOS.md` (registro), `docs/ESTADO.md` y `docs/DECISIONES-DESARROLLO.md` al día; `openspec validate --strict`.
