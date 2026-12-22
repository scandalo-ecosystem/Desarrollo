# Tareas: ingreso-con-correo

## 1. Dominio (prueba primero)

- [x] 1.1 (backend) Prueba de `RegistroIntentos` con CP-01.2 a CP-01.5 (1 fallido, 4 y correcto, quinto bloquea 15 min, después de 15 min vuelve a 0); falla y después pasa.

## 2. Servicio y repositorios

- [x] 2.1 (backend) `RepositorioIntentosIngreso` JDBC con alta o actualización atómica; prueba de integración en Testcontainers.
- [x] 2.2 (backend) Ingreso, renovación, reenvío y salida en `ClienteAuthSupabase`, y `consentimiento_at` en los metadatos del registro; pruebas contra el servidor HTTP simulado (credenciales inválidas, cuenta sin verificar, éxito).
- [x] 2.3 (backend) `ServicioSesion` con el cliente y el repositorio simulados: CP-01.1 a CP-01.6, correo sin cuenta y bloqueo sin consultar a Supabase; falla y después pasa.

## 3. API y seguridad

- [x] 3.1 (backend) Seguridad con JWT de Supabase (ES256, emisor y audiencia), recursos públicos y 401 en el resto; prueba con un token firmado en la prueba y otro vencido.
- [x] 3.2 (backend) `POST /auth/ingresar`, `/auth/renovar`, `/auth/reenviar-verificacion`, `/auth/salir` y `GET /me` (crea la fila si falta); pruebas de API con 200, 401, 403 y 423. Cobertura de `sg` ≥ 80%.
- [x] 3.3 (backend) Registro de memoria cada 10 minutos; prueba de que lee `/proc/self/status` cuando existe y no falla cuando no.

## 4. Pantalla

- [x] 4.1 (web) `ServicioSesion` (guardar, renovar, salir), interceptor con el token y renovación ante 401, y guarda de ruta; pruebas con Vitest.
- [x] 4.2 (web) Pantalla «Ingresá a tu cuenta» como Figma 03 (sin Google hasta el cambio 7), con los mensajes de SG-3.1, bloqueo y SG-3.2 con reenvío; pruebas con Vitest de cada estado.
- [x] 4.3 (web) `/inicio` provisoria con el nombre y «Cerrar sesión» (SG-9), protegida por la guarda; prueba con Vitest.

## 5. Verificación

- [x] 5.1 Lint, pruebas y build en verde en backend y web.
- [ ] 5.2 En local con Supabase real: ingresar con la cuenta del usuario, recargar y seguir adentro, cerrar sesión; cinco intentos fallidos con un correo de prueba y ver el bloqueo con la hora; capturas para el PR.
- [ ] 5.3 Playwright de CP-01 en la web con la API simulada en la red (el CI no usa la nube; el backend de CP-01 lo cubren las pruebas de API), corriendo en el CI solo en los PR; `openspec validate ingreso-con-correo --strict` sin errores y `docs/ESTADO.md` al día.

## Workflow follow-up

- Archivar y actualizar la matriz de trazabilidad.
- Anotar en ESTADO la memoria medida en Render después del merge.
