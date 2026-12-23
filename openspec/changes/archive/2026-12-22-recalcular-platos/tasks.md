## 1. Backend

- [x] 1.1 Pruebas que fallan: ajustar, confirmar y anular dejan los platos al día (PC-4, CP-05.1, CP-06.1).
- [x] 1.2 Evento `CostosCambiados` publicado una vez por operación desde `ServicioCostos` (PC-4).
- [x] 1.3 Recálculo en bloque en `pc`, con historial (PC-4).
- [x] 1.4 Pruebas de todo o nada, de dos operaciones a la vez, de aislamiento entre negocios y de 200 platos en menos de 5 s (R-02, RNF-01, CP-12).
- [x] 1.5 Variación de 30 días y platos afectados en la API.

## 2. Pantallas (web)

- [x] 2.1 Escandallo: variación de 30 días; Vitest.
- [x] 2.2 Revisar, carga a mano y Anular: aviso con los platos; Vitest.

## 3. Verificación

- [x] 3.1 Lint, Prettier, pruebas, cobertura y build verdes en backend y web.
- [x] 3.2 Playwright en computadora y 360 px (web).
- [x] 3.3 Recorrido en local: subir un precio, confirmar y anular una factura, y ver cambiar la milanesa.
- [x] 3.4 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
