## 1. Backend

- [x] 1.1 Migración V15 y consulta de destinatarios y alertas, con pruebas de rol, preferencias, varios negocios, resueltas y otro negocio (AN-3, AN-5, CP-12).
- [x] 1.2 Tarea programada: hora argentina, una vez por día, dos servidores a la vez, falla y reintento, tope diario; pruebas con reloj fijo.
- [x] 1.3 `CanalCorreo` y `CorreoBrevo`, con textos escapados y sin direcciones en el registro; pruebas con servidor simulado.
- [x] 1.4 `resumen` en `GET` y `PUT /alertas/configuracion` (AN-4).

## 2. Pantallas (web)

- [x] 2.1 Interruptor «Resumen diario por correo» en «Configurar alertas»; Vitest y Playwright en computadora y 360 px.

## 3. Servicios

- [ ] 3.1 Cuenta gratuita de Brevo y remitente verificado (usuario).
- [ ] 3.2 Clave de Brevo en Render y en la PC (usuario); `docs/SERVICIOS.md`.
- [ ] 3.3 Tarea programada en Supabase que despierta al backend (IA, con el OK del usuario).

## 4. Verificación

- [ ] 4.1 Lint, formato, pruebas, cobertura y build verdes en backend y web.
- [ ] 4.2 Correo real a la dirección del usuario: llega, se lee bien en computadora y celular, y el botón abre la bandeja.
- [ ] 4.3 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
