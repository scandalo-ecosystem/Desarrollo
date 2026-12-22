# Tareas: registro-con-correo

## 1. Configuración

- [x] 1.1 (backend) Agregar `SUPABASE_URL`, `SUPABASE_CLAVE_PUBLICA` y `WEB_URL` a `application.properties` y `.env.example`; verificar que `mvn verify` siga en verde.
- [x] 1.2 (Supabase) Fijar la URL del sitio y las redirecciones permitidas en el proyecto de desarrollo; verificar en el panel que quedaron guardadas.

## 2. Dominio y servicio (prueba primero)

- [x] 2.1 (backend) Prueba unitaria de `ReglaContrasena` con «Cocina2026», «Coc2026», «CocinaRica» y «12345678» (CU-01 E-2); falla y después pasa.
- [x] 2.2 (backend) Prueba de `ServicioRegistro` con `ClienteAuth` y el repositorio simulados: cuenta creada, correo repetido sin llamar a Supabase (SG-1.3), sin aceptación (E-4) y reintento con el mismo id; falla y después pasa.
- [x] 2.3 (backend) `RepositorioUsuarios` JDBC (buscar por correo en minúsculas e insertar sin duplicar) con prueba de integración en Testcontainers.
- [x] 2.4 (backend) `ClienteAuthSupabase` con `RestClient`; prueba contra un servidor HTTP simulado que verifica la URL, la clave publicable, `redirect_to` y el nombre.

## 3. API

- [x] 3.1 (backend) `POST /auth/registrar` con DTO validado; prueba de API: 201, 400 con la lista de faltantes, 400 sin aceptación y 409 con el mensaje de SG-1.3. Cobertura del paquete `sg` ≥ 80%.

## 4. Pantalla

- [x] 4.1 (web) Diseño de las pantallas de cuenta (panel con logo y frase, como Figma 01) y pantalla `/registro` con Nombre, correo, contraseña con «Mostrar», ayuda «Al menos 8 caracteres, con letras y números.», aceptación con enlaces y el aviso de verificación.
- [x] 4.2 (web) Estados de la pantalla: botón deshabilitado sin aceptación, faltantes de la contraseña, mensaje de SG-1.3 y confirmación «Revisá tu correo» al crear la cuenta; pruebas con Vitest de cada estado.
- [x] 4.3 (web) Páginas `/terminos` y `/privacidad` con el título y el aviso de texto pendiente, y aviso «Tu cuenta quedó verificada. Ya podés ingresar.» en `/ingresar?verificada=1`; prueba con Vitest.

## 5. Verificación

- [x] 5.1 Lint, pruebas y build en verde en backend y web.
- [x] 5.2 Levantar backend y web en local, registrarse con un correo del equipo, recibir el correo, tocar el enlace y volver a Scandalo; repetir el registro y ver el mensaje de SG-1.3. Captura para el PR.
- [x] 5.3 `openspec validate registro-con-correo --strict` sin errores y `docs/ESTADO.md` al día.

## Workflow follow-up

- Archivar con `/openspec-archive-change` y actualizar la matriz de trazabilidad.
- Cargar las variables nuevas en Render (el usuario carga las que considere; ninguna es secreta).
