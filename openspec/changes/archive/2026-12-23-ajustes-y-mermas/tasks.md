## 1. Backend

- [x] 1.1 Merma en `ServicioStock`: conversión, motivo, negativo e insumo sin registrar, con sus pruebas (IN-6, IN-7).
- [x] 1.2 Recuento: diferencia, coincidencia y primer recuento, con sus pruebas (IN-6).
- [x] 1.3 Stock visto: 409 si cambió, con pruebas de compra en el medio y de doble envío.
- [x] 1.4 `POST /ajustes` por rol, plan y negocio; la respuesta no trae precios (CP-11, CP-12). Alerta de stock bajo tras un ajuste (AN-1).

## 2. Pantallas (web)

- [x] 2.1 Menú de la fila con las dos opciones, también para el Cocinero, y las dos ventanas.
- [x] 2.2 Movimientos: «Merma» con su motivo y «Recuento».
- [x] 2.3 Vitest y Playwright en computadora y 360 px.

## 3. Verificación

- [x] 3.1 Lint, formato, pruebas, cobertura y build verdes.
- [x] 3.2 Recorrido en Chrome con un negocio de prueba local: merma, negativo, recuento, alerta y plan básico.
- [x] 3.3 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
