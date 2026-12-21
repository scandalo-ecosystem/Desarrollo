# Estado del desarrollo — Scandalo

Lo mantiene la IA de desarrollo. Se lee al **empezar** cada sesión y se actualiza al **terminar**. Las fechas van en formato AAAA-MM-DD.

## Ahora

- **Iteración en curso:** ninguna. La 0 (Fundaciones) se cerró el 2026-12-21; la próxima es la 1 (Seguridad y cuentas, SG), según `docs/METODOLOGIA.md`.
- **Último paso hecho:** paso 6, cierre de la iteración 0 (2026-12-21): merge de los 4 PR a `main`, Render en `main` y etiqueta `v0.0.0`.
- **Próximo paso:** planificar la iteración 1 (SG): rama `iter-1-seguridad`, lista de cambios de OpenSpec y medición de la RAM del backend. En la iteración 3 el OCR de desarrollo corre en la PC con Docker.
- **Bloqueos:** — (Docker Desktop tiene que estar abierto para los pasos 3 y 4).

## Agentes trabajando

Cada agente se anota antes de empezar y borra su fila al terminar (`AGENTS.md`, sección 9). Las notas incluyen el número de migración reservado y la configuración de servicios en la nube.

| Agente (modelo) | Cambio de OpenSpec | Repositorios | Rama o worktree | Desde | Notas |
|---|---|---|---|---|---|

## Consultas al usuario

| Fecha | Consulta | Opciones (recomendada primero) | Respuesta |
|---|---|---|---|
| 2026-12-21 | **Supuesto I-09 no se cumple:** docTR no entra en la instancia gratuita de Render (512 MB, 0,1 CPU); muere por memoria con la primera foto, también achicada a 1000 px y también con OnnxTR (mismos modelos en ONNX Runtime). Con 2 GB y 1 CPU anda bien (O-02 y R-03 OK). No hace falta hasta la iteración 3. | 1) En desarrollo, el OCR corre en la computadora de un integrante con Docker y el servicio de Render queda como esqueleto; es la salida que prevé I-09 y no suma costo (recomendada). 2) Pasar `scandalo-ocr` a Render Standard (2 GB) durante el desarrollo: sube el CAPEX. 3) Aparte: usar OnnxTR en lugar de docTR con PyTorch (mismos modelos; pico de 1 GB en vez de 1,5 GB, carga en 1,5 s y imagen más chica), lo que cambia una decisión del stack. | 2026-12-21: opción 1. En desarrollo el OCR corre en la PC con Docker; OnnxTR no se adopta. |
| 2026-12-21 | Render Free no muestra la memoria del servicio (pide plan pago). El backend arrancó en 67 s y no se cayó con 512 MB, pero falta el número de RAM. | 1) Medirla con un endpoint de Actuator o un log de la JVM en la iteración 1 (recomendada). 2) Aceptar «no se cayó» como evidencia. | 2026-12-21: opción 1. Se mide en la iteración 1. |

## Supuestos técnicos

El equipo aprobó los 54 sin cambios (2026-12-15). Anotar acá los que no se cumplan al medirlos y avisar al usuario.

| Supuesto | Qué se midió | Qué se propone |
|---|---|---|
| | | |

## Plan de la iteración en curso

Se completa en el paso «Planificar» de `docs/METODOLOGIA.md`. El detalle de cada cambio (requisitos, escenarios y tareas) está en `openspec/changes/`; acá no se repite.

| Orden | Cambio de OpenSpec | CU / RF | CP | Estado |
|---|---|---|---|---|
| 1 | Preparación (sin cambio de OpenSpec) | — | — | Hecho 2026-12-21 |
| 2 | `repositorios-y-ci` | RNF-09, P-01, P-03 | — | Hecho 2026-12-21, archivado |
| 3 | `prueba-tecnica-ocr` | RNF-02, R1 | — | Hecho 2026-12-21, archivado |
| 4 | `esquema-inicial` | 20 tablas, RNF-11, RNF-12 | CP-12.3 (base de prueba) | Hecho 2026-12-21, archivado |
| 5 | `despliegue-desarrollo` | — | CP-12.3 (base real) | Hecho 2026-12-21, archivado |

## Historial de iteraciones

| Iter. | Inicio | Fin | PR | Versión | Resumen |
|---|---|---|---|---|---|
| 0 | 2026-12-21 | 2026-12-21 | Un PR por repositorio: `Desarrollo`, `scandalo-backend`, `scandalo-ocr` y `scandalo-web`, todos el n.º 1 | `v0.0.0` | Repositorios y CI, 20 tablas con RLS, servicios desplegados en desarrollo, prueba técnica de OCR (I-09 no se cumple: OCR de desarrollo en la PC) |

## Matriz de trazabilidad (42 requisitos funcionales)

| RF | Nombre | Iter. | Estado | Pruebas | PR |
|---|---|---|---|---|---|
| SG-1 | Registro | 1 | Pendiente | | |
| SG-2 | Alta del negocio | 1 | Pendiente | | |
| SG-3 | Inicio de sesión | 1 | Pendiente | | |
| SG-4 | Recuperación de contraseña | 1 | Pendiente | | |
| SG-5 | Selección de negocio | 1 | Pendiente | | |
| SG-6 | Usuarios del negocio (plan avanzado) | 6 | Pendiente | | |
| SG-7 | Perfil y baja de la cuenta | 1 | Pendiente | | |
| SG-8 | Plan del negocio | 1 | Pendiente | | |
| SG-9 | Cierre de sesión | 1 | Pendiente | | |
| ID-1 | Carga de comprobante | 3 | Pendiente | | |
| ID-2 | Procesamiento automático | 3 | Pendiente | | |
| ID-3 | Revisión y confirmación | 3 | Pendiente | | |
| ID-4 | Carga manual | 3 | Pendiente | | |
| ID-5 | Listado de comprobantes | 3 | Pendiente | | |
| PP-1 | Proveedores | 2 | Pendiente | | |
| PP-2 | Ingredientes por proveedor | 2 | Pendiente | | |
| PP-3 | Armado de pedido (plan avanzado) | 6 | Pendiente | | |
| PP-4 | Envío de pedido (plan avanzado) | 6 | Pendiente | | |
| PP-5 | Recepción (plan avanzado) | 6 | Pendiente | | |
| IN-1 | Ingredientes | 2 | Pendiente | | |
| IN-2 | Costo unitario vigente | 2 | Pendiente | | |
| IN-3 | Historial de precios | 2 | Pendiente | | |
| IN-4 | Stock (plan avanzado) | 6 | Pendiente | | |
| IN-5 | Ventas del día (plan avanzado) | 6 | Pendiente | | |
| IN-6 | Ajustes y mermas (plan avanzado) | 6 | Pendiente | | |
| IN-7 | Conversión de unidades | 2 | Pendiente | | |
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
