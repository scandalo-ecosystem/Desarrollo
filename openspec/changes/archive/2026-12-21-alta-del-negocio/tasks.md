## 1. Dominio

- [x] 1.1 `Cuit` con dígito verificador y normalización, `Rubro`, `Moneda`, `Plan`, `Rol`; pruebas unitarias (SG-2, CUIT válido, inválido, con y sin guiones).

## 2. Backend

- [x] 2.1 `RepositorioNegocios`: crear negocio con su Dueño, listar los del usuario, buscar uno por id y usuario, membresía para el negocio activo; pruebas con PostgreSQL en contenedor.
- [x] 2.2 `ServicioNegocios` con validación y transacción; pruebas con Mockito (SG-2).
- [x] 2.3 `NegocioActivo` y su resolvedor en `comun/negocio` (400, 403); `POST /negocios`, `GET /me/negocios`, `GET /negocios/{id}`; pruebas de controlador e integración de CP-12.1 y CP-12.2.

## 3. Web

- [x] 3.1 `ServicioNegocios`, `X-Negocio-Id` en el interceptor, guardas `conNegocio` y `sinNegocio`, limpiar el negocio al salir; Vitest.
- [x] 3.2 Pantalla «Contanos de tu negocio» como Figma 02 con los mensajes aprobados; Vitest.
- [x] 3.3 Marco con menú lateral (Figma 04) y barra inferior, Dashboard provisorio y páginas provisorias; destino después de ingresar; se quita `/inicio`; Vitest.

## 4. Verificación

- [x] 4.1 Lint, Prettier, pruebas y build verdes en los dos repositorios.
- [x] 4.2 Playwright del alta (CU-04) y del destino después de ingresar, en computadora y 360 px.
- [x] 4.3 Prueba en local con Supabase real: crear «Donato Resto» con la cuenta del usuario y verlo en el menú; capturas.
- [x] 4.4 `openspec validate --strict`, `docs/ESTADO.md` y matriz al día, archivar.
