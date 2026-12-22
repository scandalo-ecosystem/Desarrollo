## 1. Extraer el texto (ocr)

- [x] 1.1 Dependencias (docTR, pdfminer.six, psycopg) e imagen Docker con los modelos incluidos; arranque medido en 2 GB.
- [x] 1.2 `ExtractorTexto` con `ExtractorPdf` y `ExtractorImagen`, y su elección; pruebas con las muestras (CP-04.1, CP-04.2).

## 2. Interpretar y controlar (ocr)

- [x] 2.1 `AsistenteIA`, esquema de respuesta, `DeepSeekAdapter` contra un servidor simulado y `AsistenteSimulado`; pruebas (CP-04.3, CP-04.4, RNF-06).
- [x] 2.2 Controles, envases, unidades e impuestos con `Decimal`; pruebas.

## 3. Cola (ocr y backend)

- [x] 3.1 Migración V8 con los permisos del rol `scandalo_ocr`; prueba de lo que puede y no puede hacer.
- [x] 3.2 Tomar, reintentar, retomar trabadas y escribir en una transacción; pruebas con PostgreSQL en contenedor y dos consumidores.
- [x] 3.3 Descargar de Storage y ciclo del servicio con apagado ordenado; pruebas.

## 4. API (backend)

- [x] 4.1 Despertar al servicio, motivo en la lista y `DELETE /comprobantes/{id}`; pruebas de estado, rol y negocio ajeno (CP-12.1).

## 5. Pantalla (web)

- [x] 5.1 Motivo del error y «Descartar» con confirmación; Vitest y Playwright en computadora y 360 px.

## 6. Verificación

- [x] 6.1 Lint, pruebas, cobertura y build verdes en ocr, backend y web.
- [ ] 6.2 Recorrido en local con el contenedor de 2 GB y las muestras; tiempos y memoria anotados. Hecho con Storage simulado: falta repetir la descarga con Storage real, cuando el usuario cargue la clave en `scandalo-ocr/.env.secretos`.
- [x] 6.3 Con un modelo gratuito de OpenRouter en lugar de DeepSeek (pedido del usuario): lectura real de las muestras y ajuste de las instrucciones.
- [ ] 6.4 Validación estricta, `docs/ESTADO.md` al día y archivar.
