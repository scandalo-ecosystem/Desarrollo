# Tareas: repositorios-y-ci

## 1. Backend (`scandalo-backend`)

- [ ] 1.1 Generar el proyecto Spring Boot con Java 25 y Maven *wrapper*; fijar versiones en `DECISIONES-DESARROLLO.md`.
- [ ] 1.2 Escribir la prueba de `GET /estado` (falla) y después el controlador.
- [ ] 1.3 Crear los paquetes por módulo y capa con un `package-info.java` cada uno.
- [ ] 1.4 Configurar JaCoCo con mínimo de 80% en `dominio` y `servicio`.
- [ ] 1.5 Escribir el Dockerfile multietapa y comprobar que la imagen arranca y responde `/estado`.
- [ ] 1.6 Agregar `.env.example`, `.gitignore`, `README.md` y `.github/workflows/ci.yml` con gitleaks.

## 2. OCR (`scandalo-ocr`)

- [ ] 2.1 Generar el proyecto con uv y Python 3.12; FastAPI y uvicorn.
- [ ] 2.2 Escribir la prueba de `GET /estado` (falla) y después el recurso.
- [ ] 2.3 Configurar Ruff y pytest con cobertura.
- [ ] 2.4 Escribir el Dockerfile y comprobar que responde `/estado`.
- [ ] 2.5 Agregar `.env.example`, `.gitignore`, `README.md` y `ci.yml` con gitleaks.

## 3. Web (`scandalo-web`)

- [ ] 3.1 Generar el proyecto Angular 22 con Vitest, ruteo y SCSS.
- [ ] 3.2 Escribir la prueba de la página de estado (falla) y después la página, que consulta `GET /estado` del backend.
- [ ] 3.3 Configurar ESLint.
- [ ] 3.4 Agregar `.env.example`, `.gitignore`, `README.md` y `ci.yml` con gitleaks.

## 4. Repositorios y CI

- [ ] 4.1 Crear los tres repositorios privados en scandalo-ecosystem y activar Dependabot.
- [ ] 4.2 Primer push a `main` (con OK del usuario) y rama `iter-0-fundaciones`.
- [ ] 4.3 Comprobar el CI verde en los tres y en rojo con una prueba rota a propósito en una rama descartable.

## 5. Verificación

- [ ] 5.1 Levantar los tres servicios en local y ver en Chrome la página de estado con el backend disponible.
- [ ] 5.2 `openspec validate repositorios-y-ci --strict` sin errores y `docs/ESTADO.md` al día.
