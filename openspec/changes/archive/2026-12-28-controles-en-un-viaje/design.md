## Context

Los controles viven en cuatro lugares: `CuentaVigenteConfig` (usa `CuentasEliminadas` y `Consentimientos`), `ControlDesarrolladores` (usa `ServicioDesarrolladores`) y `ResolvedorNegocioActivo` (usa `RepositorioMembresias`). Cada uno consulta la base por su cuenta. `/estado` y los 401 tardan 0,2 s porque no la tocan.

## Goals / Non-Goals

**Goals:** una consulta de control por solicitud; mismas respuestas, mismos códigos y mismo orden.

**Non-Goals:** guardar resultados entre solicitudes; optimizar las consultas de cada pantalla (se decide con las mediciones de esta iteración).

## Decisions

- **Una consulta que trae los cuatro datos**, hecha por el primer interceptor y guardada como atributo de la solicitud. Los otros controles la leen de ahí. Sin cabecera de negocio válida, la parte de la membresía vuelve vacía y el 400 lo sigue dando el resolvedor.
- **Cada control conserva su regla y su mensaje.** Solo cambia de dónde sale el dato. Las pruebas actuales de cada control quedan como están y tienen que pasar.
- **Los rechazos siguen anotándose igual** en el registro de desarrolladores. Esa escritura no entra en la consulta única: ocurre solo al rechazar o en el primer pedido de una sesión.
- **Descartado: memoria con vencimiento.** Demora el corte del acceso.
- **Descartado: consultas en paralelo.** Ocupa más conexiones por pedido y complica el código.

## Risks / Trade-offs

- [Un error en la consulta única afecta todos los controles] → una prueba por cada control que falla, otra por cada par que falla a la vez, y las de aislamiento (CP-12) sin tocar.
- [La causa puede ser otra] → la tarea 1.1 mide antes de cambiar. Si no se confirma, se para y se corrige esta propuesta.
