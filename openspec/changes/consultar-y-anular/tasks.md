## 1. Datos y dominio (backend)

- [ ] 1.1 Migración V10 y copia del esquema en ocr; prueba del esquema.
- [ ] 1.2 Pruebas que fallan y `ServicioCostos`: volver al precio anterior, con precio posterior y sin anterior (CP-06.1).

## 2. API (backend)

- [ ] 2.1 `POST /comprobantes/{id}/anular`: una transacción, estados, dos a la vez, rol y negocio ajeno (CP-12.1).
- [ ] 2.2 `GET /comprobantes/{id}/detalle` con los precios que registró y los que quedarían.
- [ ] 2.3 Filtros por fecha y proveedor en la lista, y `GET /comprobantes/gasto`.

## 3. Pantalla (web)

- [ ] 3.1 Página de detalle, menú de tres puntos y ventana para anular.
- [ ] 3.2 «Filtros» y panel «Gasto por categoría (este mes)».
- [ ] 3.3 Vitest y Playwright CP-06, en computadora y 360 px.

## 4. Verificación

- [ ] 4.1 Lint, pruebas, cobertura y build verdes en backend, ocr y web.
- [ ] 4.2 Recorrido en el navegador con backend y PostgreSQL reales: confirmar, anular y volver a cargar; medir la lista con 10.000 comprobantes.
- [ ] 4.3 Validación estricta, `docs/ESTADO.md` al día y archivar.
