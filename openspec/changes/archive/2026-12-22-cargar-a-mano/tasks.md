## 1. API (backend)

- [x] 1.1 Pruebas que fallan: alta a mano, borrador, repetido sin dejar rastro, incompleto, Cocinero y otro negocio (ID-4, CP-12.1).
- [x] 1.2 `GET /comprobantes/nuevo`, `POST /comprobantes/manuales` y `POST /comprobantes/manuales/confirmar`, sobre `ServicioRevision`.
- [x] 1.3 Abrir, guardar y confirmar los «Con error»; pruebas del cambio de estado y de que conservan el archivo (ID-2.1, ID-2.2, CP-04.4).

## 2. Pantalla (web)

- [x] 2.1 `RevisarPage` sin archivo: títulos, ítem inicial, crear proveedor y paso a la dirección del borrador.
- [x] 2.2 Accesos «Cargar a mano» en la carga y en los comprobantes «Con error»; aclaración del IVA en el aviso del total.
- [x] 2.3 Vitest y Playwright, en computadora y 360 px.

## 3. Verificación

- [x] 3.1 Lint, pruebas, cobertura y build verdes en backend y web.
- [x] 3.2 Recorrido en el navegador con backend y PostgreSQL reales: factura, remito, borrador y uno «Con error».
- [x] 3.3 Validación estricta, `docs/ESTADO.md` al día y archivar.
