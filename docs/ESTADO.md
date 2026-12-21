# Estado del desarrollo — Scandalo

Lo mantiene la IA de desarrollo. Se lee al **empezar** cada sesión y se actualiza al **terminar**. Las fechas van en formato AAAA-MM-DD.

## Ahora

- **Iteración en curso:** 0. Fundaciones (empezó el 2026-12-21; plan aprobado por el usuario).
- **Último paso hecho:** paso 5, `despliegue-desarrollo` (2026-12-21): Supabase `scandalo-dev` migrado, backend y OCR en Render, web en https://scandalo-web.vercel.app mostrando «Backend disponible»; CP-12.3 en la base real en verde. Cambio archivado.
- **Próximo paso:** paso 3, `prueba-tecnica-ocr` (necesita 1 o 2 fotos de celular de la factura y el remito ficticios impresos). Después, paso 6: cierre de la iteración 0 (PR a `main` en los 4 repositorios, pasar Render a `main`, quitar el disparador temporal del despliegue web, etiqueta `v0.0.0`).
- **Bloqueos:** — (Docker Desktop tiene que estar abierto para los pasos 3 y 4).

## Agentes trabajando

Cada agente se anota antes de empezar y borra su fila al terminar (`AGENTS.md`, sección 9). Las notas incluyen el número de migración reservado y la configuración de servicios en la nube.

| Agente (modelo) | Cambio de OpenSpec | Repositorios | Rama o worktree | Desde | Notas |
|---|---|---|---|---|---|

## Consultas al usuario

| Fecha | Consulta | Opciones (recomendada primero) | Respuesta |
|---|---|---|---|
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
| 3 | `prueba-tecnica-ocr` | RNF-02, R1 | — | Pendiente |
| 4 | `esquema-inicial` | 20 tablas, RNF-11, RNF-12 | CP-12.3 (base de prueba) | Hecho 2026-12-21, archivado |
| 5 | `despliegue-desarrollo` | — | CP-12.3 (base real) | Hecho 2026-12-21, archivado |

## Historial de iteraciones

| Iter. | Inicio | Fin | PR | Versión | Resumen |
|---|---|---|---|---|---|
| | | | | | |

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
