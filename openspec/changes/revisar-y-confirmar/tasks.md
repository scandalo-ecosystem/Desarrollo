## 1. Datos y dominio (backend)

- [ ] 1.1 Migración V9 y copia del esquema en ocr; pruebas de las restricciones.
- [ ] 1.2 Dominio: sugerencia de insumo, conversión, promedio, total y requisitos para confirmar; pruebas unitarias.

## 2. API (backend)

- [ ] 2.1 `GET /comprobantes/{id}` con dudas, sugerencias, costo vigente y aviso de repetido; pruebas.
- [ ] 2.2 `PUT /comprobantes/{id}` (borrador); pruebas de estado, rol y negocio ajeno (CP-12.1).
- [ ] 2.3 `POST /comprobantes/{id}/confirmar`: costos, historial y proveedor en una transacción; pruebas CP-05.1 a CP-05.4, repetidos a la vez y falla a mitad.

## 3. Pantalla (web)

- [ ] 3.1 Página «Revisar»: imagen o PDF, rotar, datos, dudas y borrador; entrada desde la lista.
- [ ] 3.2 Ítems: insumo, crear, dejar afuera, cantidad, unidad y precio; recuadro de precios y aviso del total.
- [ ] 3.3 Vitest y Playwright CP-05, en computadora y 360 px.

## 4. Verificación

- [ ] 4.1 Lint, pruebas, cobertura y build verdes.
- [ ] 4.2 Recorrido en el navegador, de la foto al precio nuevo, con el servicio OCR en marcha.
- [ ] 4.3 Validación estricta, `docs/ESTADO.md` al día y archivar.
