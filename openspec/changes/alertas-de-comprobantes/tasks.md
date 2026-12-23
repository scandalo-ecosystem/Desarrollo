## 1. Backend

- [ ] 1.1 Migración V14 y prueba de que el rol del lector puede crear alertas y no borrarlas.
- [ ] 1.2 Eventos de comprobante resuelto y eliminado; cierre de la alerta, con pruebas de confirmar, descartar, cargar a mano y otro negocio (AN-1, CP-12).
- [ ] 1.3 Tipo `OCR_PENDIENTE` visible para Dueño y Encargado (AN-5).

## 2. Lector

- [ ] 2.1 Pruebas que fallan: leída, sin total, remito, no es factura, tercer intento, trabada, releída y carta (AN-1, CU-09).
- [ ] 2.2 Creación del aviso en la misma transacción y textos.

## 3. Pantallas (web)

- [ ] 3.1 Tarjeta, botón y filtro en la bandeja; Vitest (AN-2).
- [ ] 3.2 Contador al terminar una lectura.

## 4. Verificación

- [ ] 4.1 Lint, formato, pruebas, cobertura y build verdes en los tres repositorios.
- [ ] 4.2 Playwright en computadora y 360 px.
- [ ] 4.3 Recorrido en local con un comprobante ficticio y un lector aparte: aviso, revisión y cierre.
- [ ] 4.4 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
