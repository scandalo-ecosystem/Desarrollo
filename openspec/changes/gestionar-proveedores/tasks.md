## 1. Datos y dominio (backend)

- [ ] 1.1 Migración V7 con el índice único de negocio y CUIT; prueba con PostgreSQL en contenedor.
- [ ] 1.2 `Cuit` a `comun` y `Telefono` con sus formas de escritura; pruebas unitarias.
- [ ] 1.3 Repositorio y servicio: alta, edición, estado, eliminación e insumos, siempre con `negocio_id`; pruebas (PP-1, PP-2).
- [ ] 1.4 Última compra, últimos comprobantes y compras de 30 días; pruebas con anulados y remitos.

## 2. API (backend)

- [ ] 2.1 Controlador y DTO; pruebas de rol, negocio ajeno y validaciones (CP-12).

## 3. Pantalla (web)

- [ ] 3.1 Lista, buscador, filtro, detalle y barras como Figma 11; Vitest.
- [ ] 3.2 Alta y edición, desactivar, activar y eliminar; Vitest.
- [ ] 3.3 Lista de insumos con casilleros; Vitest.
- [ ] 3.4 Accesos a Insumos y Proveedores en el selector del celular, y sección oculta para el Cocinero; Vitest.

## 4. Verificación

- [ ] 4.1 Lint, Prettier, pruebas, cobertura y build verdes en backend y web.
- [ ] 4.2 Playwright de CU-13 en computadora y 360 px; capturas revisadas.
- [ ] 4.3 Recorrido en local con backend y PostgreSQL reales; validación estricta y `docs/ESTADO.md` al día.
- [ ] 4.4 Prueba del usuario con su cuenta y archivar.
