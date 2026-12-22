## 1. Backend

- [x] 1.1 Perfil, nombre y resumen diario: `GET /me/perfil` y `PATCH /me`; pruebas de servicio, repositorio y controlador.
- [x] 1.2 `POST /me/contrasena` con la contraseña actual, la regla y el bloqueo por intentos; pruebas.
- [x] 1.3 `GET /me/datos` sin datos de otras personas; pruebas.
- [x] 1.4 `DELETE /me`: único Dueño, anonimización, borrado en Supabase con la clave secreta y vuelta atrás si falla; pruebas con PostgreSQL en contenedor.
- [x] 1.5 Una cuenta eliminada con token vigente recibe 401 en todas las rutas; prueba de integración.
- [x] 1.6 `SUPABASE_CLAVE_SECRETA` en `.env.example` y en `docs/SERVICIOS.md`, solo el nombre y dónde cargarla.

## 2. Web

- [x] 2.1 «Mi perfil» según Figma 14: datos, contraseña, notificaciones, negocios y sesión; Vitest.
- [x] 2.2 Descarga de datos y baja con la ventana de confirmación; aviso en `/ingresar`; Vitest.
- [x] 2.3 Accesos: nombre al pie del menú, barra del celular y alta del negocio; marco sin negocio; Vitest.

## 3. Verificación

- [x] 3.1 Lint, Prettier, pruebas, cobertura y build verdes en los dos repositorios.
- [x] 3.2 Playwright del perfil, el bloqueo por único Dueño y la baja, en computadora y 360 px.
- [x] 3.3 El usuario carga la clave secreta en su PC. (En Render se carga con el merge de la iteración: ver `docs/ESTADO.md`.)
- [x] 3.4 Prueba en local con Supabase real: cambiar nombre y contraseña, descargar los datos, ver el bloqueo por único Dueño y dar de baja una cuenta de prueba sin negocio.
- [x] 3.5 `openspec validate --strict`, `docs/ESTADO.md` y matriz al día, archivar.
