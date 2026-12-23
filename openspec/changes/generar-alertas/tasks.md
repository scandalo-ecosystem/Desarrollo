## 1. Backend

- [x] 1.1 Pruebas que fallan con los límites de CP-09.1 a CP-09.6 (AN-1).
- [x] 1.2 Dominio de `an`: tipo, severidad, textos y visibilidad por rol (AN-1, AN-5).
- [x] 1.3 Migración V13 y repositorio: crear, actualizar y cerrar en bloque.
- [x] 1.4 Eventos `CostosCambiados` con precios y `MargenesCambiados`; quien los escucha en `an` (AN-1, PC-4).
- [x] 1.5 Pruebas de factura, ajuste, anulación, precio de carta, plato inactivo, eliminación, todo o nada y dos operaciones a la vez.
- [x] 1.6 API de la bandeja, con roles y otro negocio (AN-2, AN-5, CP-11.4, CP-12), y platos por insumo.
- [x] 1.7 Medición de 200 platos con alertas en menos de 5 s (RNF-01).

## 2. Pantallas (web)

- [x] 2.1 «Reportes y alertas»: lista, filtros, resumen y marcas; Vitest (AN-2, CU-27).
- [x] 2.2 Contador en el menú lateral y en el celular; sección oculta para el Cocinero (AN-2, AN-5).
- [x] 2.3 Menú filtrado por insumo y frase nueva en Revisar.

## 3. Verificación

- [x] 3.1 Lint, formato, pruebas, cobertura y build verdes en backend y web.
- [x] 3.2 Playwright en computadora y 360 px (CP-09, CP-11.4).
- [ ] 3.3 Recorrido en local: subir un precio, ver las alertas, corregir el precio de carta y ver que se resuelve.
- [ ] 3.4 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
