## 1. Archivos y dominio (backend)

- [x] 1.1 Tipo de archivo por sus primeros bytes y límite de 10 MB; pruebas unitarias (CP-03.1 a CP-03.3).
- [x] 1.2 Cliente de Storage: subir sin cargar en memoria, borrar y firmar el enlace; pruebas con un servidor simulado.
- [x] 1.3 Repositorio y servicio de carga: todo o nada, con tarea y comprobante; pruebas con PostgreSQL en contenedor (CP-03.4, CP-03.5).
- [x] 1.4 Lista con pestañas, buscador y páginas; pruebas.

## 2. API (backend)

- [x] 2.1 Controlador, límites de multipart y DTO; pruebas de rol, negocio ajeno y errores (CP-12.1).
- [x] 2.2 Memoria: subir 10 archivos de 10 MB con el backend limitado a 512 MB.

## 3. Pantalla (web)

- [x] 3.1 Carga: foto, archivos, lista previa, proveedor, avance y errores; Vitest.
- [x] 3.2 Lista como Figma 06, con pestañas, buscador, actualización y «Ver original»; Vitest.
- [x] 3.3 Versión de celular como Figma 05; sección y acceso de la barra ocultos para el Cocinero; Vitest.

## 4. Verificación

- [x] 4.1 Lint, Prettier, pruebas, cobertura y build verdes en backend y web.
- [x] 4.2 Playwright de CP-03 en computadora y 360 px; capturas revisadas.
- [x] 4.3 Recorrido en local con archivos de muestra; Storage real probado desde el backend (guardar, abrir, vencer y borrar); validación estricta y `docs/ESTADO.md` al día.
- [x] 4.4 Recorrido completo con Storage real, en computadora y iPhone simulado (el usuario se lo delegó a la IA el 2026-12-22), y archivar.
