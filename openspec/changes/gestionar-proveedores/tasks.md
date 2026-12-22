## 1. Datos y dominio (backend)

- [x] 1.1 Migración V7 con el índice único de negocio y CUIT; prueba con PostgreSQL en contenedor.
- [x] 1.2 `Cuit` a `comun` y `Telefono` con sus formas de escritura; pruebas unitarias.
- [x] 1.3 Repositorio y servicio: alta, edición, estado, eliminación e insumos, siempre con `negocio_id`; pruebas (PP-1, PP-2).
- [x] 1.4 Última compra, últimos comprobantes y compras de 30 días; pruebas con anulados y remitos.

## 2. API (backend)

- [x] 2.1 Controlador y DTO; pruebas de rol, negocio ajeno y validaciones (CP-12).

## 3. Pantalla (web)

- [x] 3.1 Lista, buscador, filtro, detalle y barras como Figma 11; Vitest.
- [x] 3.2 Alta y edición, desactivar, activar y eliminar; Vitest.
- [x] 3.3 Lista de insumos con casilleros; Vitest.
- [x] 3.4 Accesos a Insumos y Proveedores en el selector del celular, y sección oculta para el Cocinero; Vitest.

## 4. Verificación

- [x] 4.1 Lint, Prettier, pruebas, cobertura y build verdes en backend y web.
- [x] 4.2 Playwright de CU-13 en computadora y 360 px; capturas revisadas.
- [x] 4.3 Recorrido en local con backend y PostgreSQL reales; validación estricta y `docs/ESTADO.md` al día.
- [ ] 4.4 Prueba del usuario con su cuenta y archivar.
