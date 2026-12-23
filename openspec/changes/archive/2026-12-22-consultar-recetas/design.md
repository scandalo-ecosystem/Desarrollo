# Diseño: consultar-recetas

## Context

`GET /platos` y `GET /platos/{id}` responden 403 al Cocinero. En la web, `menu/:id` abre el escandallo y la guarda `conGestion` lo manda al Dashboard. Insumos ya responde a la misma dirección con y sin costos según el rol.

## Goals / Non-Goals

**Goals:** que un costo no pueda llegarle al Cocinero ni por error.
**Non-Goals:** cambiar lo que ven el Dueño y el Encargado; pantallas de otros módulos.

## Decisions

- **Mismas direcciones, otra respuesta.** `GET /platos` y `GET /platos/{id}` devuelven al Cocinero objetos propios (`RecetaListada`, `Receta`) que no tienen campos de costo, precio, margen ni margen objetivo (Diseño, DTO). Alternativa descartada: vaciar esos campos en el objeto de siempre; un campo agregado más adelante podría filtrarse. Una dirección `/recetas` aparte también se descartó: CP-11.2 pide el plato mismo.
- **Consulta propia en el repositorio:** no lee las columnas de costo ni de precio, y filtra por negocio y activos.
- **Nada indirecto:** los insumos van por nombre, porque el orden por peso revela los costos. Ordenar platos por margen responde 403, igual que los paneles de margen, el cálculo y los platos afectados.
- **Plato inactivo o de otro negocio:** 404 los dos.
- **Cantidad limpia:** la calcula el backend con `ItemReceta.cantidadNeta()`, que ya existe.
- **Web:** `menu/:id` elige por rol entre el escandallo y la pantalla nueva `receta`, para que un enlace compartido sirva a los dos. El Menú reutiliza las tarjetas. `menu/nuevo` sigue cerrado.

## Risks / Trade-offs

- [Un campo nuevo con costos se agrega a la receta] → Una prueba compara la respuesta completa, campo por campo: si aparece uno de más, falla.
- [Nadie puede usarlo publicado hasta que haya invitaciones] → Se construye ahora porque es de este módulo y deja completa la parte de recetas de CP-11.
