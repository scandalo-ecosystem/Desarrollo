# Diseño: repositorios-y-ci

La especificación define el stack (`docs/especificacion/02-tecnologia.md`), las capas y paquetes (`07-diseno.md`, sección 2), las herramientas de prueba (`08-arquitectura.md`, sección 5) y los entornos (`08-arquitectura.md`, sección 4). Acá va solo lo que no define.

## Decisiones

- **Versiones:** Java 25 LTS (Temurin), Spring Boot 4.x estable (se fija la exacta al generar el proyecto), Node.js 26 LTS, Angular 22, Python 3.12 con uv. Se anotan en `docs/DECISIONES-DESARROLLO.md`.
- **Generación:** backend con Spring Initializr (dependencias: Web, Validation, Actuator, JDBC, PostgreSQL, Flyway, Testcontainers); web con `ng new` (estilos SCSS, ruteo, sin SSR); OCR con `uv init`, FastAPI y uvicorn.
- **Recurso de estado:** `GET /estado` devuelve `{"servicio": "...", "version": "...", "estado": "ok"}` sin consultar la base. En el backend es un controlador propio, no Actuator, para no exponer más información. Lo consulta Render y, en la web, la página de estado.
- **Paquetes del backend:** `ar.com.scandalo.<modulo>.{api,servicio,dominio,repositorio}` y `ar.com.scandalo.comun` para lo compartido.
- **Cobertura:** JaCoCo falla la compilación si `dominio` o `servicio` bajan del 80%. Con el esqueleto casi vacío se usa la regla sobre las clases que existan.
- **Lint:** Checkstyle no se suma (lo cubren el compilador y las pruebas); Ruff en OCR; ESLint de Angular en la web.
- **CI:** un flujo `ci.yml` por repositorio. Pasos: instalar, lint, pruebas, cobertura y `docker build` (sin publicar la imagen). Corre en `push` y `pull_request`. Caché de Maven, uv y npm.
- **Secretos:** `gitleaks` en un paso del CI. El escaneo de secretos de GitHub en repositorios privados de organizaciones gratuitas no está confirmado como gratuito.
- **`main` sin protección automática:** GitHub gratuito no protege ramas en repositorios privados de una organización. Se cuida por acuerdo: PR, CI verde y OK del usuario.

## Riesgos

- **Spring Boot 4 o Angular 22 todavía con poco uso:** si una dependencia no es compatible, se baja a la versión estable anterior y se anota.
- **Minutos de Actions:** se usa caché y se evita correr dos veces lo mismo (`push` en ramas y `pull_request` hacia `main`).
