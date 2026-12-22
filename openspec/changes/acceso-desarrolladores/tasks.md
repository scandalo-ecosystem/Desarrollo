# Tareas: acceso-desarrolladores

## 1. Backend
- [ ] 1.1 Migración V5: `desarrolladores_aut` y `log_desarrolladores`, con RLS. Prueba de migración.
- [ ] 1.2 `GET` y `POST /acceso-desarrolladores`, log, tope y limpieza a los 90 días. Pruebas.
- [ ] 1.3 Control en registro, ingreso, recuperación y solicitudes con sesión; apagado por defecto. Pruebas de integración.

## 2. Web
- [ ] 2.1 Pantalla de la puerta, guarda y aviso de espera. Vitest.
- [ ] 2.2 403 `desarrollador_no_autorizado`: cierra la sesión y vuelve a la puerta.

## 3. Cierre
- [ ] 3.1 Lint, pruebas, cobertura, build y Playwright en computadora y 360 px.
- [ ] 3.2 PR con OK del usuario; cargar los correos en Supabase y prender la variable en Render.
- [ ] 3.3 Prueba real en la versión publicada: correo autorizado, no autorizado y uno desactivado.
- [ ] 3.4 `docs/ESTADO.md` y decisiones al día, archivar.
