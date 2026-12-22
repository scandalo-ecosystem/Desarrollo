## 1. Backend

- [x] 1.1 Cliente de Supabase Auth: `recuperar(email, redirect)`, `cambiarContrasena(token, contrasena)` y correo del token; pruebas con `MockRestServiceServer`.
- [x] 1.2 `ServicioRecuperacion`: pedir el enlace sin revelar cuentas, regla de la contraseña, cambio y reinicio de los intentos; pruebas con Mockito (SG-4).
- [x] 1.3 `POST /auth/recuperar` y `POST /auth/nueva-contrasena`, públicas; pruebas de controlador.

## 2. Web

- [x] 2.1 «Recuperá tu contraseña» (`/recuperar`); Vitest.
- [x] 2.2 «Creá una contraseña nueva» (`/nueva-contrasena`) con el fragmento del enlace, enlace vencido y aviso en `/ingresar`; Vitest.

## 3. Verificación

- [x] 3.1 Lint, Prettier, pruebas y build verdes en los dos repositorios.
- [x] 3.2 Playwright del flujo con la API simulada, en computadora y 360 px.
- [x] 3.3 Vigencia de 1 hora comprobada en el panel de Supabase y anotada en `docs/SERVICIOS.md`.
- [x] 3.4 Prueba en local con Supabase real: el usuario pide el enlace, lo abre y escribe su contraseña nueva; después ingresa.
- [x] 3.5 `openspec validate --strict`, `docs/ESTADO.md` y matriz al día, archivar.
