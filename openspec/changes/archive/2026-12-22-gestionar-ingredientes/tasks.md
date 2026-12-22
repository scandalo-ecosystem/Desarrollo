## 1. Dominio y servicio (backend)

- [x] 1.1 `Unidad` con conversión de cantidades y precios, y `Categoria`; pruebas unitarias con los números de IN-7.
- [x] 1.2 Repositorio de ingredientes e historial, siempre con `negocio_id`; pruebas con PostgreSQL en contenedor (IN-1, IN-2).
- [x] 1.3 `ServicioCostos` y `ServicioIngredientes`: rol, plan, repetidos, unidad fija y eliminación; pruebas (IN-1, IN-2).

## 2. API (backend)

- [x] 2.1 Lista, alta, edición, eliminación y precios, con DTO sin costos para el Cocinero; pruebas de rol, plan, negocio ajeno y validaciones.

## 3. Pantalla (web)

- [x] 3.1 Servicio y lista con búsqueda, categoría, paginado, vista de lista y cuadrícula, y tarjetas inferiores como Figma 08; Vitest.
- [x] 3.2 Diálogo de alta y edición, y confirmación al eliminar; Vitest.
- [x] 3.3 Lista para actualizar precios; Vitest.

## 4. Verificación

- [x] 4.1 Lint, Prettier, pruebas, cobertura y build verdes en backend y web.
- [x] 4.2 Playwright de CU-17 en computadora y 360 px.
- [x] 4.3 Recorrido en local con Supabase real; capturas.
- [x] 4.4 Validación estricta, `docs/ESTADO.md` y matriz al día, archivar.
