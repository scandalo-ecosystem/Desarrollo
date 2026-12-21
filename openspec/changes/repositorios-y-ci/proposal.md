# Propuesta: repositorios-y-ci

**Iteración 0 (Fundaciones).** Cubre el pipeline de CI de la iteración 0 (`docs/METODOLOGIA.md`), RNF-09 (mantenibilidad), P-01 y P-03 de los supuestos técnicos y la sección 5.3 de Arquitectura. No cubre RF, CU ni CP: no agrega funciones para el usuario.

## Why

Todavía no hay código. Antes de construir los módulos hacen falta los tres servicios con su estructura, sus pruebas y un CI que impida integrar un cambio si algo falla (Arquitectura 5.3: «si alguna falla, el cambio no se integra ni se publica»).

## What Changes

- Tres repositorios privados en scandalo-ecosystem: `scandalo-backend`, `scandalo-ocr` y `scandalo-web`. El espacio de trabajo ya está en `Desarrollo`.
- **Backend:** Spring Boot con Java 25 y Maven *wrapper*; paquetes por módulo (SG, ID, PP, IN, PC, AN, RD) en capas; `GET /estado` público para el chequeo de salud; JUnit con Mockito y JaCoCo con mínimo de 80% en dominio y servicios; Dockerfile multietapa.
- **OCR:** servicio Python 3.12 con uv; `GET /estado`; pytest y Ruff; Dockerfile. Todavía sin docTR (eso es `prueba-tecnica-ocr`).
- **Web:** Angular 22 con Vitest y lint; una página de estado que consulta `GET /estado` del backend.
- **CI con GitHub Actions** en los tres: compila, corre lint y pruebas y arma la imagen Docker en cada push y PR, con caché; `gitleaks` busca secretos; Dependabot activado.
- `.env.example` solo con nombres de variables. Rama `iter-0-fundaciones` en cada repositorio.

## Capabilities

### New Capabilities

Ninguna: el cambio no modifica el comportamiento del sistema (`skip_specs: true`).

### Modified Capabilities

Ninguna.

## Impact

- **Repositorios nuevos:** los tres servicios. El primer push a `main` de cada uno se hace con OK del usuario.
- **Sin servicios en la nube:** Supabase, Render y Vercel quedan para `despliegue-desarrollo`.
- **Costo:** USD 0. Actions entra en el cómputo gratuito de la organización (P-03).

**Queda afuera:** base de datos y migraciones (`esquema-inicial`), docTR y mediciones (`prueba-tecnica-ocr`), despliegue y secretos (`despliegue-desarrollo`), autenticación (iteración 1).
