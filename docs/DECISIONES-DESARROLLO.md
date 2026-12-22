# Decisiones de desarrollo — Scandalo

Decisiones que la IA toma durante la construcción y que **no cambian** lo documentado: bibliotecas menores, herramientas, convenciones o nombres internos. Las decisiones que cambian la especificación (stack, tablas, valores, alcance) no van acá sin el OK del usuario: primero se consultan (ver `METODOLOGIA.md`, sección 7).

| Fecha | Decisión | Alternativas descartadas | Por qué | Confirmó |
|---|---|---|---|---|
| | | | | |

## Propuestas iniciales (a confirmar en la iteración 0)

Las dejó el paquete v1 y la IA las confirma con el usuario antes de aplicarlas, salvo las que ya dicen confirmado:

- **Repositorios:** `scandalo-workspace` (esta carpeta: CLAUDE.md, docs y estado), `scandalo-backend`, `scandalo-ocr` y `scandalo-web`, todos privados en scandalo-ecosystem. La documentación dice «cada servicio se publica desde su repositorio».
- **Migraciones de la base:** Flyway dentro de `scandalo-backend`, con scripts SQL versionados (Arquitectura 4.2 pide «scripts de migración versionados junto al código», sin nombrar la herramienta).
- **Versiones:** las últimas estables con soporte largo de Java, Spring Boot, Angular, Node.js y Python al momento de empezar; se anotan acá.
- **OpenSpec:** ya confirmado por el usuario (2026-12-20), versión 2.4.1 fija, con `openspec/` en `scandalo-workspace`. Se descartó su modo para varios repositorios (*stores*) porque está en beta y acá las tres carpetas de código están dentro de la de trabajo.
- **Pruebas de integración:** PostgreSQL en contenedor (Testcontainers) en lugar del proyecto de Supabase.
- **Región de Render:** la más cercana a São Paulo (hoy, este de Estados Unidos). Ver supuesto I-10.

## Decisiones de la iteración 0

- **2026-12-21 — Repositorio de esta carpeta: `Desarrollo`** (usuario), privado en scandalo-ecosystem, en lugar de `scandalo-workspace`. Los servicios siguen en `scandalo-backend`, `scandalo-ocr` y `scandalo-web`.
- **2026-12-21 — Versiones instaladas:** Java 25.0.5 LTS (Temurin), Node.js 26.15.1 LTS, Angular CLI 22.3.2, OpenSpec 2.4.1, uv 0.14.0 (Python 3.12 se instala con uv por proyecto), GitHub CLI 2.108.0. Spring Boot se fija al crear el backend.
- **2026-12-21 — `http.postBuffer` en 500 MB** en este repositorio: el primer push se cortaba con error 401, como en Documentación.
- **2026-12-21 — En Git Bash, los atajos globales de npm (`openspec`, `ng`) fallan por la conversión de rutas.** Se ejecutan con `node <ruta del paquete>/bin/...` o desde PowerShell.
- **2026-12-21 — Spring Boot 4.2.1** (la última estable en start.spring.io), con Java 25. Paquetes `ar.com.scandalo.<módulo>.{api,servicio,dominio,repositorio}` y `ar.com.scandalo.comun`. Base de prueba: `postgres:17-alpine` con Testcontainers.
- **2026-12-21 — Actuator sin recursos expuestos** (`management.endpoints.access.default=none`): el chequeo de salud es `GET /estado`, propio, que no consulta la base.
- **2026-12-21 — OCR con FastAPI y uvicorn** sobre Python 3.12.16; Ruff y pytest con cobertura mínima de 80%. `httpx2` en lugar de `httpx` para el cliente de pruebas, por aviso de Starlette.
- **2026-12-21 — uv en esta PC:** `uv python install` avisa que no pudo crear el enlace de la versión menor, pero el intérprete funciona; se crea el entorno con `uv venv --python <ruta>`.
- **2026-12-21 — Web:** Angular 22.3 con Vitest, ESLint (angular-eslint) y Prettier; URL del backend en `src/environments/`. La de producción se fija en `despliegue-desarrollo`.
- **2026-12-21 — Ramas:** cada repositorio arranca con un commit de inicio en `main` (README y `.gitignore`) y el esqueleto en `iter-0-fundaciones`, para que el PR de la iteración muestre todo el cambio.
- **2026-12-21 — CI:** corre en `push` a ramas que no son `main` y en `pull_request` hacia `main`. gitleaks 8.24.3 en contenedor; la imagen Docker se construye sin publicarse.
- **2026-12-21 — Paquetes del backend con los códigos de módulo** (`sg`, `id`, `pp`, `in`, `pc`, `an`, `rd`, `comun`) y capas `controlador`, `servicio`, `dominio`, `repositorio`, como pide `.claude/rules/backend.md`. En `repositorios-y-ci` se habían creado con nombres largos y `api`; se corrigió en `esquema-inicial`.
- **2026-12-21 — Obligatoriedad de columnas:** la regla y los casos que salen de los requisitos están en `openspec/changes/archive/2026-12-21-esquema-inicial/design.md`. Dos CHECK que interpretan la especificación: un comprobante CONFIRMADO tiene proveedor, número, fecha y monto; un pedido que no es BORRADOR tiene canal. MOVIMIENTOS_STOCK exige exactamente un origen (comprobante, venta o motivo).
- **2026-12-21 — Rol `scandalo_backend`:** se crea con NOLOGIN y BYPASSRLS; el usuario le da ingreso y contraseña en Supabase. Si Supabase no permite crear un rol con BYPASSRLS, se consulta en `despliegue-desarrollo`.
- **2026-12-21 — Reglas que quedan en los servicios:** al menos un Dueño por negocio, hasta 5 usuarios por local, unidad convertible a la del ingrediente.
- **2026-12-21 — Conexión del backend con Supabase por el pooler de sesión** (IPv4), porque la conexión directa del plan gratuito es solo IPv6 y Render no documenta salida IPv6. Usuario `scandalo_backend.<ref>`; `DB_URL` con `sslmode=require`.
- **2026-12-21 — Flyway corre como `scandalo_backend`**, que es dueño de las 20 tablas: Render guarda una sola credencial de la base. El rol se crea una vez con `scandalo-backend/docs/rol-backend.sql`, que no lleva contraseña (nace con una aleatoria; la definitiva la pone el usuario con `alter role`). La primera vez el script se corrió con el texto de ejemplo como contraseña; se reemplazó en el momento y se reescribió el script.
- **2026-12-21 — La web se publica con la CLI de Vercel (69.6.1) desde GitHub Actions**, sin la integración de Git: compila, prueba y publica la carpeta estática con `public/vercel.json` para las rutas de la SPA. `workflow_run` y `workflow_dispatch` solo andan con el workflow en `main`, así que durante la iteración 0 hay un disparador temporal en los push a `iter-0-fundaciones`, que se quita al hacer merge. El CI de la web también corre en los push a `main`.
- **2026-12-21 — Render y Vercel siguen la rama `iter-0-fundaciones`** hasta el merge; después, `main`.
- **2026-12-21 — `CORS_ORIGENES` = `http://localhost:4200,https://scandalo-web.vercel.app`.** Un guardado intermedio dejó la variable vacía y ese despliegue falló; Render siguió sirviendo el anterior. Medido: arranque del backend en Render Free 67 s (Flyway sin migraciones pendientes).
- **2026-12-21 — Prueba técnica de OCR con muestras ficticias generadas.** El lote real P-04 no está y las reglas prohíben comprobantes reales de terceros: `scandalo-ocr/pruebas-tecnicas/generar_muestras.py` arma una factura A y un remito con datos inventados y efecto de foto de celular. Para comparar se bajaron de Wikimedia Commons una factura de 1954 (dominio público) y un ticket de café (CC BY-SA 4.0), que quedan solo en la máquina (`muestras-locales/`, ignorada por git).
- **2026-12-21 — Medición de docTR** (`fast_base` + `crnn_mobilenet_v3_small`, páginas giradas), en Docker con los límites de Render. 2 GB y 1 CPU con PyTorch: modelos cargados en 9 s; 4 a 7 s por comprobante con 1 hilo (11 a 18 s con los hilos por defecto, que compiten por la CPU) y pico de 1,5 GB. Lo mismo con OnnxTR: 1,5 s de carga, 4 a 7 s y pico de 1 GB. 512 MB y 0,1 CPU: el proceso muere por memoria en la primera foto con las dos variantes. Para la iteración 3: `torch.set_num_threads(1)`, achicar la foto a 2000 px de lado y pasar a la IA el texto por líneas, porque el orden de lectura mezcla las columnas de la tabla. Calidad con las muestras ficticias: importes, CUIT, fechas y total leídos sin error; la «u» de unidad a veces sale como «n».
- **2026-12-21 — OCR de desarrollo en la PC con Docker** (decisión del usuario, por el supuesto I-09). El servicio `scandalo-ocr` de Render Free queda como esqueleto con `/estado`. Desde la iteración 3, el OCR que procesa la cola `TAREAS_OCR` de `scandalo-dev` corre en la computadora de un integrante, con la imagen Docker del servicio y 2 GB. Se sigue usando docTR con PyTorch.
- **2026-12-21 — Registro: campo Nombre en la pantalla** (decisión del usuario). CU-01 S-1 pide nombre y `USUARIOS.nombre` es obligatorio; la pantalla 01 de Figma y el Manual no lo muestran. Descartado: tomar el nombre de la parte del correo antes de la arroba.
- **2026-12-21 — `POST /auth/registrar` llama a `/auth/v1/signup` de Supabase con la clave publicable**, que envía el correo de verificación. Descartado: la API de administración con `service_role` (no envía el correo y suma un secreto al backend). El correo repetido se detecta en `USUARIOS` antes de llamar, porque Supabase oculta los correos ya confirmados.
- **2026-12-21 — `spring-boot-starter-restclient`.** Spring Boot 4 separó el cliente HTTP en su propio starter; sin él no existe `RestClient.Builder`. Sin bibliotecas de terceros.
- **2026-12-21 — Errores de la API con el formato `{mensaje, detalles}`** (`comun.error`). Los datos que no pasan la validación devuelven «Revisá los datos ingresados.» y los nombres de los campos en `detalles`; los errores de negocio, el texto del requisito.
- **2026-12-21 — Logo de la web recortado de la pantalla 01 de Figma** (`public/logo-scandalo.png`, fondo durazno del panel). Cuando el equipo tenga el logo en SVG, se reemplaza.
- **2026-12-21 — Supabase de desarrollo: URL del sitio `https://scandalo-web.vercel.app`; redirecciones permitidas `https://scandalo-web.vercel.app/**` y `http://localhost:4200/**`.**
- **2026-12-21 — La raíz de la web redirige a `/ingresar`; la página de estado pasa a `/estado`.**
- **2026-12-21 — Textos de bloqueo y de cuenta sin verificar** (aprobados por el usuario): «Por seguridad, el ingreso quedó bloqueado por 15 minutos. Podés volver a intentar a las HH:MM.» (la hora la arma la web en la zona del dispositivo) y «Tu cuenta todavía no está verificada. Abrí el correo que te enviamos o pedí uno nuevo.» con «Reenviar el correo de verificación» y «Te enviamos un correo nuevo.».
- **2026-12-21 — Sesión en `localStorage` con renovación por `POST /auth/renovar`.** Descartado: cookie `HttpOnly` desde el backend, que pide el mismo dominio para web y API (Vercel y Render son distintos) y protección CSRF.
- **2026-12-21 — JWT con `spring-boot-starter-security-oauth2-resource-server`** (ES256, JWKS de Supabase, emisor `{SUPABASE_URL}/auth/v1`, audiencia `authenticated`). Descartado: validar el token a mano.
- **2026-12-21 — Códigos HTTP del ingreso:** 401 datos incorrectos, 423 bloqueado (la hora ISO en `detalles`), 403 cuenta sin verificar (`cuenta_sin_verificar` en `detalles`).
- **2026-12-21 — Un correo sin cuenta cuenta intentos igual que una contraseña incorrecta**, para no revelar qué correos están registrados.
- **2026-12-21 — Memoria del backend en el log cada 10 minutos** (heap y VmRSS), en lugar de exponer Actuator.
- **2026-12-21 — Playwright 1.66 con la API simulada en la red;** en el CI corre solo en los PR, en Chromium, Firefox, WebKit y 360 px. El CI de la web también corre Prettier: los dos primeros pushes de la iteración 1 fallaron por formato y se corrigieron.
- **2026-12-21 — Alta del negocio: textos y opciones aprobados por el usuario.** Mensajes «Escribí el nombre del negocio.», «El CUIT no es válido. Revisá los 11 números.» y «El nombre puede tener hasta 120 caracteres.»; monedas ARS y USD; secciones sin construir en el menú con «Esta sección todavía no está disponible.»; Dashboard provisorio con «Todavía no hay datos para mostrar.»; rol al pie como «Dueño», «Encargado» o «Cocinero» (Figma dice «Administrador»).
- **2026-12-21 — El CUIT de ejemplo de Figma (30-71234567-9) no pasa el dígito verificador;** se usa 30-71234567-1 como texto de ayuda y el de Figma como caso inválido en las pruebas.
- **2026-12-21 — Valores por defecto del alta:** rubro Restaurante (como Figma) y plan **Básico** (Figma muestra Avanzado marcado; se eligió el más barato para que nadie contrate el avanzado sin elegirlo).
- **2026-12-21 — Negocio activo en la cabecera `X-Negocio-Id`,** resuelto por un `HandlerMethodArgumentResolver` (`NegocioActivo` con negocio, usuario, rol y plan de la base). Sin cabecera → 400; ajeno → 403 «No tenés acceso a este negocio.». Descartado: filtro para todas las rutas, porque `/me/negocios` y `POST /negocios` no tienen negocio activo. `GET /negocio` devuelve el negocio activo.
- **2026-12-21 — `Rol` y `Plan` en `comun.dominio`,** porque los usan todos los módulos; `Rubro`, `Moneda` y `Cuit` en `sg.dominio`. El rubro se valida en el dominio, sin CHECK nuevo en la base.
- **2026-12-21 — Barra superior en el celular** con el logo, el negocio activo y el botón para cerrar sesión, como en Figma 05; el botón ocupa el lugar de la campana hasta que existan Alertas (iteración 5) y Perfil (cambio 6).
- **2026-12-21 — Firefox de Playwright no abre en la PC de desarrollo** («spawn UNKNOWN», Windows bloquea el ejecutable). Chromium, WebKit y 360 px pasan en local; los tres motores corren en el CI de Linux en cada PR.

