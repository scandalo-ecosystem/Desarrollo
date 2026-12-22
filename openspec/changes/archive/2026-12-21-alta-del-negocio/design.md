# Diseño: alta-del-negocio

## Context

Las tablas `NEGOCIOS` y `USUARIO_NEGOCIOS` existen desde V1 (`tipo_rubro varchar(20)`, `cuit_rut varchar(13)`, `moneda_defecto char(3) default 'ARS'`, `plan` con CHECK). La sesión con JWT está hecha (`ingreso-con-correo`). Arquitectura pide que todas las solicitudes, salvo el ingreso, lleven el negocio activo validado contra la membresía, y la regla del backend dice que cada método de repositorio recibe el `negocioId`.

## Goals / Non-Goals

**Goals:** crear el negocio con su Dueño; mecanismo único de negocio activo que usan todos los módulos; marco de la web con el menú.
**Non-Goals:** cambiar de negocio (cambio 4), bloquear por plan (cambio 4), configuración del negocio (iteración 6).

## Decisions

- **Dominio:** `Cuit` (registro que normaliza a `XX-XXXXXXXX-X` y valida el dígito verificador con los pesos 5,4,3,2,7,6,5,4,3,2; resto 11 → 0, resto 10 → inválido), enumeraciones `Rubro` (RESTAURANTE, BAR, CAFETERIA, ROTISERIA, FOOD_TRUCK, VIANDAS, OTRO), `Moneda` (ARS, USD), `Plan` (BASICO, AVANZADO) y `Rol` (DUENO, ENCARGADO, COCINERO). El rubro se valida en el dominio; no se agrega CHECK a la base para no cambiar el esquema.
- **`POST /negocios`** con `@Transactional`: inserta en `NEGOCIOS` y en `USUARIO_NEGOCIOS` con DUENO. Responde 201 con `{id, nombre, rol, plan}`. Errores con el formato `{mensaje, detalles}` de siempre.
- **Negocio activo:** `comun/negocio/NegocioActivo` (record `negocioId, rol, plan`) que resuelve un `HandlerMethodArgumentResolver` a partir de `X-Negocio-Id` y del `sub` del JWT, con una consulta a `USUARIO_NEGOCIOS` join `NEGOCIOS`. Sin cabecera o mal formada → 400; sin membresía → 403. Un controlador que lo declara como parámetro no puede ejecutarse sin él. Alternativa descartada: filtro de servlet para todas las rutas, porque `/me/negocios` y `POST /negocios` no tienen negocio activo.
- **CP-12.1:** `GET /negocios/{id}` busca con `WHERE n.id = ? AND un.usuario_id = ?`; si no hay fila, 404. Sirve de modelo para los recursos de las iteraciones siguientes (todo recurso se busca con su `negocio_id`).
- **Web:** `ServicioNegocios` con `negocios` (signal), `activo` (guardado en `localStorage` `scandalo.negocio`, validado contra la lista) y `crear()`. El interceptor suma `X-Negocio-Id` cuando hay negocio activo. Guardas: `conNegocio` (sin negocios → `/alta-negocio`) y `sinNegocio` para el alta. Marco `app/marco/` con menú lateral y barra inferior (punto de corte 768 px) y `<router-outlet>`; rutas hijas `dashboard`, `insumos`, `proveedores`, `menu`, `facturas`, `reportes` (estas cinco con la página provisoria, si se aprueba).
- **Al salir** se borra también el negocio activo guardado.

## Risks / Trade-offs

- [Una consulta de membresía por solicitud] → Es un índice único (`usuario_id, negocio_id`); se mide en las pruebas de rendimiento de la iteración 7 y, si hace falta, se cachea unos segundos.
- [El negocio activo guardado puede quedar viejo si quitan al usuario] → La web lo valida contra `GET /me/negocios` al iniciar y el backend responde 403 de todos modos.
