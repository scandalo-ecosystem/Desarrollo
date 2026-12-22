# Estado del desarrollo — Scandalo

Lo mantiene la IA de desarrollo. Se lee al **empezar** cada sesión y se actualiza al **terminar**. Las fechas van en formato AAAA-MM-DD.

## Ahora

- **Iteración en curso:** ninguna. La 2 (Ingredientes y proveedores) se cerró y se publicó el 2026-12-22.
- **Último paso hecho:** iteración 2 publicada (2026-12-22): backend en Render con la migración V7, web en Vercel con Insumos, historial de precios y Proveedores. Falta que el usuario la recorra publicada con su cuenta; en local ya la probó.
- **Próximo paso:** iteración 3, Ingesta de documentos (ID-1…ID-5; CP-03 a CP-06): planificar sus cambios de OpenSpec. Migraciones desde V8.
- **Para retomar en local:** la base `scandalo-pg-local` es persistente desde el 2026-12-22 (volumen `scandalo-pg-datos`, sin `--rm`; comprobado que los datos siguen después de detenerla). Abrir Docker Desktop y: 1) `docker start scandalo-pg-local`; 2) backend, desde `scandalo-backend`, con `DB_URL=jdbc:postgresql://localhost:55432/scandalo DB_USUARIO=postgres DB_CONTRASENA=local SUPABASE_URL=https://lwvkzkhgwtlrpqdwgtlt.supabase.co SUPABASE_CLAVE_PUBLICA=<clave publicable> WEB_URL=http://localhost:4200 ./mvnw spring-boot:run`; 3) web, desde `scandalo-web`, con `npx ng serve --port 4200`. Al terminar, `docker stop scandalo-pg-local`; no borrar el volumen. Si hay que crearla de nuevo: `docker run -d --name scandalo-pg-local -e POSTGRES_PASSWORD=local -e POSTGRES_DB=scandalo -p 55432:5432 -v scandalo-pg-datos:/var/lib/postgresql/data postgres:17-alpine`.
- **Bloqueos:** el envío real de correos de verificación necesita Brevo como SMTP de Supabase (consulta abierta).

## Agentes trabajando

Cada agente se anota antes de empezar y borra su fila al terminar (`AGENTS.md`, sección 9). Las notas incluyen el número de migración reservado y la configuración de servicios en la nube.

| Agente (modelo) | Cambio de OpenSpec | Repositorios | Rama o worktree | Desde | Notas |
|---|---|---|---|---|---|

## Consultas al usuario

| Fecha | Consulta | Opciones (recomendada primero) | Respuesta |
|---|---|---|---|
| 2026-12-22 | **En el celular no hay cómo llegar a Insumos ni a Proveedores:** el Manual (sección 4) fija la barra inferior en Inicio, Facturas, Menú y Alertas. Hoy solo se entra escribiendo la dirección. | 1) Sumar los accesos en el selector de arriba, sin tocar la barra (recomendada). 2) Agregar «Más» a la barra. 3) Dejarlo solo para computadora. | 2026-12-22: opción 1, hecha en `gestionar-proveedores`. |
| 2026-12-21 | Nota (sin decisión pendiente): los correos de verificación salen con la plantilla en inglés de Supabase. Se pasan a español al configurar Brevo (consulta de abajo). | — | — |
| 2026-12-21 | **Correos de verificación y recuperación:** Arquitectura pide Brevo como SMTP de Supabase. El correo que trae Supabase solo entrega a las direcciones del equipo del proyecto y 2 por hora. | 1) El usuario crea la cuenta gratuita de Brevo; la IA genera la clave SMTP y configura Supabase (recomendada). 2) Seguir con el correo de Supabase hasta el cambio 5 y configurar Brevo después. | |
| 2026-12-21 | **Supuesto I-09 no se cumple:** docTR no entra en la instancia gratuita de Render (512 MB, 0,1 CPU); muere por memoria con la primera foto, también achicada a 1000 px y también con OnnxTR (mismos modelos en ONNX Runtime). Con 2 GB y 1 CPU anda bien (O-02 y R-03 OK). No hace falta hasta la iteración 3. | 1) En desarrollo, el OCR corre en la computadora de un integrante con Docker y el servicio de Render queda como esqueleto; es la salida que prevé I-09 y no suma costo (recomendada). 2) Pasar `scandalo-ocr` a Render Standard (2 GB) durante el desarrollo: sube el CAPEX. 3) Aparte: usar OnnxTR en lugar de docTR con PyTorch (mismos modelos; pico de 1 GB en vez de 1,5 GB, carga en 1,5 s y imagen más chica), lo que cambia una decisión del stack. | 2026-12-21: opción 1. En desarrollo el OCR corre en la PC con Docker; OnnxTR no se adopta. |
| 2026-12-21 | Render Free no muestra la memoria del servicio (pide plan pago). El backend arrancó en 67 s y no se cayó con 512 MB, pero falta el número de RAM. | 1) Medirla con un endpoint de Actuator o un log de la JVM en la iteración 1 (recomendada). 2) Aceptar «no se cayó» como evidencia. | 2026-12-21: opción 1. Se mide en la iteración 1. |

## Supuestos técnicos

El equipo aprobó los 54 sin cambios (2026-12-15). Anotar acá los que no se cumplan al medirlos y avisar al usuario.

| Supuesto | Qué se midió | Qué se propone |
|---|---|---|
| I-09 | docTR muere por memoria en 512 MB y 0,1 CPU (prueba-tecnica-ocr, 2026-12-21). | Respondido: en desarrollo el OCR corre en la PC con Docker. |

## Plan de la iteración en curso

Se completa en el paso «Planificar» de `docs/METODOLOGIA.md`. El detalle de cada cambio (requisitos, escenarios y tareas) está en `openspec/changes/`; acá no se repite.

**Iteración 2: Ingredientes y proveedores (cerrada).** La iteración 1 quedó en `main` (sus 7 cambios y `acceso-desarrolladores` están en `openspec/changes/archive/`).

| Orden | Cambio de OpenSpec | CU / RF | CP | Estado |
|---|---|---|---|---|
| 1 | `gestionar-ingredientes` | CU-17, IN-1, IN-2 (ajuste manual), IN-7 (cálculo) | — | Archivado; el usuario lo probó en local (2026-12-22) |
| 2 | `historial-de-precios` | CU-18, IN-3 | — | Archivado; el usuario lo probó en local (2026-12-22) |
| 3 | `gestionar-proveedores` | CU-13, PP-1, PP-2 | — | Archivado; el usuario lo probó en local (2026-12-22) |

El menú lateral y la estructura de la web entran con el cambio 3, que es el primero con pantallas internas. SG-6 (usuarios del negocio) va en la iteración 6. La RAM del backend se mide en el cambio 2 (consulta respondida).

## Historial de iteraciones

| Iter. | Inicio | Fin | PR | Versión | Resumen |
|---|---|---|---|---|---|
| 0 | 2026-12-21 | 2026-12-21 | Un PR por repositorio: `Desarrollo`, `scandalo-backend`, `scandalo-ocr` y `scandalo-web`, todos el n.º 1 | `v0.0.0` | Repositorios y CI, 20 tablas con RLS, servicios desplegados en desarrollo, prueba técnica de OCR (I-09 no se cumple: OCR de desarrollo en la PC) |
| 1 | 2026-12-21 | 2026-12-22 | `scandalo-backend` 7, `scandalo-web` 7 y `Desarrollo` 2 | `v0.1.0` | Seguridad y cuentas: registro, ingreso con correo y con Google, negocio, roles, plan y perfil. Después se sumó el acceso de desarrolladores a la versión de prueba |
| 2 | 2026-12-22 | 2026-12-22 | `scandalo-backend` 10, `scandalo-web` 10 y `Desarrollo` 4 | `v0.2.0` | Insumos con costo vigente, historial de precios con variación de 30 días y proveedores con sus insumos |

## Matriz de trazabilidad (42 requisitos funcionales)

| RF | Nombre | Iter. | Estado | Pruebas | PR |
|---|---|---|---|---|---|
| SG-1 | Registro | 1 | Hecho | ConsentimientoIntegracionTest, google.spec, cp-02-google.e2e, ReglaContrasenaTest, ServicioRegistroTest, RegistroControllerTest, registro.spec | |
| SG-2 | Alta del negocio | 1 | Hecho | CuitTest, ServicioNegociosTest, RepositorioNegociosTest, NegociosControllerTest, AislamientoEntreNegociosTest, alta-negocio.spec, cu-04-alta-negocio.e2e | |
| SG-3 | Inicio de sesión | 1 | Hecho | google.spec, cp-02-google.e2e, sin-servicio.e2e, RegistroIntentosTest, ServicioSesionTest, SesionControllerTest, ValidacionTokenTest, cp-01-ingreso.e2e | |
| SG-4 | Recuperación de contraseña | 1 | Hecho | ServicioRecuperacionTest, RecuperacionControllerTest, ClienteAuthSupabaseTest, recuperar.spec, nueva-contrasena.spec, cu-03-recuperar-contrasena.e2e | |
| SG-5 | Selección de negocio | 1 | Hecho | NegocioActivoTest, servicio-negocios.spec, elegir-negocio.spec, marco.spec, cp-01-7-elegir-negocio.e2e | |
| SG-6 | Usuarios del negocio (plan avanzado) | 6 | Pendiente | | |
| SG-7 | Perfil y baja de la cuenta | 1 | Hecho | ServicioPerfilTest, AdministradorCuentasSupabaseTest, PerfilIntegracionTest, perfil.spec, cu-06-perfil.e2e | Falta «eliminar el negocio» (iteración 6) |
| SG-8 | Plan del negocio | 1 | En curso (control de plan hecho; ver y cambiar el plan en la iteración 6) | NegocioActivoTest, plan-avanzado.spec | |
| SG-9 | Cierre de sesión | 1 | Hecho | SesionControllerTest, sesion.spec, cp-01-ingreso.e2e | |
| ID-1 | Carga de comprobante | 3 | Pendiente | | |
| ID-2 | Procesamiento automático | 3 | Pendiente | | |
| ID-3 | Revisión y confirmación | 3 | Pendiente | | |
| ID-4 | Carga manual | 3 | Pendiente | | |
| ID-5 | Listado de comprobantes | 3 | Pendiente | | |
| PP-1 | Proveedores | 2 | Hecho | TelefonoTest, CuitTest, ProveedoresIntegracionTest, proveedores.spec, marco.spec, cu-13-proveedores.e2e | Crear desde un comprobante: iteración 3 |
| PP-2 | Ingredientes por proveedor | 2 | Hecho | ProveedoresIntegracionTest, proveedores.spec, cu-13-proveedores.e2e | Completar sola al confirmar: iteración 3 |
| PP-3 | Armado de pedido (plan avanzado) | 6 | Pendiente | | |
| PP-4 | Envío de pedido (plan avanzado) | 6 | Pendiente | | |
| PP-5 | Recepción (plan avanzado) | 6 | Pendiente | | |
| IN-1 | Ingredientes | 2 | Hecho | IngredientesIntegracionTest, DecimalesTest, insumos.spec, numeros.spec, cu-17-insumos.e2e |  |
| IN-2 | Costo unitario vigente | 2 | En curso (ajuste manual hecho) | IngredientesIntegracionTest, insumos.spec, cu-17-insumos.e2e | Actualización por factura: iteración 3 |
| IN-3 | Historial de precios | 2 | Hecho | VariacionTest, HistorialIntegracionTest, historial.spec, insumos.spec, cu-18-historial.e2e |  |
| IN-4 | Stock (plan avanzado) | 6 | Pendiente | | |
| IN-5 | Ventas del día (plan avanzado) | 6 | Pendiente | | |
| IN-6 | Ajustes y mermas (plan avanzado) | 6 | Pendiente | | |
| IN-7 | Conversión de unidades | 2 | En curso (cálculo hecho) | UnidadTest | La usan los comprobantes (3) y las recetas (4) |
| PC-1 | Platos | 4 | Pendiente | | |
| PC-2 | Escandallo | 4 | Pendiente | | |
| PC-3 | Cálculo del costo y del precio | 4 | Pendiente | | |
| PC-4 | Recálculo automático | 4 | Pendiente | | |
| PC-5 | Fijación del precio de carta | 4 | Pendiente | | |
| PC-6 | Importar la carta desde un menú | 4 | Pendiente | | |
| PC-7 | Consulta de recetas | 4 | Pendiente | | |
| AN-1 | Generación de alertas | 5 | Pendiente | | |
| AN-2 | Bandeja de alertas | 5 | Pendiente | | |
| AN-3 | Resumen por correo | 5 | Pendiente | | |
| AN-4 | Configuración | 5 | Pendiente | | |
| AN-5 | Alertas por rol | 5 | Pendiente | | |
| RD-1 | Dashboard | 7 | Pendiente | | |
| RD-2 | Evolución de costos y márgenes (plan avanzado) | 7 | Pendiente | | |
| RD-3 | Compras por proveedor (plan avanzado) | 7 | Pendiente | | |
| RD-4 | Exportación (plan avanzado) | 7 | Pendiente | | |
