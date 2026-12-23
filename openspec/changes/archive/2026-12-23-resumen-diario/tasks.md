## 1. Backend

- [x] 1.1 Migración V15 y consulta de destinatarios y alertas, con pruebas de rol, preferencias, varios negocios, resueltas y otro negocio (AN-3, AN-5, CP-12).
- [x] 1.2 Tarea programada: hora argentina, una vez por día, dos servidores a la vez, falla y reintento, tope diario; pruebas con reloj fijo.
- [x] 1.3 `CanalCorreo` y `CorreoBrevo`, con textos escapados y sin direcciones en el registro; pruebas con servidor simulado.
- [x] 1.4 `resumen` en `GET` y `PUT /alertas/configuracion` (AN-4).

## 2. Pantallas (web)

- [x] 2.1 Interruptor «Resumen diario por correo» en «Configurar alertas»; Vitest y Playwright en computadora y 360 px.

## 3. Servicios

- [x] 3.1 Cuenta gratuita de Brevo y remitente verificado (usuario).
- [x] 3.2 Clave de Brevo en Render y en la PC (usuario); `docs/SERVICIOS.md`.
- [x] 3.3 Tarea programada en Supabase que despierta al backend (IA, con el OK del usuario).

## 4. Verificación

- [x] 4.1 Lint, formato, pruebas, cobertura y build verdes en backend y web.
- [x] 4.2 Correo real a la dirección del usuario: entregado en Recibidos y aprobado en computadora el 2026-12-23. En celular se comprobó a 375 px; falta en un teléfono y con el botón a la web publicada, al publicar.
- [x] 4.3 Validación estricta, `docs/ESTADO.md`, decisiones y matriz al día, archivar.
