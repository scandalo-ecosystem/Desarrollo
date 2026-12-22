## 1. Backend

- [x] 1.1 `Rol.alcanza`, `NegocioActivo.exigirRol` y `exigirPlanAvanzado` con sus mensajes; pruebas unitarias (SG-5, SG-8).

## 2. Web

- [x] 2.1 `ServicioNegocios`: elegido en esta sesión, recargar la lista; guarda `conNegocio` que lleva a `/elegir-negocio` con varios negocios; el ingreso borra la elección; Vitest.
- [x] 2.2 Pantalla «Elegí el negocio» (CP-01.7) y «Agregar negocio» reutilizando el alta; Vitest.
- [x] 2.3 Cambio de negocio desde el menú lateral y desde el selector del celular; Vitest.
- [x] 2.4 Componente `app-plan-avanzado` con la etiqueta y el aviso; Vitest.

## 3. Verificación

- [x] 3.1 Lint, Prettier, pruebas y build verdes en los dos repositorios.
- [x] 3.2 Playwright de CP-01.7, cambio de negocio y agregar negocio, en computadora y 360 px.
- [ ] 3.3 Prueba en local con Supabase real: agregar «Donato Delivery», cambiar entre los dos, salir y ver la lista al volver a ingresar; capturas.
- [ ] 3.4 `openspec validate --strict`, `docs/ESTADO.md` y matriz al día, archivar.
