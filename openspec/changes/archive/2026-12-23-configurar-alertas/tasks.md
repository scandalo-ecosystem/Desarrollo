## 1. Backend

- [x] 1.1 Pruebas que fallan: umbral nuevo y sus límites, avisos desactivados y reactivados, alertas abiertas, roles y otro negocio (AN-4, CP-09, CP-12).
- [x] 1.2 `GET` y `PUT /alertas/configuracion`, con validación del umbral.

## 2. Pantallas (web)

- [x] 2.1 Panel «Configurar alertas» solo para el Dueño, con su error al guardar; Vitest (CU-28, AN-4).
- [x] 2.2 Playwright en computadora y 360 px, claro y oscuro.

## 3. Verificación

- [x] 3.1 Lint, formato, pruebas, cobertura y build verdes en backend y web.
- [x] 3.2 Recorrido en local en Chrome: cambiar el umbral, provocar un aumento, apagar y prender avisos, y volver a los valores iniciales.
- [x] 3.3 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
