## 1. Dominio y servicio (backend)

- [ ] 1.1 `ItemReceta`, `Plato` y `CategoriaPlato`: pruebas que fallan con los números de CP-08 y los límites de CP-07; después el cálculo (PC-3, IN-7).
- [ ] 1.2 Repositorio de platos, receta e historial de costos, siempre con `negocio_id`; pruebas con PostgreSQL en contenedor (PC-1, PC-2).
- [ ] 1.3 `ServicioPlatos`: rol, margen del Encargado, repetidos, insumo sin precio, duplicar y eliminar; pruebas (PC-1, PC-2, PC-3).
- [ ] 1.4 `AlmacenArchivos` a `comun` con el bucket como dato y enlaces en lote; las pruebas de comprobantes siguen verdes. Foto del plato (PC-1).

## 2. API (backend)

- [ ] 2.1 Rutas de `/platos`, cálculo sin guardar y foto; pruebas de rol, negocio ajeno y validaciones (CP-07, CP-12).

## 3. Pantallas (web)

- [ ] 3.1 Menú: tarjetas, búsqueda, categorías, estado, paginado y accesos inferiores como Figma 09; Vitest.
- [ ] 3.2 Escandallo: datos del plato y receta con costo en vivo, alta de insumo en el momento y aviso al salir sin guardar; Vitest.
- [ ] 3.3 Tarjetas de costo y precio sugerido, y «Composición del costo» con la rosca, como Figma 10; Vitest.
- [ ] 3.4 Foto (achicada antes de subir), duplicar, activar o desactivar y eliminar; Vitest.

## 4. Verificación

- [ ] 4.1 Lint, Prettier, pruebas, cobertura y build verdes en backend y web.
- [ ] 4.2 Playwright de CP-07 y CU-21 en computadora y 360 px (web).
- [ ] 4.3 Recorrido en local con Supabase real y la milanesa de CP-08; capturas.
- [ ] 4.4 Validación estricta, `docs/ESTADO.md` y matriz al día, archivar.
