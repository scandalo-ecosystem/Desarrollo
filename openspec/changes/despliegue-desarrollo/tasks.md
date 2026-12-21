# Tareas: despliegue-desarrollo

## 1. Supabase

- [ ] 1.1 Crear el proyecto `scandalo-dev` (São Paulo, Free); el usuario genera y guarda la contraseña de la base.
- [ ] 1.2 Crear los buckets privados `comprobantes` y `platos` con sus límites.
- [ ] 1.3 El usuario corre en el editor SQL el alta del rol `scandalo_backend` (script en `scandalo-backend/docs/rol-backend.sql`, sin la contraseña).

## 2. Render

- [ ] 2.1 El usuario autoriza Render en la organización de GitHub.
- [ ] 2.2 Crear `scandalo-backend` (Docker, Free, Virginia, `/estado`) con sus variables; el usuario pega `DB_CONTRASENA`.
- [ ] 2.3 Crear `scandalo-ocr` (Docker, Free, Virginia, `/estado`).
- [ ] 2.4 Comprobar que las migraciones se aplicaron en `scandalo-dev` y medir memoria y arranque.

## 3. Vercel

- [ ] 3.1 Crear el proyecto `scandalo-web` (Hobby) y el token; el usuario pega `VERCEL_TOKEN` en los secretos del repositorio.
- [ ] 3.2 Workflow de despliegue en `scandalo-web` y `apiUrl` de producción con la URL de Render.
- [ ] 3.3 `CORS_ORIGENES` del backend con la URL de Vercel.

## 4. Verificación

- [ ] 4.1 La web publicada muestra «Backend disponible» en el navegador.
- [ ] 4.2 La API pública de Supabase con la clave `anon` no devuelve datos (CP-12.3).
- [ ] 4.3 `docs/SERVICIOS.md` (registro), `docs/ESTADO.md` y `docs/DECISIONES-DESARROLLO.md` al día; `openspec validate --strict`.
