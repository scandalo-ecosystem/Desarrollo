# Diseño: configurar-negocio

## Context

`NEGOCIOS` ya tiene todas las columnas. `NegocioActivo` lee el plan y el rol en cada solicitud, así que un cambio de plan vale desde la siguiente. Las claves foráneas a `NEGOCIOS` no borran en cascada. `ServicioEquipo` ya bloquea la fila del negocio al cambiar personas.

## Goals / Non-Goals

**Goals:** que el Dueño administre su negocio sin ayuda y que eliminarlo no deje datos ni archivos.
**Non-Goals:** pagos, papelera o recuperación, modo consulta de funciones que aún no existen.

## Decisions

- **Rutas:** `PUT /negocios/{id}`, `PUT /negocios/{id}/plan`, `GET /negocios/{id}/descarga` y `DELETE /negocios/{id}`. Exigen rol Dueño, y el `{id}` tiene que ser el negocio activo; si no, 404 (CP-12).
- **Validaciones:** las mismas del alta, en un solo lugar. El plan no se cambia por la ruta de los datos.
- **Paso al básico:** en una transacción, con la fila del negocio bloqueada, cambia el plan, quita a las demás personas y cancela las invitaciones. La web manda la lista de personas que mostró; si cambió, responde 409 y vuelve a preguntar. Así nadie pierde el acceso sin que el Dueño lo haya visto.
- **Aceptar una invitación** ya exige plan avanzado y toma la misma fila: no puede entrar nadie durante el cambio.
- **Eliminar:** una transacción bloquea el negocio, junta las rutas de los archivos, borra las tablas en orden (de las que dependen hacia `NEGOCIOS`) y, al final, borra los archivos en Storage. Si Storage falla, se deshace y responde 503: el negocio sigue y se puede reintentar. Es el criterio de la baja de la cuenta.
  - Alternativa descartada: `on delete cascade`. Un borrado por error de una fila arrastraría todo sin aviso.
- **Archivos:** en tandas de hasta 1.000 por pedido. Una carga en curso espera el bloqueo y falla, y borra su propio archivo.
- **Que no quede una tabla olvidada:** una prueba busca en el catálogo de PostgreSQL todas las tablas que dependen de `NEGOCIOS` y comprueba que quedan sin filas del negocio. Los cambios 3 a 7 no pueden olvidarse de sumarlas.
- **Descarga:** ZIP armado al momento, sin guardarlo. CSV en UTF-8 con BOM, punto y coma y coma decimal, para Excel en español. Las celdas de texto que empiezan con `=`, `+`, `-` o `@` llevan un apóstrofo, para que Excel no las ejecute como fórmula.
- **Web:** rutas `/negocio/datos` y `/negocio/plan` con guarda de Dueño. Al eliminar, pasa a otro negocio, a la lista para elegir o al alta.

## Risks / Trade-offs

- [Eliminar por error] → Nombre escrito, descarga ofrecida antes y texto que dice que no se puede deshacer.
- [Storage falla a mitad] → Pueden faltar algunos archivos de un negocio que sigue existiendo; reintentar completa el borrado.
- [Un Dueño quita a otro al pasar al básico] → Ya puede hacerlo desde «Usuarios»; la confirmación lo nombra.
