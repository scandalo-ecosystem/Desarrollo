# Estado del desarrollo — Scandalo

Lo mantiene la IA de desarrollo. Se lee al **empezar** cada sesión y se actualiza al **terminar**. Las fechas van en formato AAAA-MM-DD.

## Ahora

- **Iteración en curso:** 3, Ingesta de documentos (ID). Empezó el 2026-12-22, rama `iter-3-ingesta`.
- **Último paso hecho:** `consultar-y-anular` archivado (2026-12-22): con él quedan construidos los 5 cambios de la iteración 3. Recorrido con backend y PostgreSQL reales y Storage simulado: detalle, filtros, anular, volver a cargar y anular con un precio posterior, en computadora y 360 px. Con 10.000 comprobantes, la lista responde en 16 ms y con todos los filtros en 49 ms (mediana en la PC). No se probó en un teléfono físico ni el PDF incrustado con un enlace de Supabase.
- **Próximo paso:** iteración 3 publicada como `v0.3.0`; probada en la web. Falta la prueba en un teléfono físico; después, planificar la iteración 4 (rama `iter-4-platos`). El lector corre en la PC con `docker compose up -d` en `scandalo-ocr` y desde el 2026-12-22 lee la base publicada (`scandalo-dev`), ya no la local, con un modelo gratuito: solo comprobantes ficticios. Migraciones desde V11.
- **Para retomar en local:** la base `scandalo-pg-local` es persistente desde el 2026-12-22 (volumen `scandalo-pg-datos`, sin `--rm`; comprobado que los datos siguen después de detenerla). Abrir Docker Desktop y: 1) `docker start scandalo-pg-local`; 2) backend, desde `scandalo-backend`, con `DB_URL=jdbc:postgresql://localhost:55432/scandalo DB_USUARIO=postgres DB_CONTRASENA=local SUPABASE_URL=https://lwvkzkhgwtlrpqdwgtlt.supabase.co SUPABASE_CLAVE_PUBLICA=<clave publicable> WEB_URL=http://localhost:4200 ./mvnw spring-boot:run`; 3) web, desde `scandalo-web`, con `npx ng serve --port 4200`. Al terminar, `docker stop scandalo-pg-local`; no borrar el volumen. Si hay que crearla de nuevo: `docker run -d --name scandalo-pg-local -e POSTGRES_PASSWORD=local -e POSTGRES_DB=scandalo -p 55432:5432 -v scandalo-pg-datos:/var/lib/postgresql/data postgres:17-alpine`.
- **Bloqueos:** el envío real de correos de verificación necesita Brevo como SMTP de Supabase (consulta abierta).

## Publicación de la iteración 3

Cada paso se hace con el OK del usuario y en este orden.

1. [x] (2026-12-22) **Rol del lector en `scandalo-dev`:** correr `scandalo-backend/docs/rol-ocr.sql` en el editor SQL de Supabase. Va antes que el backend: la migración V8 le da permisos solo si el rol ya existe.
2. [x] (2026-12-22) **Contraseña del rol:** la pone el usuario, en una consulta aparte que no se guarda.
3. [x] (2026-12-22) **Render, `scandalo-backend`:** comprobar que `SUPABASE_CLAVE_SECRETA` esté cargada (solo el nombre): sin ella no se guardan archivos. `OCR_URL` queda vacía, porque el lector corre en una PC.
4. [x] (2026-12-22) **Unir los PR:** backend, ocr, web y Desarrollo. Entre backend y web, esperar a que `/estado` responda y que estén aplicadas V8, V9 y V10.
5. [x] (2026-12-22) **Lector contra `scandalo-dev`:** el usuario cambia `DB_URL` y `DB_CONTRASENA` en `scandalo-ocr/.env.secretos`, y se arranca con `docker compose up -d`. Mientras esté apagado, los comprobantes quedan «En proceso»; la carga a mano funciona igual.
6. [x] (2026-12-22) **Prueba rápida** en la web publicada con la factura ficticia `factura-a.pdf`: subida, lectura en 21 s, revisión, confirmación (muzzarella de 7.000 a 7.420), PDF incrustado con el enlace real de Supabase y anulación (volvió a 7.000). La IA gratuita leyó 45 L de aceite en lugar de 30, y el sistema lo marcó como dudoso. Falta probar en un teléfono físico.
7. [x] (2026-12-22) Etiquetas `v0.3.0` en los cuatro repositorios.

Con el modelo gratuito de OpenRouter solo se suben comprobantes ficticios. En Render, `scandalo-ocr` publica la imagen sin docTR: sin variables arranca, usa 58 MB y no toma tareas (medido en la PC con 512 MB).

## Agentes trabajando

Cada agente se anota antes de empezar y borra su fila al terminar (`AGENTS.md`, sección 9). Las notas incluyen el número de migración reservado y la configuración de servicios en la nube.

| Agente (modelo) | Cambio de OpenSpec | Repositorios | Rama o worktree | Desde | Notas |
|---|---|---|---|---|---|
| Claude Code (Opus 5.6) | iteración 3 (`cargar-comprobantes` y siguientes) | workspace, backend, ocr, web | `iter-3-ingesta` | 2026-12-22 | Reserva las migraciones V8 en adelante de la iteración 3 |

## Consultas al usuario

| Fecha | Consulta | Opciones (recomendada primero) | Respuesta |
|---|---|---|---|
| 2026-12-22 | **Cuenta de DeepSeek** para que la IA interprete los comprobantes (cambio 2). Cargar saldo es un pago: Costos estima USD 0,69 por mes con 10 locales. | 1) El usuario crea la cuenta y carga el mínimo ahora que el cambio 2 está construido con el doble de prueba (recomendada). 2) Seguir con el cambio 3 y crearla después. **Por ahora se usa un modelo gratuito de OpenRouter (2026-12-22)**; DeepSeek hace falta para comprobantes reales. | |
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

**Iteración 3: Ingesta de documentos.** Las anteriores quedaron en `main` (sus cambios están en `openspec/changes/archive/`).

| Orden | Cambio de OpenSpec | CU / RF | CP | Estado |
|---|---|---|---|---|
| 1 | `cargar-comprobantes` | CU-08, ID-1, ID-5 (lista) | CP-03 | Archivado (2026-12-22) |
| 2 | `leer-comprobantes` | CU-09, ID-2 | CP-04 | Terminado y archivado. Probado con Storage real e IA real gratuita; RNF-03 se mide con DeepSeek y el lote P-04 |
| 3 | `revisar-y-confirmar` | CU-10, ID-3, IN-2 (por factura), PP-2 | CP-05 | Terminado y archivado (2026-12-22). Platos y alertas de CP-05 se completan en las iteraciones 4 y 5 |
| 4 | `cargar-a-mano` | CU-11, ID-4, ID-2.1, ID-2.2 | CP-04.4 | Terminado y archivado (2026-12-22) |
| 5 | `consultar-y-anular` | CU-12, ID-5 (detalle, filtros, gasto y anulación) | CP-06 | Terminado y archivado (2026-12-22) |

CP-05 y CP-06 incluyen platos (iteración 4), alertas (5) y stock (6): esas partes se completan en su iteración. El lote de 50 comprobantes reales (P-04) para medir precisión y tiempos lo arma el equipo.

## Historial de iteraciones

| Iter. | Inicio | Fin | PR | Versión | Resumen |
|---|---|---|---|---|---|
| 0 | 2026-12-21 | 2026-12-21 | Un PR por repositorio: `Desarrollo`, `scandalo-backend`, `scandalo-ocr` y `scandalo-web`, todos el n.º 1 | `v0.0.0` | Repositorios y CI, 20 tablas con RLS, servicios desplegados en desarrollo, prueba técnica de OCR (I-09 no se cumple: OCR de desarrollo en la PC) |
| 1 | 2026-12-21 | 2026-12-22 | `scandalo-backend` 7, `scandalo-web` 7 y `Desarrollo` 2 | `v0.1.0` | Seguridad y cuentas: registro, ingreso con correo y con Google, negocio, roles, plan y perfil. Después se sumó el acceso de desarrolladores a la versión de prueba |
| 2 | 2026-12-22 | 2026-12-22 | `scandalo-backend` 10, `scandalo-web` 10 y `Desarrollo` 4 | `v0.2.0` | Insumos con costo vigente, historial de precios con variación de 30 días y proveedores con sus insumos |
| 3 | 2026-12-22 | 2026-12-22 | `scandalo-backend` 11, `scandalo-ocr` 4, `scandalo-web` 11 y `Desarrollo` 5 | `v0.3.0` | Facturas y remitos: carga, lectura automática, revisión, carga a mano, detalle, anulación y gasto del mes |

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
| ID-1 | Carga de comprobante | 3 | Publicado y probado en la web | `ComprobantesIntegracionTest`, `cp-03-cargar-comprobantes.e2e.ts` | |
| ID-2 | Procesamiento automático | 3 | Publicado y probado en la web | `cp-04-lectura.e2e.ts` y pruebas de `scandalo-ocr` | Falta medir RNF-03 con DeepSeek y el lote P-04 |
| ID-3 | Revisión y confirmación | 3 | Publicado y probado en la web | PreciosDeFacturaTest, SugerenciasTest, RevisionIntegracionTest, cuentas.spec, revisar.spec, cp-05-revisar.e2e | |
| ID-4 | Carga manual | 3 | Publicado (falta probarlo en la web) | RevisionIntegracionTest, revisar.spec, cu-11-cargar-a-mano.e2e | |
| ID-5 | Listado de comprobantes | 3 | Publicado y probado en la web | ConsultaIntegracionTest, detalle.spec, cp-06-anular.e2e | Falta revertir stock (iteración 6) y recalcular platos y alertas (4 y 5) |
| PP-1 | Proveedores | 2 | Hecho | TelefonoTest, CuitTest, ProveedoresIntegracionTest, proveedores.spec, marco.spec, cu-13-proveedores.e2e | Crear desde un comprobante: publicado con la iteración 3 |
| PP-2 | Ingredientes por proveedor | 2 | Hecho | ProveedoresIntegracionTest, proveedores.spec, cu-13-proveedores.e2e | Completar sola al confirmar: publicado con la iteración 3 |
| PP-3 | Armado de pedido (plan avanzado) | 6 | Pendiente | | |
| PP-4 | Envío de pedido (plan avanzado) | 6 | Pendiente | | |
| PP-5 | Recepción (plan avanzado) | 6 | Pendiente | | |
| IN-1 | Ingredientes | 2 | Hecho | IngredientesIntegracionTest, DecimalesTest, insumos.spec, numeros.spec, cu-17-insumos.e2e |  |
| IN-2 | Costo unitario vigente | 2 | En curso (ajuste manual hecho) | IngredientesIntegracionTest, insumos.spec, cu-17-insumos.e2e | Actualización por factura: publicada con la iteración 3 |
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
