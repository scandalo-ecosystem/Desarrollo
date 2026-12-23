## 1. Servicio OCR (rama nueva desde `main`)

- [ ] 1.1 Pruebas que fallan: la cola toma `MENU`, guarda, rechaza y reintenta sin tocar `COMPROBANTES` (PC-6).
- [ ] 1.2 Tipo de tarea en `Cola` y `Lector`; las pruebas de comprobantes siguen iguales.
- [ ] 1.3 `leer_carta` en el asistente, el simulado y los controles.
- [ ] 1.4 Cartas ficticias (foto, PDF y dos columnas) y medición con 100 platos.

## 2. Backend

- [ ] 2.1 Pruebas que fallan: importar, ver, confirmar y descartar, con permisos y otro negocio (CU-24, CP-12).
- [ ] 2.2 Importar, ver y descartar la carta en curso.
- [ ] 2.3 Confirmar: crear todos los platos o ninguno.

## 3. Pantallas (web)

- [ ] 3.1 `/menu/importar`: subir, leyendo y revisar; Vitest.
- [ ] 3.2 «Importar desde imagen» y franja en el Menú; opción «Menú» en la carga de Facturas; Vitest.

## 4. Verificación

- [ ] 4.1 Lint, formato, tipos, pruebas, cobertura y build verdes en los tres repositorios.
- [ ] 4.2 Playwright en computadora y 360 px.
- [ ] 4.3 Recorrido en local con una carta ficticia y un lector propio, en claro y en oscuro.
- [ ] 4.4 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
