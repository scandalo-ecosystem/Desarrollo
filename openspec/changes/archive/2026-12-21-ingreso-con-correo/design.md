# Diseño: ingreso-con-correo

## Context

Arquitectura (sección de seguridad) define que el ingreso con correo pasa por el backend, que cuenta los intentos en `INTENTOS_INGRESO`, porque Supabase Auth en el plan elegido no bloquea por cuenta. Diseño (sección 2.3) pide un interceptor que adjunte el JWT y una guarda de ruta en la web. El proyecto de Supabase firma los tokens con ES256 y publica las claves en `/auth/v1/.well-known/jwks.json`.

## Goals / Non-Goals

**Goals:** ingreso con bloqueo por correo, sesión persistente sin tocar Supabase desde la web, JWT validado en el backend para todos los recursos protegidos que vienen.

**Non-Goals:** negocio activo y roles (cambios 3 y 4), Google (cambio 7).

## Decisions

1. **Seguridad del backend con `spring-boot-starter-oauth2-resource-server`** y el JWKS de Supabase (ES256), con el emisor `{SUPABASE_URL}/auth/v1` y la audiencia `authenticated`. Públicos: `/estado`, `/auth/registrar`, `/auth/ingresar`, `/auth/renovar`, `/auth/reenviar-verificacion`. Sin sesión de servidor ni CSRF (API sin cookies). Alternativa descartada: validar el token a mano con una biblioteca JWT; el starter de Spring ya cubre rotación de claves y vencimiento.
2. **`POST /auth/ingresar`** = leer la fila del correo → si `bloqueado_hasta` > ahora, 423 con la hora → si el bloqueo ya venció, el contador vuelve a 0 → `POST /auth/v1/token?grant_type=password` en Supabase → `invalid_credentials`: suma 1 (al llegar a 5 fija `bloqueado_hasta` = ahora + 15 min) y 401 → `email_not_confirmed`: 403 con código `cuenta_sin_verificar`, sin sumar → éxito: contador a 0 y respuesta con `access_token`, `refresh_token` y vencimiento. La lectura y la suma van con `insert … on conflict (email) do update` para que dos intentos simultáneos no se pisen. La lógica del contador vive en una clase de dominio sin dependencias (`RegistroIntentos`) para probar CP-01 con números.
3. **La sesión se guarda en `localStorage`** (SG-3: sigue abierta al cerrar el navegador). El token de acceso dura 1 hora; antes de vencer, o ante un 401, la web llama a `POST /auth/renovar` (que usa `grant_type=refresh_token` en Supabase). Alternativa descartada: cookie `HttpOnly` desde el backend, que exige el mismo dominio para la web y la API (Vercel y Render son dominios distintos) y CSRF.
4. **`POST /auth/salir`** llama a `/auth/v1/logout?scope=local` con el token del usuario: Supabase revoca el token de renovación de ese dispositivo.
5. **`GET /me`** devuelve id, correo y nombre desde `USUARIOS`. Si falta la fila (el registro falló a mitad de camino, ver diseño de `registro-con-correo`), la crea con los datos del token: nombre y fecha de consentimiento salen de los metadatos que el registro guarda en Supabase. Por eso el registro suma `consentimiento_at` a esos metadatos.
6. **Memoria:** una tarea programada escribe en el log cada 10 minutos el heap usado y la memoria residente del proceso (`/proc/self/status`). Se lee en los logs de Render, sin exponer Actuator.

## Risks / Trade-offs

- [Un token en `localStorage` queda expuesto si la web tuviera XSS] → Angular escapa todo el contenido por defecto, no se usa `innerHTML` con datos y el token de acceso dura una hora.
- [Cualquiera puede bloquear 15 minutos el ingreso de otra persona escribiendo su correo cinco veces] → lo pide SG-3.1; el Manual sugiere recuperar la contraseña. Se anota para la iteración 8.
- [Supabase limita los intentos por IP y todo sale desde Render] → los mismos 150 intentos cada 5 minutos alcanzan en desarrollo; se mide en la iteración 8.

## Migration Plan

Sin migración. Variables: ninguna nueva (usa `SUPABASE_URL` y `SUPABASE_CLAVE_PUBLICA`). Cargarlas en Render antes del merge.
