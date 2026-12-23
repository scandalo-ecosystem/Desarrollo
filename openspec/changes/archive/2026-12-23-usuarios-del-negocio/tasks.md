## 1. Backend

- [x] 1.1 Migración V16 y reglas de invitación (vencimiento, límite de 5, último Dueño), con pruebas unitarias (SG-6).
- [x] 1.2 Listar personas e invitaciones, invitar, reenviar, cambiar el rol y cancelar; pruebas de rol, plan, otro negocio y solicitudes a la vez (CU-05, CP-12).
- [x] 1.3 Ver y aceptar una invitación; pruebas de vencida, cancelada, usada, otro correo y negocio completo.
- [x] 1.4 Cambiar el rol y quitar el acceso, sin dejar el negocio sin Dueño (E-4).
- [x] 1.5 Correo de invitación con texto escapado, tope diario y falla de Brevo.

## 2. Pantallas (web)

- [x] 2.1 «Configuración del negocio», pestaña «Usuarios», y acceso desde «Mi perfil»; bloqueada en plan básico.
- [x] 2.2 Pantalla para aceptar, con ingreso, registro y Google conservando la invitación.
- [x] 2.3 Quien pierde el acceso deja de ver el negocio.
- [x] 2.4 Vitest y Playwright (CU-05) en computadora y 360 px.

## 3. Servicios

- [x] 3.1 Si se aprueba la opción A: clave SMTP de Brevo (usuario), Supabase Auth con ese servidor y correos en español (IA); `docs/SERVICIOS.md`.

## 4. Verificación

- [x] 4.1 Lint, formato, pruebas, cobertura y build verdes en backend y web.
- [x] 4.2 Invitación real, aceptada y con cada rol probado en Chrome, con direcciones que dé el usuario.
- [x] 4.3 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar; comentar el issue 23.
