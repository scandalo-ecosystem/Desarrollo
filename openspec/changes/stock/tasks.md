## 1. Backend

- [ ] 1.1 `ServicioStock` con movimientos y stock resultante; stock inicial en el formulario; unidad fija; prueba de que el stock coincide con la suma de movimientos (IN-4, RNF-12).
- [ ] 1.2 Entrada al confirmar una factura o un remito, con conversión, insumo repetido e ítems excluidos (ID-3, CP-05.1).
- [ ] 1.3 Pregunta por la compra repetida: 409 con los comprobantes, y pruebas de los que no cuentan.
- [ ] 1.4 Reversión al anular, en los dos planes, con confirmación y anulación a la vez sin trabarse (ID-5, CP-06.1).
- [ ] 1.5 Alerta de stock bajo, su interruptor y su cierre al pasar al básico (AN-1, AN-4).
- [ ] 1.6 Consulta de stock y movimientos por rol, plan y negocio (CP-11, CP-12); eliminar un negocio y un insumo con movimientos.

## 2. Pantallas (web)

- [ ] 2.1 Insumos: columna y filtro de stock, campo «Stock actual» y movimientos en el detalle.
- [ ] 2.2 Revisión y detalle del comprobante: pregunta, aviso al anular y si sumó stock.
- [ ] 2.3 «Configurar alertas» y botón «Ver insumo».
- [ ] 2.4 Vitest y Playwright en computadora y 360 px.

## 3. Verificación

- [ ] 3.1 Lint, formato, pruebas, cobertura y build verdes.
- [ ] 3.2 Recorrido en Chrome con un negocio de prueba local: stock inicial, remito, factura de la misma compra, alerta y anulación.
- [ ] 3.3 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
