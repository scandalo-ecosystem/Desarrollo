## 1. Backend

- [ ] 1.1 Migración V11 (`precio_carta_at`), probada sobre una base con platos (PC-5).
- [ ] 1.2 `Margen`: pruebas que fallan con CP-08.3, CP-08.4 y los cortes de color; después el cálculo (PC-3).
- [ ] 1.3 Aplicar el precio: rol, validación, fecha e historial; pruebas con PostgreSQL en contenedor (PC-5).
- [ ] 1.4 API: precio de carta, simulación en `/platos/calculo`, margen en el listado, orden y paneles; pruebas de rol y negocio ajeno (CP-12).

## 2. Pantallas (web)

- [ ] 2.1 Escandallo: tarjetas de precio y margen, simulador, «Usar el sugerido» y aviso de cambios sin guardar; Vitest.
- [ ] 2.2 Menú: precio y margen con color, paneles y «Ver todos»; Vitest.

## 3. Verificación

- [ ] 3.1 Lint, Prettier, pruebas, cobertura y build verdes en backend y web.
- [ ] 3.2 Playwright de CU-23 en computadora y 360 px (web).
- [ ] 3.3 Recorrido en local con la milanesa a $ 12.500 y $ 13.500; capturas.
- [ ] 3.4 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
