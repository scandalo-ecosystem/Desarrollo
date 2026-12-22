# Diseño: seleccion-de-negocio-y-plan

## Context

`alta-del-negocio` dejó el negocio activo en la cabecera `X-Negocio-Id`, validado contra `USUARIO_NEGOCIOS` por `NegocioActivo` (negocio, usuario, rol y plan de la base). La web recuerda el negocio en `localStorage` (`scandalo.negocio`) y el menú ya lista los negocios. Falta decidir cuándo preguntar y cómo cambiar, y el control de plan y de rol que piden SG-5, SG-8 y la regla «rol y plan se verifican en el servicio».

## Goals / Non-Goals

**Goals:** elegir al ingresar con varios negocios; cambiar en cualquier momento; sumar otro negocio; un único punto de control de plan y rol en el backend y un componente de plan avanzado en la web.
**Non-Goals:** configuración del plan y modo solo consulta (iteración 6); funciones avanzadas concretas.

## Decisions

- **Backend:** `Rol.alcanza(Rol minimo)` con el orden DUENO > ENCARGADO > COCINERO. `NegocioActivo.exigirRol(Rol)` y `exigirPlanAvanzado()` lanzan `ErrorDeNegocio(403, …)` con los textos aprobados. Se llaman en el servicio, no con anotaciones en el controlador, para que una prueba del servicio los cubra y no dependan de la capa web. Alternativa descartada: `@PreAuthorize` con expresiones, que deja la regla lejos del caso de uso.
- **Elegir al ingresar:** el ingreso borra el negocio recordado y navega a `/dashboard`; la guarda `conNegocio` ve que hay más de un negocio y ninguno elegido en esta sesión, y lleva a `/elegir-negocio`. Un negocio elegido (en la lista, en el menú o al crearlo) queda guardado, y al recargar se usa ese (decisión 5 de la propuesta). Con un solo negocio se elige solo.
- **Cambiar:** el menú llama a `ServicioNegocios.elegir(id)` y navega a `/dashboard`. Como el interceptor lee el negocio activo en cada solicitud, la pantalla nueva ya pide con la cabecera correcta. En el celular, la píldora de la barra superior abre un menú con los negocios.
- **Agregar negocio:** ruta `/agregar-negocio` con el mismo componente del alta (`AltaNegocioPage` con `data: { agregar: true }`), que cambia el título y saca «Paso 2 de 2». Protegida con `conNegocio`; el alta del primer ingreso sigue con `sinNegocio`.
- **Componente `app-plan-avanzado`:** recibe el contenido de la función; si el negocio activo es AVANZADO lo muestra, si no muestra la etiqueta y el aviso. Así cada pantalla futura envuelve su función sin repetir la regla.

## Risks / Trade-offs

- [El plan visible en la web puede quedar viejo si el Dueño lo cambia desde otra sesión] → El backend controla en cada solicitud; la web recarga la lista al cambiar de negocio.
