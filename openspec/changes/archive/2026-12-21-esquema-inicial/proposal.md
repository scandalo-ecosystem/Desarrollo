# Propuesta: esquema-inicial

**Iteración 0 (Fundaciones).** Crea las 20 tablas de `docs/especificacion/07b-esquema-de-datos.md` con sus restricciones (Diseño 4.6 y 4.7), RLS sin políticas y el rol del backend (Arquitectura 2.4, CP-12.3 en la base de prueba). Cubre RNF-11 (montos sin pérdida) y RNF-12 (trazabilidad) en lo que toca a la base. No cubre RF ni CU: no agrega funciones para el usuario.

## Why

Todos los módulos leen y escriben estas tablas. Tenerlas desde el principio, con sus CHECK, claves y RLS, evita que cada iteración tenga que rehacer el modelo y deja comprobado temprano que la API pública de Supabase no expone datos.

## What Changes

- Migraciones Flyway versionadas en `scandalo-backend/src/main/resources/db/migration/`, con el historial de Flyway en el esquema `flyway`, fuera de la API pública.
- Las 20 tablas en `public`, con las 12 columnas aprobadas el 2026-12-20, valores por defecto, CHECK de enumeraciones y rangos, claves foráneas (cascada solo en renglones), índices por `negocio_id`, índice `(estado, created_at)` en `TAREAS_OCR` e índice único parcial de comprobantes confirmados.
- RLS activado y sin políticas en las 20 tablas.
- Rol `scandalo_backend` con `BYPASSRLS`, sin ingreso hasta que el usuario le ponga contraseña.
- Pruebas de integración con Testcontainers (PostgreSQL 17).

## Capabilities

### New Capabilities

Ninguna (`skip_specs: true`): no cambia el comportamiento visible.

### Modified Capabilities

Ninguna.

## Impact

- **Solo `scandalo-backend`.** La aplicación arranca aplicando las migraciones.
- **Sin servicios en la nube:** la migración en `scandalo-dev` va en `despliegue-desarrollo`.

**Queda afuera:** clases de dominio y repositorios (cada iteración suma los suyos), reglas que la base no puede expresar sola (al menos un Dueño por negocio, hasta 5 usuarios, vencimiento de invitaciones), que quedan en los servicios.
