# Tareas: ingreso-con-google

## 1. Backend
- [ ] 1.1 Sin fila ni consentimiento: 403 `falta_consentimiento` en lugar de inventar la fecha. Pruebas.
- [ ] 1.2 `POST /me/consentimiento`: crea el usuario con nombre, foto y hora del servidor. Pruebas de servicio e integración.
- [ ] 1.3 `DELETE /me/consentimiento`: borra la cuenta en Supabase solo si no hay usuario. Pruebas.
- [ ] 1.4 Foto en `/me` y `/me/perfil`, con control de la dirección; se completa si falta. Forma de ingreso desde `app_metadata.providers`.

## 2. Web
- [ ] 2.1 PKCE, ida a Google, regreso en `/ingreso-google` y errores (SG-1.4). Vitest.
- [ ] 2.2 «Continuar con Google» en registro e ingreso, según Figma.
- [ ] 2.3 `/aceptar-documentos` y redirección desde las guardas.
- [ ] 2.4 Foto en el perfil y el menú; sección Contraseña según la forma de ingreso.

## 3. Servicios
- [ ] 3.1 Google Cloud: proyecto `scandalo-dev`, pantalla de consentimiento en modo de prueba, usuarios de prueba y cliente OAuth (con OK del usuario).
- [ ] 3.2 Supabase: proveedor Google (el usuario pega el secreto) y direcciones de regreso locales y de Vercel.

## 4. Cierre
- [ ] 4.1 Lint, Prettier, pruebas, cobertura y build verdes en los dos repositorios.
- [ ] 4.2 Playwright con las respuestas de Supabase simuladas: CP-02.1 a CP-02.3 y cancelar, en computadora y 360 px.
- [ ] 4.3 Prueba real de CP-02 con una cuenta de Google del usuario, y del correo registrado sin verificar.
- [ ] 4.4 `openspec validate --strict`, `docs/ESTADO.md` y matriz al día, archivar.
