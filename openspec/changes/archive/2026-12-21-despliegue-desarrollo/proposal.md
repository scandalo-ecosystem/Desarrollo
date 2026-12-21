# Propuesta: despliegue-desarrollo

**Iteración 0 (Fundaciones).** Publica los esqueletos de los tres servicios en el entorno de desarrollo (Arquitectura 4.1 y 4.2; `docs/SERVICIOS.md` 2 a 4) y aplica las migraciones de `esquema-inicial` en la base de desarrollo. Cierra lo que faltaba de la fila «Fundaciones» de `docs/METODOLOGIA.md`: los servicios desplegados en desarrollo, con su chequeo de salud. Cubre CP-12.3 en la base real. No cubre RF ni CU.

## Why

Cada iteración termina «viéndolo funcionar». Tener el entorno de desarrollo andando desde la iteración 0 permite mostrar cada avance a la cátedra y adelanta los riesgos de los planes gratuitos: la memoria en Render, la conexión IPv4 con Supabase y el rol con BYPASSRLS.

## What Changes

- **Supabase:** el proyecto `scandalo-dev` en São Paulo, plan gratuito, con los buckets privados `comprobantes` (10 MB; JPG, PNG y PDF) y `platos` (10 MB; JPG y PNG).
- **Base:** el rol `scandalo_backend` recibe ingreso y permiso para crear objetos (lo hace el usuario en el editor SQL, porque lleva la contraseña). El backend aplica las migraciones al arrancar, conectado como ese rol por el pooler en modo sesión.
- **Render:** servicios web gratuitos `scandalo-backend` y `scandalo-ocr`, desde su Dockerfile, en Virginia, con chequeo de salud en `/estado`.
- **Vercel:** proyecto `scandalo-web` en el plan Hobby, desplegado con la CLI desde GitHub Actions.
- **Web:** `apiUrl` de producción con la URL real del backend. **Backend:** `CORS_ORIGENES` con la URL de Vercel.

## Capabilities

### New Capabilities

Ninguna (`skip_specs: true`).

### Modified Capabilities

Ninguna.

## Impact

- Servicios en la nube nuevos, todos en el plan gratuito. Los inicios de sesión, las autorizaciones OAuth y los secretos los hace el usuario.
- `scandalo-web`: workflow de despliegue nuevo y cambio en `environment.ts`. `scandalo-backend`: nada de código (si se puede); solo variables de entorno en Render.

**Queda afuera:** configuración de Auth (correo, Google y Brevo), que va con la iteración 1 (SG); DeepSeek; y el acceso del OCR a la base, que va con la iteración 3 (ID).
