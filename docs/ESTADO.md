# Estado del desarrollo — Scandalo

Lo mantiene la IA de desarrollo. Se lee al **empezar** cada sesión y se actualiza al **terminar**. Las fechas van en formato AAAA-MM-DD.

## Ahora

- **Iteración en curso:** la **8, Cierre**. Los trabajos 1 a 6 se publicaron el 2026-12-28 (`v0.8.0`); queda el 7, que mide la lectura.
- **Último paso hecho:** publicación de la iteración 8 (2026-12-28): backend PR 18 (sin migraciones), lector PR 9, web PR 31 y Desarrollo PR 12. Comprobado: Render publicó el commit `edcc390`, la web nueva está en línea, las rutas piden sesión y el lector de la PC corre con PyTorch 2.13.0 y lee la cola. Las pruebas de punta a punta de la web tardaron 7 min 46 s en GitHub (antes 14,5). **Medido en Render con sesión** (NachoTest, pocos datos, medianas): alertas sin leer 0,77 s (14 pedidos, de 0,55 a 1,02; antes 0,9) y dashboard 1,37 s (6 pedidos, de 1,28 a 1,56; antes 1,6). La mejora es chica: lo que queda es sobre todo la distancia entre el servidor (Virginia) y la base (São Paulo). Los demás pedidos tardaron de 0,7 a 1,3 s, y la lista de insumos 1,6 s en su única muestra. Recorridas las seis pantallas del menú, sin errores a la vista. Si el lector fallara, la imagen anterior quedó como `scandalo-ocr:lector-anterior`.
- **Issues de GitHub (revisados el 2026-12-28, solo hay en `scandalo-web`):** el **28** (logo en modo oscuro) y el **23** (compartir un negocio) se cerraron con el PR 29. Queda abierto el **22**: los borradores de Términos y Privacidad están en `docs/legales/` y falta que el equipo los apruebe; hay que nombrar a Brevo por el resumen diario, las invitaciones y los pedidos.
- **Accesos del equipo (2026-12-22):** los seis integrantes son administradores de los cuatro repositorios. Supabase: invitados los otros cinco con el rol Developer; cada uno tiene que aceptar el correo. **Render y Vercel no admiten miembros en el plan gratuito.** No hace falta entrar para publicar el backend: Render publica solo lo que se une a `main`. En la web, Vercel puede rechazar el despliegue si el último commit de `main` es de un compañero (`TEAM_ACCESS_REQUIRED`): por ahora el merge lo hace el usuario.
- **Página pública:** faltan los datos de contacto y las redes, que tiene que dar el equipo.
- **Resumen diario comprobado (2026-12-28):** el usuario confirmó que el correo enviado desde Render le llegó al teléfono y que su botón abre. El arroz de NachoTest volvió a $ 1.850 y su alerta se cerró sola.
- **Carga a mano probada en la web publicada (ID-4, 2026-12-28):** factura inventada 0007-00009001 en NachoTest, con dos ítems, uno en mililitros. Avisó el total que no coincidía, mostró antes de confirmar los precios nuevos y actualizó precio, historial, stock, gasto del mes y proveedor. Confirmar tardó 3,9 s en Render. Después se anuló: precios y gasto volvieron a lo anterior; el stock de harina y aceite quedó en 0 en lugar de «Sin registrar», y la factura sigue en la lista como «Anulado».
- **Cambios de diseño de PrisD (`scandalo-web` PR 34, 35, 37, 39, 40 y 41), revisados el 2026-12-30:** solo tocan la vista; ya estaban unidos y publicados. Se corrigieron cuatro detalles en la rama `detalles-visuales`: indicadores que dejaban huecos, contraste del verde, letra de menos de 12 px y botones de menos de 44 px en tablet. **Para avisarle a PrisD:** los merge a `main` los aprueba el usuario, y los commits van sin coautoría de una IA (los suyos nombran a Copilot).
- **Próximo paso:** medir la lectura con el lote real cuando estén los 50 comprobantes y el saldo de DeepSeek (`docs/LOTE-DE-COMPROBANTES.md`). El programa ya está en `main`. Mientras la web pida el acceso de desarrolladores, los invitados a un negocio tienen que estar en la lista de desarrolladores. Que nadie toque «Anular la suscripción» del correo: la agrega Brevo. **Pendiente sin fecha:** registrar `scandalo.com.ar` para enviar desde `avisos@scandalo.com.ar` y mostrar el logo como foto del remitente.
- **Para retomar en local:** la base `scandalo-pg-local` es persistente desde el 2026-12-22 (volumen `scandalo-pg-datos`, sin `--rm`; comprobado que los datos siguen después de detenerla). Abrir Docker Desktop y: 1) `docker start scandalo-pg-local`; 2) backend, desde `scandalo-backend`, con `DB_URL=jdbc:postgresql://localhost:55432/scandalo DB_USUARIO=postgres DB_CONTRASENA=local SUPABASE_URL=https://lwvkzkhgwtlrpqdwgtlt.supabase.co SUPABASE_CLAVE_PUBLICA=<clave publicable> WEB_URL=http://localhost:4200 ./mvnw spring-boot:run`; 3) web, desde `scandalo-web`, con `npx ng serve --port 4200`. Al terminar, `docker stop scandalo-pg-local`; no borrar el volumen. Si hay que crearla de nuevo: `docker run -d --name scandalo-pg-local -e POSTGRES_PASSWORD=local -e POSTGRES_DB=scandalo -p 55432:5432 -v scandalo-pg-datos:/var/lib/postgresql/data postgres:17-alpine`.
- **Bloqueos:** ninguno en el código. Lo que falta depende del usuario y del equipo (tabla de abajo).

## Pendientes para cerrar la versión 1

| Qué | Quién |
|---|---|
| Lote de 50 comprobantes reales (`docs/LOTE-DE-COMPROBANTES.md`) | Equipo |
| Saldo en DeepSeek y su clave en `.env.secretos` | Usuario |
| Medir la lectura con el lote y corregir lo que falle (RNF-02, RNF-03) | IA |
| Antes de abrir a clientes: textos legales definitivos (`docs/legales/`, issue `scandalo-web` 22), revisados por un abogado. Para la versión de prueba ya hay unos propios (`scandalo-web` PR 33) | Equipo |
| Publicar los textos legales definitivos, pedir la aceptación de nuevo y guardar la versión aceptada (cambia una tabla: lleva propuesta) | IA, con aprobación |
| Datos de contacto y redes de la página pública | Equipo |
| Probar en un teléfono físico | Usuario |
| Borrar en OpenRouter la clave que se pegó en el chat el 2026-12-22 (es de Julian; el lector ya no la usa) | Julian |
| Activar el 2FA de Vercel antes del 2027-01-20 | Usuario |

## Lector de comprobantes

- Corre en la PC del usuario con Docker (`scandalo-ocr-lector-1`) y lee la **base publicada** (`scandalo-dev`) desde el 2026-12-22. Queda prendido para que el equipo use la web; vuelve a arrancar solo cuando se abre Docker Desktop. A mano: `docker compose up -d` y `docker compose down` en `scandalo-ocr`.
- Con la PC apagada, los comprobantes quedan «En proceso» y se leen después. La carga a mano no lo necesita.
- **No sirve para probar en local:** una carga en la base local no la lee nadie. Las pruebas del lector usan su propia base en contenedor (`uv run pytest`). Para una prueba manual en local se arranca otro proceso con variables propias, sin tocar `.env.secretos`.
- Desde el 2026-12-30 usa una clave propia de OpenRouter, en la cuenta del usuario: tope de USD 1, vence el 2027-06-28. Si la lectura falla con error de autorización después de esa fecha, es eso.
- Usa un modelo gratuito de OpenRouter: solo comprobantes ficticios. Se equivoca más (en la prueba leyó 45 L en lugar de 30 L), pero marcó el ítem como dudoso.
- En Render, `scandalo-ocr` publica la imagen sin docTR y sin variables: responde `/estado` y no toma tareas.
- Para repetir la instalación en otro proyecto: `scandalo-backend/docs/rol-ocr.sql` antes de publicar el backend; el usuario del pooler es `scandalo_ocr.<ref del proyecto>`.

## Agentes trabajando

Cada agente se anota antes de empezar y borra su fila al terminar (`AGENTS.md`, sección 9). Las notas incluyen el número de migración reservado y la configuración de servicios en la nube.

| Agente (modelo) | Cambio de OpenSpec | Repositorios | Rama o worktree | Desde | Notas |
|---|---|---|---|---|---|

## Consultas al usuario

| Fecha | Consulta | Opciones (recomendada primero) | Respuesta |
|---|---|---|---|
| 2026-12-30 | **Inicio: título y orden de los indicadores.** Los cambios de diseño pusieron el título «Inicio» y el food cost primero. El Manual (secciones 4 y 5) dice «Dashboard» y empieza por el costo promedio por plato. | 1) Dejar el diseño nuevo y que el equipo actualice el Manual (recomendada). 2) Volver al Manual. | Pendiente. |
| 2026-12-23 | **`armar-y-enviar-pedidos`: pedido de WhatsApp que no se mandó, respuesta del proveedor, insumo sin stock deseado, borradores y tope de correos.** | 1) «No lo mandé» vuelve el pedido a Borrador; la respuesta va al correo de quien lo envió; se sugiere hasta el mínimo; el borrador se cambia y se elimina, el enviado no; hasta 20 pedidos por correo por día y negocio (recomendada). 2) Queda Enviado sin vuelta atrás; «No respondas a este mensaje»; cantidad vacía; los borradores no se eliminan; sin tope. | Aprobada la 1 (2026-12-23). |
| 2026-12-23 | **`recibir-pedidos`: a qué pedido corresponde el comprobante, entregas incompletas, anulación y pedidos que no llegan.** | 1) Se pregunta en la revisión, con sugerencia; el primer comprobante completa el pedido y muestra lo que faltó; anular lo devuelve a Enviado; a los 30 días deja de avisar (recomendada). 2) Se vincula solo; sigue abierto hasta que llegue todo; queda Recibido; se ofrece siempre. | Aprobada la 1 (2026-12-23). |
| 2026-12-23 | **`dashboard`: gráfico de insumos, período, promedio de platos y recomendaciones del Encargado.** | 1) Aumento promedio en porcentaje; el período cambia solo el gráfico; todos los platos pesan igual; el Encargado ve solo los aumentos de insumos (recomendada). 2) Precio de un insumo elegido; el período cambia también los indicadores; pesar por ventas; el Encargado ve todas. | Aprobada la 1 (2026-12-23). |
| 2026-12-23 | **`reportes`: períodos, qué cuenta como compra, variación por proveedor y reportes al volver al básico.** El Manual (11.3) dice que los reportes «quedan solo para consulta» y RD-2 y RD-3 los reservan al plan avanzado. | 1) Cuatro períodos fijos; solo facturas confirmadas; todos los insumos pesan igual; en el básico la pestaña queda bloqueada y los datos se conservan (recomendada). 2) Fechas a elección; sumar remitos; pesar por gasto; seguir viendo los reportes hasta el cambio de plan. | Aprobada la 1 (2026-12-23). |
| 2026-12-28 | **`exportar-excel`: qué trae la planilla y desde dónde se descarga.** RD-4 solo pide «descargar los reportes en Excel»; Figma 13 muestra un recuadro con un período fijo por reporte. | 1) Hojas «Resumen» y «Detalle»; recuadro de Figma más un botón en «Reportes» con el período elegido (recomendada). 2) Solo la tabla de la pantalla; solo el recuadro. | Aprobada la 1 (2026-12-28). |
| 2026-12-23 | **`ventas-del-dia`: dónde se carga, total del día, días anteriores, insumos sin registrar y platos sin receta.** | 1) Botón en Menú; se anota el total del día y se puede corregir (la migración V17 permite 0 en `VENTAS.cantidad`, que hoy exige más de cero); hasta 7 días atrás; los insumos sin registrar no se descuentan; un plato sin receta se anota con aviso (recomendada). 2) Botón en Insumos, sumar cada carga sin corregir ni cambiar la base, solo hoy, descontar igual o no dejar anotar. | Opción 1 en los cinco puntos (2026-12-23). |
| 2026-12-23 | **`ajustes-y-mermas`: dónde se registra, motivos, merma mayor que el stock y errores.** | 1) Menú de cada insumo, de a uno; motivo de lista en la merma y opcional en el recuento; avisar y permitir el negativo; corregir con un recuento (recomendada). 2) Pantalla para varios insumos, motivo siempre obligatorio, impedir el negativo o poder anular la merma. | Opción 1 en los cuatro puntos (2026-12-23). |
| 2026-12-23 | **`stock`: con cuánto arranca, factura y remito de la misma compra, negativo, plan básico y Cocinero.** | 1) «Sin registrar» hasta cargar el stock actual o comprar; preguntar si la mercadería ya entró; permitir negativo; en básico, solo consulta; el Cocinero ve cantidades (recomendada). 2) Arrancar en 0 y sumar siempre los dos comprobantes. | Opción 1 en los cinco puntos (2026-12-23). |
| 2026-12-23 | **`configurar-negocio`: personas al pasar al básico, pago, moneda, eliminación y descarga.** | 1) Al pasar al básico queda solo quien hizo el cambio; el plan cambia sin controlar el pago; la moneda no convierte montos; eliminar es definitivo; antes se puede bajar un ZIP con planillas (recomendada). 2) Accesos en pausa, o descarga recién en la iteración 7. | Opción 1 en los cinco puntos (2026-12-23). |
| 2026-12-23 | **`usuarios-del-negocio`: límite, correo invitado, segundo Dueño, corte del acceso y correos de verificación.** | 1) Las pendientes cuentan en los 5; solo acepta el correo invitado; se puede nombrar otro Dueño; quitar el acceso vale en el momento; correos de verificación por Brevo (recomendada). 2) Lo mismo, con los correos de verificación para después: solo aceptan quienes entren con Google o ya tengan cuenta. |  Opción 1 (2026-12-23) |
| 2026-12-23 | **`resumen-diario`: quién despierta al backend a las 08:00.** | 1) Una tarea programada en Supabase que llama a `/estado`, gratis y sin otra cuenta (recomendada). 2) Un servicio externo. 3) Nadie: sale con la primera visita del día. | Opción 1 (2026-12-23). |
| 2026-12-23 | **`resumen-diario`: contenido, columna y remitente.** | 1) Un correo por persona, sin precios, solo si hay críticas nuevas; columna `USUARIOS.resumen_enviado_at`; sin dominio propio por ahora (recomendada). 2) Comprar un dominio para que no cambie el remitente. | Opción 1 (2026-12-23). |
| 2026-12-23 | **`configurar-alertas`: mínimo del umbral, efecto hacia atrás e interruptores de stock y resumen.** | 1) Mínimo 1%; el cambio vale de ahí en adelante; stock y resumen aparecen cuando existan (recomendada). 2) Permitir 0%, cerrar las alertas al desactivar o mostrar los dos interruptores bloqueados. | Opción 1 (2026-12-23). |
| 2026-12-22 | **`importar-carta`: platos que ya existen.** | 1) Marcarlos «Ya lo tenés», sin importarlos ni cambiarles el precio (recomendada). 2) Actualizarles el precio. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`importar-carta`: categoría y platos con varios precios.** | 1) La IA sugiere la categoría y cada precio es un plato (recomendada). 2) Todo en «Otros» y un solo precio por plato. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`importar-carta`: quién, cuántos archivos y qué se guarda.** | 1) Solo el Dueño, un archivo por vez, y se borra al confirmar o descartar; sin precio también se importa (recomendada). 2) Varias fotos juntas o conservar el archivo. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`consultar-recetas`: qué platos ve el Cocinero.** | 1) Solo los activos; los que no tienen receta, con «Sin receta» (recomendada). 2) Todos, también los inactivos. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`consultar-recetas`: merma en la receta del Cocinero.** | 1) Mostrar también la cantidad limpia (recomendada). 2) Solo la cantidad que se toma. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`consultar-recetas`: orden de los insumos.** | 1) Alfabético, para no revelar cuál cuesta más (recomendada). 2) Por peso en el costo, como el escandallo. | Opción 1 (2026-12-22). |
| 2026-12-22 | **Los cambios de un compañero no se publican solos en Vercel** (bloquea por el autor del último commit). | 1) Sus PR a `main` los une el usuario (recomendada; hay que comprobar que alcance). 2) Invitar al compañero al equipo de Vercel: puede pedir un plan pago. | Pendiente. |
| 2026-12-22 | **`recalcular-platos`: si falla el recálculo de los platos.** | 1) Todo o nada: tampoco cambia el precio (recomendada). 2) El precio cambia y los platos se recalculan después. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`recalcular-platos`: qué compara la variación de 30 días del costo de un plato.** | 1) El costo de hoy con el de hace 30 días, por cualquier motivo, como en Insumos (recomendada). 2) Solo los cambios por precio, sin los de la receta. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`recalcular-platos`: aviso en «Revisar» y «Anular».** | 1) Cuántos platos y hasta 5 nombres (recomendada). 2) La frase de Figma, sin nombres. | Opción 1 (2026-12-22). |
| 2026-12-22 | **`fijar-precio-de-carta`: fecha «Actualizado» del precio de carta.** Figma la muestra y no hay columna para guardarla. | 1) Agregar `PLATOS.precio_carta_at` con una migración (recomendada). 2) No mostrar la fecha. | 2026-12-22: opción 1. |
| 2026-12-22 | **`fijar-precio-de-carta`: color del margen.** Figma pinta en verde un 64,8% con objetivo 65%; CP-09.4 lo considera en riesgo. | 1) Los cortes de las alertas: verde si llega al objetivo, naranja hasta 10 puntos menos, rojo más abajo (recomendada). 2) Una tolerancia en verde, a definir. | 2026-12-22: opción 1. |
| 2026-12-22 | **`fijar-precio-de-carta`: precio menor que el costo.** La especificación no dice si se admite. | 1) Se acepta, con el margen negativo en rojo (recomendada). 2) Se rechaza. | 2026-12-22: opción 1. |
| 2026-12-22 | **`armar-escandallo`: margen objetivo de un plato que crea el Encargado.** CU-21 se lo pide, pero la tabla 6.1 solo deja que lo fije el Dueño, y la columna es obligatoria. | 1) Nace con 65% y lo ajusta el Dueño (recomendada). 2) El Encargado lo elige al crear y después solo lo cambia el Dueño. | 2026-12-22: opción 1. |
| 2026-12-22 | **`armar-escandallo`: insumo sin precio en una receta.** | 1) «Costo incompleto», sin precio sugerido (recomendada). 2) Sumar solo los que tienen precio y avisar. | 2026-12-22: opción 1. |
| 2026-12-22 | **`armar-escandallo`: eliminar un plato con historial de costos.** Todo plato guardado con costo lo tiene. | 1) Se elimina con su historial, salvo que tenga ventas (recomendada). 2) Solo se puede marcar inactivo. | 2026-12-22: opción 1. |
| 2026-12-22 | **Cuenta de DeepSeek** para que la IA interprete los comprobantes (cambio 2). Cargar saldo es un pago: Costos estima USD 0,69 por mes con 10 locales. | 1) El usuario crea la cuenta y carga el mínimo ahora que el cambio 2 está construido con el doble de prueba (recomendada). 2) Seguir con el cambio 3 y crearla después. **Por ahora se usa un modelo gratuito de OpenRouter (2026-12-22)**; DeepSeek hace falta para comprobantes reales. | |
| 2026-12-22 | **En el celular no hay cómo llegar a Insumos ni a Proveedores:** el Manual (sección 4) fija la barra inferior en Inicio, Facturas, Menú y Alertas. Hoy solo se entra escribiendo la dirección. | 1) Sumar los accesos en el selector de arriba, sin tocar la barra (recomendada). 2) Agregar «Más» a la barra. 3) Dejarlo solo para computadora. | 2026-12-22: opción 1, hecha en `gestionar-proveedores`. |
| 2026-12-21 | Nota (sin decisión pendiente): los correos de verificación salen con la plantilla en inglés de Supabase. Resuelto el 2026-12-23: están en español. | — | — |
| 2026-12-21 | **Correos de verificación y recuperación:** Arquitectura pide Brevo como SMTP de Supabase. El correo que trae Supabase solo entrega a las direcciones del equipo del proyecto y 2 por hora. | 1) El usuario crea la cuenta gratuita de Brevo; la IA genera la clave SMTP y configura Supabase (recomendada). 2) Seguir con el correo de Supabase hasta el cambio 5 y configurar Brevo después. | Opción 1, hecha el 2026-12-23: la clave SMTP «supabase-auth» de Brevo está en Supabase (`docs/SERVICIOS.md`). |
| 2026-12-21 | **Supuesto I-09 no se cumple:** docTR no entra en la instancia gratuita de Render (512 MB, 0,1 CPU); muere por memoria con la primera foto, también achicada a 1000 px y también con OnnxTR (mismos modelos en ONNX Runtime). Con 2 GB y 1 CPU anda bien (O-02 y R-03 OK). No hace falta hasta la iteración 3. | 1) En desarrollo, el OCR corre en la computadora de un integrante con Docker y el servicio de Render queda como esqueleto; es la salida que prevé I-09 y no suma costo (recomendada). 2) Pasar `scandalo-ocr` a Render Standard (2 GB) durante el desarrollo: sube el CAPEX. 3) Aparte: usar OnnxTR en lugar de docTR con PyTorch (mismos modelos; pico de 1 GB en vez de 1,5 GB, carga en 1,5 s y imagen más chica), lo que cambia una decisión del stack. | 2026-12-21: opción 1. En desarrollo el OCR corre en la PC con Docker; OnnxTR no se adopta. |
| 2026-12-21 | Render Free no muestra la memoria del servicio (pide plan pago). El backend arrancó en 67 s y no se cayó con 512 MB, pero falta el número de RAM. | 1) Medirla con un endpoint de Actuator o un log de la JVM en la iteración 1 (recomendada). 2) Aceptar «no se cayó» como evidencia. | 2026-12-21: opción 1. Se mide en la iteración 1. |

## Supuestos técnicos

El equipo aprobó los 54 sin cambios (2026-12-15). Anotar acá los que no se cumplan al medirlos y avisar al usuario.

| Supuesto | Qué se midió | Qué se propone |
|---|---|---|
| I-09 | docTR muere por memoria en 512 MB y 0,1 CPU (prueba-tecnica-ocr, 2026-12-21). | Respondido: en desarrollo el OCR corre en la PC con Docker. |

## Plan de la iteración en curso

Se completa en el paso «Planificar» de `docs/METODOLOGIA.md`. El detalle de cada cambio (requisitos, escenarios y tareas) está en `openspec/changes/`; acá no se repite.

**Iteración 8: Cierre.** Aprobada el 2026-12-28. Issues revisados ese día: queda abierto solo el 22 (textos legales, los redacta el equipo).

| Orden | Trabajo | RNF / CP | Depende de | Estado |
|---|---|---|---|---|
| 1 | CI de la web: repartir Playwright en dos trabajos paralelos (tardó 14,5 min y se corta a los 15). Sin OpenSpec | RNF-08 | — | Publicado |
| 2 | `controles-en-un-viaje`: los controles de cada solicitud en una sola consulta | RNF-01, CP-12 | — | Publicado |
| 3 | Casos de prueba: los 53 tienen su prueba (`docs/CASOS-DE-PRUEBA.md`); faltaba CP-05.3 en el backend. Colección de Postman con un token por rol, que corre en cada cambio. El recorrido completo con web, backend y base reales se hace junto con el trabajo 5 | CP-01 a CP-12, RNF-05 | — | Publicado |
| 4 | Medición en local con muchos datos: pantallas, recálculo de 200 platos y 200 locales a la vez. En Render solo se registra: los tiempos de los planes gratuitos no cuentan (`METODOLOGIA.md`, sección 5) | RNF-01, RNF-10 | 2 | Publicado (resultados abajo) |
| 5 | Revisión de cada pantalla contra el Manual y Figma, en computadora y a 360 px, y corrección de defectos. Lo que cambie el comportamiento lleva su propuesta | RNF-07, RNF-08 | — | Publicado (resultados abajo) |
| 6 | Dependencias: PR de Dependabot y PyTorch (`scandalo-ocr` 6), de a uno y con todas las pruebas | RNF-09 | — | Publicado (resultados abajo) |
| 7 | Lectura: programa que compara lo leído con lo correcto y mide el tiempo; después, el lote real | RNF-02, RNF-03, CP-04 | Lote P-04 y cuenta de DeepSeek con saldo | Programa publicado, `scandalo-ocr` 10 (resultados abajo); falta el lote real |

**Revisión de pantallas (trabajo 5, 2026-12-28).** Cada pantalla contra el Manual y Figma con web, backend y base reales y un negocio inventado, en computadora y a 360 px, en claro y en oscuro. Ninguna se desplaza de costado. El recorrido completo cierra: confirmar una factura con aumento cambió el precio del insumo, el costo y el margen del plato, la alerta, el pedido (quedó «Recibido» con lo que faltó), el stock, las ventas del día y los reportes. Defectos corregidos, cada uno con su prueba:

- En el celular el negocio activo se leía «Don…»: ahora entra en dos renglones y se distinguen «Donato Resto» y «Donato Delivery».
- En el celular, Proveedores partía el nombre y el CUIT: la última compra pasó a su propio renglón.
- En el celular, en «Ventas del día», asomaba la lista debajo de «Guardar».
- En Insumos, la etiqueta «Frutas y verduras» se cortaba en dos pedazos.
- El detalle de una factura decía «5 unidad»: ahora «5 unidades».

No se probaron en este recorrido el envío de correos ni la lectura de una foto (ya comprobados en las iteraciones 3, 5 y 6). Queda el teléfono físico.

**Medición de la lectura (trabajo 7, 2026-12-28).** El programa funciona; esto **no** es la medición de RNF-02 ni de RNF-03, que piden 50 comprobantes reales y DeepSeek. Prueba con 6 comprobantes y 3 cartas inventados, en 2 GB y 1 CPU, con el modelo gratuito:

| Qué | Resultado |
|---|---|
| Campos correctos | 87,2% (157 de 180) |
| Encabezado (tipo, proveedor, CUIT, número, fecha, impuestos y total) | 100% (36 de 36) |
| Descripción de los renglones | 55,5%: le saca «x 25 kg» al nombre o arrastra errores del OCR («X 51» por «x 5 l») |
| Cantidad | 86,1%: en 4 de 6 leyó 45 L de aceite en lugar de 30 L |
| Errores marcados para revisar | 7 de 23 |
| Listos en menos de 60 s | 5 de 6; el otro tardó 80 s porque la IA no contestó y hubo que reintentar |
| Cartas rechazadas como comprobante | 3 de 3 |

- Con la IA simulada, el lector solo tarda unos 9 s por archivo, con los 3 de espera de la cola.
- Para mirar con DeepSeek: los errores de cantidad de un remito no quedan marcados, porque no tiene importes para comprobar la cuenta.

**Dependencias (trabajo 6, 2026-12-28).** Cada cambio se probó por separado, con todas las pruebas del repositorio:

| Repositorio | Cambio | PR que reemplaza |
|---|---|---|
| `scandalo-backend` | Maven 3.10.3 y su lanzador 3.4.0; JaCoCo 0.8.16; acciones `checkout` 7, `setup-java` 6 y `upload-artifact` 7 | 2, 3, 4, 5, 6 y 16 |
| `scandalo-web` | `typescript-eslint` 8.77.0, que cierra las dos alertas de `minimatch` (`npm audit`: 0); acciones `checkout` 7 y `setup-node` 7 | 2, 3, 4 y 6 |
| `scandalo-ocr` | PyTorch 2.13.0 y torchvision 0.28.0, que cierran la alerta crítica y la alta; acciones `checkout` 7 y `setup-uv` 7; esquema de prueba con la V17 | 2, 3 y 6 |

- **Queda afuera TypeScript 7** (`scandalo-web` 5): Angular 22.3 pide TypeScript `>=6.0 <6.1` y el CI de ese PR falla. Dependabot no lo vuelve a proponer; se cambia junto con Angular.
- **PyTorch:** con docTR, 1 CPU y 2 GB, el texto leído de las 9 muestras ficticias es idéntico al de la versión anterior; 5,6 a 6,9 s por archivo (antes 5,1 a 7,2 s) y pico de 1,6 GB.
- **Al publicar:** se reconstruyó el lector de la PC, se cerraron los PR reemplazados y el despliegue de la web funcionó con las acciones nuevas.
- Sigue abierta la alerta media de Pillow: todavía no tiene arreglo publicado.

**Medición con muchos datos (2026-12-28, `scandalo-backend/medicion`).** En la PC, con el servidor de producción documentado (0,5 CPU y 512 MB), 120 ms de demora hasta la base y 200 locales inventados con un año de datos (1,2 millones de renglones de factura). Es una simulación: falta repetirla en los planes pagos antes de abrir a clientes.

| Qué | Antes | Ahora | Límite |
|---|---|---|---|
| Cada pantalla, local de 200 insumos y 200 platos | 0,6 a 1,6 s | 0,6 a 1,6 s (la más lenta, el dashboard) | 2 s |
| Cambiar 200 precios y recalcular 200 platos | 57,1 s | 2,7 s | 5 s |
| Confirmar una factura de 20 ítems | 12,8 s | 2,9 s (5,3 s hasta el backend PR 19) | sin límite propio |
| 200 locales a la vez, una pantalla cada 10 s | 1,9% en menos de 2 s (10 conexiones) | 99,5% (30 conexiones) | 95% |

Con 20 conexiones, 8,3%; con 60, 100%. La memoria llegó a 459 MB de 512. Los tiempos son del servidor: no incluyen la red del teléfono ni el dibujo de la pantalla.

- **Antes de abrir a clientes:** en Supabase, subir el «pool size» de 15 a 40; después, en Render, `DB_CONEXIONES=30`. En ese orden: al revés, la base rechaza conexiones. Hoy sigue en 10, que alcanza para el equipo.
- **Confirmar una factura (2026-12-28, backend PR 19):** pasó de 26 a 13 consultas y de 4,9 a 2,9 s en la misma simulación, sin cambiar reglas. Recalcular 200 platos quedó en 1,9 a 2,1 s y 200 locales a la vez, en 99,2%. Publicado y medido en Render (NachoTest, 2 ítems, una vez cada medición): 1,9 s, antes 3,9 s; con el servidor recién reiniciado, 3,4 s. Las facturas inventadas 0007-00009002 y 0007-00009003 quedaron anuladas.
- **Anular un comprobante (2026-12-29, backend PR 20):** en la misma simulación pasó de 3,3 a 2,3 s con 2 ítems y de 3,4 a 2,4 s con 20, sin cambiar reglas: 8 consultas sin platos y 11 con platos. Publicado y medido en la web (NachoTest, 2 ítems, una sola vez, después de actualizar el servidor): 1,8 s, antes cerca de 2,5 s; precios, stock, alertas y total volvieron a lo anterior. La factura inventada 0007-00009004 quedó anulada. `medir.mjs` ahora también mide anular.
- **Número de alertas del menú (2026-12-29, web PR 36):** al anular un comprobante o registrar ventas, el número quedaba viejo hasta cambiar de pantalla; las alertas sí se cerraban. Ahora se actualiza después de confirmar, anular o descartar un comprobante y de registrar ventas. Lo comprueba CP-06.1.
- **Celular simulado (2026-12-28):** las pruebas de Playwright pasaron en Android (360 × 780) y en iPhone 13. En la web publicada se subió una foto inventada como la guarda un teléfono (12 MP, girada, con sombra y perspectiva): se vio derecha y se leyó en 17,9 s. Proveedor, número, fecha, total y cinco de seis ítems, bien; se descartó sin confirmar. No se probó con un teléfono físico: abrir la cámara, el permiso y la subida con datos móviles.
- **Error encontrado en la lectura de fotos (arreglado, scandalo-ocr PR 14, lector de la PC actualizado):** docTR decide palabra por palabra si está cabeza abajo y da vuelta algunas cortas: leyó «24» como «42» (tomate: 16,8 kg en vez de 9,6; quedó marcado como dudoso) y, en el remito ficticio, «6» como «9». Un remito no tiene importes para detectarlo. Desactivar ese paso no sirve: de 43 datos leídos bien pasa de 38 a 23. Ahora las palabras cortas siguen el sentido de las largas: en 11 lecturas de 3 fotos ficticias en distintas posiciones, los datos bien leídos pasaron de 382 a 416 sobre 436, sin números dados vuelta y con el mismo tiempo. Comprobado en la web publicada: el tomate da 9,6 kg, en 17,6 s. Falta medirlo con comprobantes reales (P-04).
- **Fotos difíciles (2026-12-28, scandalo-ocr PR 15, lector de la PC actualizado):** 14 comprobantes ficticios en malas condiciones, con la IA gratuita: 486 de 503 campos bien (96,6%, meta 90%) y todos en menos de 60 s. Se corrigieron tres errores: en hojas inclinadas 1 o 2 grados la cantidad pasaba al producto de abajo; las fotos de costado o al revés salían desordenadas; un importe tapado no quedaba marcado. Siguen sin marcarse 6 de los 17 errores: números de comprobante o CUIT mal leídos en fotos muy borrosas o tickets gastados, unidades escritas a mano y seis centavos en un total. Comprobado en la web publicada (2026-12-29): el remito de costado se leyó en 12,2 s, con el encabezado y los cuatro productos completos, en orden y con sus cantidades pasadas a litros; se descartó. No reemplaza el lote real (P-04).
- **docTR 1.2.0 comparado con el 0.10.0 (2026-12-29, scandalo-ocr PR 16, unido y con el lector de la PC actualizado):** mismas fotos ficticias, 1 CPU y 2 GB. En las 14 difíciles lee 276 de 297 datos (antes 273); en los 9 archivos comunes, 96 de 96 las dos versiones. Tarda igual o menos en cada foto y el pico de memoria baja de 1,73 a 1,27 GB. Con la IA gratuita, sobre las tres fotos que más podían cambiar: 88 de 94 campos, y el ticket gastado pasó a leerse entero. El PR incluye fastapi 0.168.5 y httpx2 2.18.2 y reemplaza a los PR 11, 12 y 13 de Dependabot. El CI no lee fotos con docTR: cada versión nueva hay que medirla así antes de unirla.

**Lo que falta y no depende de la IA:** el lote de 50 comprobantes reales con los datos personales tachados (P-04); saldo en DeepSeek, porque los comprobantes reales no pueden ir al modelo gratuito; aprobar los Términos y la Privacidad (issue 22, borradores en `docs/legales/`); los datos de contacto de la página pública; una prueba en un teléfono físico. Las copias diarias de RNF-04 hay que confirmarlas al pasar la base a un plan pago.

**Publicación:** los trabajos 1 a 6 salen como `v0.8.0` con el OK del usuario. El 7 se mide cuando estén el lote y el saldo, sin frenar esa versión, pero el criterio de aceptación de lectura (Arquitectura 5.4) queda abierto hasta entonces.

## Historial de iteraciones

| Iter. | Inicio | Fin | PR | Versión | Resumen |
|---|---|---|---|---|---|
| 0 | 2026-12-21 | 2026-12-21 | Un PR por repositorio: `Desarrollo`, `scandalo-backend`, `scandalo-ocr` y `scandalo-web`, todos el n.º 1 | `v0.0.0` | Repositorios y CI, 20 tablas con RLS, servicios desplegados en desarrollo, prueba técnica de OCR (I-09 no se cumple: OCR de desarrollo en la PC) |
| 1 | 2026-12-21 | 2026-12-22 | `scandalo-backend` 7, `scandalo-web` 7 y `Desarrollo` 2 | `v0.1.0` | Seguridad y cuentas: registro, ingreso con correo y con Google, negocio, roles, plan y perfil. Después se sumó el acceso de desarrolladores a la versión de prueba |
| 2 | 2026-12-22 | 2026-12-22 | `scandalo-backend` 10, `scandalo-web` 10 y `Desarrollo` 4 | `v0.2.0` | Insumos con costo vigente, historial de precios con variación de 30 días y proveedores con sus insumos |
| 3 | 2026-12-22 | 2026-12-22 | `scandalo-backend` 11, `scandalo-ocr` 4, `scandalo-web` 11 y `Desarrollo` 5 | `v0.3.0` | Facturas y remitos: carga, lectura automática, revisión, carga a mano, detalle, anulación y gasto del mes |
| 4 | 2026-12-22 | 2026-12-22 | `scandalo-backend` 12, `scandalo-ocr` 5, `scandalo-web` 25 y `Desarrollo` 7 | `v0.4.0` | Platos y costeo: escandallo, precio de carta, recálculo, recetas para el Cocinero e importación de la carta |
| 5 | 2026-12-23 | 2026-12-23 | `scandalo-backend` 14, `scandalo-ocr` 7, `scandalo-web` 27 y `Desarrollo` 9 | `v0.5.0` | Alertas y notificaciones: bandeja, configuración, avisos de comprobantes y resumen diario por correo |
| 6 | 2026-12-23 | 2026-12-23 | `scandalo-backend` 15, `scandalo-web` 29, `scandalo-ocr` 8 y `Desarrollo` 10 | `v0.6.0` | Plan avanzado: usuarios e invitaciones, configuración del negocio, stock, mermas y recuentos, ventas del día y pedidos a proveedores con su recepción |
| 7 | 2026-12-23 | 2026-12-28 | `scandalo-backend` 17, `scandalo-web` 30 y `Desarrollo` 11 | `v0.7.0` | Reportes y dashboard: indicadores, evolución de costos, márgenes y precios, compras por proveedor y descarga en Excel |
| 8 | 2026-12-28 | 2026-12-28 | `scandalo-backend` 18, `scandalo-ocr` 9, `scandalo-web` 31 y `Desarrollo` 12 | `v0.8.0` | Cierre, trabajos 1 a 6: consultas en tanda, medición con 200 locales, 53 casos de prueba con su automatización, revisión de pantallas y dependencias |

## Matriz de trazabilidad (42 requisitos funcionales)

| RF | Nombre | Iter. | Estado | Pruebas | PR |
|---|---|---|---|---|---|
| SG-1 | Registro | 1 | Hecho | ConsentimientoIntegracionTest, google.spec, cp-02-google.e2e, ReglaContrasenaTest, ServicioRegistroTest, RegistroControllerTest, registro.spec | |
| SG-2 | Alta del negocio | 1 | Hecho | CuitTest, ServicioNegociosTest, RepositorioNegociosTest, NegociosControllerTest, AislamientoEntreNegociosTest, alta-negocio.spec, cu-04-alta-negocio.e2e | |
| SG-3 | Inicio de sesión | 1 | Hecho | google.spec, cp-02-google.e2e, sin-servicio.e2e, RegistroIntentosTest, ServicioSesionTest, SesionControllerTest, ValidacionTokenTest, cp-01-ingreso.e2e | |
| SG-4 | Recuperación de contraseña | 1 | Hecho | ServicioRecuperacionTest, RecuperacionControllerTest, ClienteAuthSupabaseTest, recuperar.spec, nueva-contrasena.spec, cu-03-recuperar-contrasena.e2e | |
| SG-5 | Selección de negocio | 1 | Hecho | NegocioActivoTest, servicio-negocios.spec, elegir-negocio.spec, marco.spec, cp-01-7-elegir-negocio.e2e | |
| SG-6 | Usuarios del negocio (plan avanzado) | 6 | Hecho | EquipoIntegracionTest (CU-05, CP-11.3, CP-12), CorreoInvitacionTest, usuarios.spec, invitacion.spec, cu-05-usuarios.e2e | El límite de 5 cuenta las invitaciones pendientes |
| SG-7 | Perfil y baja de la cuenta | 1 | Hecho | ServicioPerfilTest, AdministradorCuentasSupabaseTest, PerfilIntegracionTest, ConfiguracionNegocioIntegracionTest, CsvTest, perfil.spec, configuracion.spec, cu-06-perfil.e2e, sg-8-configurar-negocio.e2e | Eliminar y descargar el negocio: se publicó con la iteración 6 |
| SG-8 | Plan del negocio | 1 y 6 | Hecho | NegocioActivoTest, ConfiguracionNegocioIntegracionTest, plan-avanzado.spec, configuracion.spec, sg-8-configurar-negocio.e2e | |
| SG-9 | Cierre de sesión | 1 | Hecho | SesionControllerTest, sesion.spec, cp-01-ingreso.e2e | |
| ID-1 | Carga de comprobante | 3 | Hecho | `ComprobantesIntegracionTest`, `cp-03-cargar-comprobantes.e2e.ts` | |
| ID-2 | Procesamiento automático | 3 | Hecho | `cp-04-lectura.e2e.ts` y pruebas de `scandalo-ocr` | Falta medir RNF-03 con DeepSeek y el lote P-04 |
| ID-3 | Revisión y confirmación | 3 | Hecho | PreciosDeFacturaTest, SugerenciasTest, RevisionIntegracionTest, cuentas.spec, revisar.spec, cp-05-revisar.e2e, StockIntegracionTest, in-4-stock.e2e | La entrada de stock se publicó con la iteración 6 |
| ID-4 | Carga manual | 3 | Hecho (probado en la web publicada el 2026-12-28) | RevisionIntegracionTest, revisar.spec, cu-11-cargar-a-mano.e2e | |
| ID-5 | Listado de comprobantes | 3 | Hecho | ConsultaIntegracionTest, StockIntegracionTest, detalle.spec, cp-06-anular.e2e, in-4-stock.e2e | La reversión de stock se publicó con la iteración 6 |
| PP-1 | Proveedores | 2 | Hecho | TelefonoTest, CuitTest, ProveedoresIntegracionTest, proveedores.spec, marco.spec, cu-13-proveedores.e2e | Crear desde un comprobante: publicado con la iteración 3 |
| PP-2 | Ingredientes por proveedor | 2 | Hecho | ProveedoresIntegracionTest, proveedores.spec, cu-13-proveedores.e2e | Completar sola al confirmar: publicado con la iteración 3 |
| PP-3 | Armado de pedido (plan avanzado) | 6 | Hecho | PedidosIntegracionTest, pedido.spec, proveedores.spec, alertas.spec, cp-10-pedidos.e2e | |
| PP-4 | Envío de pedido (plan avanzado) | 6 | Hecho | PedidosIntegracionTest, CorreoBrevoTest, pedido.spec, cp-10-pedidos.e2e | Correo real recibido |
| PP-5 | Recepción (plan avanzado) | 6 | Hecho | RecepcionIntegracionTest, revisar.spec, pedido.spec, detalle.spec, cu-16-recibir-pedido.e2e | |
| IN-1 | Ingredientes | 2 | Hecho | IngredientesIntegracionTest, DecimalesTest, insumos.spec, numeros.spec, cu-17-insumos.e2e |  |
| IN-2 | Costo unitario vigente | 2 | Hecho | IngredientesIntegracionTest, insumos.spec, cu-17-insumos.e2e | Actualización por factura: publicada con la iteración 3 |
| IN-3 | Historial de precios | 2 | Hecho | VariacionTest, HistorialIntegracionTest, historial.spec, insumos.spec, cu-18-historial.e2e |  |
| IN-4 | Stock (plan avanzado) | 6 | Hecho | StockIntegracionTest, stock-insumo.spec, insumos.spec, revisar.spec, in-4-stock.e2e |  |
| IN-5 | Ventas del día (plan avanzado) | 6 | Hecho | VentasIntegracionTest, EsquemaIntegracionTest, ventas.spec, stock-insumo.spec, cu-19-ventas.e2e | Migración V17 |
| IN-6 | Ajustes y mermas (plan avanzado) | 6 | Hecho | AjustesIntegracionTest, ajuste-stock.spec, stock-insumo.spec, insumos.spec, in-4-stock.e2e | De a un insumo por vez |
| IN-7 | Conversión de unidades | 2 | Hecho | UnidadTest, EscandalloTest (CP-08.5) | La usan los comprobantes (3) y las recetas (4) |
| PC-1 | Platos | 4 | Hecho | PlatosIntegracionTest, menu.spec, escandallo.spec, cu-21-platos.e2e | |
| PC-2 | Escandallo | 4 | Hecho | EscandalloTest, PlatosIntegracionTest, escandallo.spec, cu-21-platos.e2e (CP-07) | |
| PC-3 | Cálculo del costo y del precio | 4 | Hecho | EscandalloTest, MargenTest (CP-08), PlatosIntegracionTest | |
| PC-4 | Recálculo automático | 4 | Hecho | RecalculoIntegracionTest, revisar.spec, detalle.spec, escandallo.spec, cp-05-revisar.e2e, cp-06-anular.e2e, cu-21-platos.e2e | Las alertas de margen son de la iteración 5 |
| PC-5 | Fijación del precio de carta | 4 | Hecho | MargenTest (CP-08.3 y 08.4), PlatosIntegracionTest, `cu-21-platos.e2e.ts` | |
| PC-6 | Importar la carta desde un menú | 4 | Hecho | CartasIntegracionTest, test_cola, test_asistente, test_controles, importar.spec, cu-24-importar-carta.e2e | |
| PC-7 | Consulta de recetas | 4 | Hecho | PlatosIntegracionTest (CP-11.1, CP-11.2), receta.spec, menu.spec, cu-21-platos.e2e | Comprobado con un Cocinero invitado (SG-6) |
| AN-1 | Generación de alertas | 5 y 6 | Hecho | AlertaNuevaTest, AlertasIntegracionTest, RecalculoIntegracionTest, IngredientesIntegracionTest, StockIntegracionTest, test_avisos, test_cola | Las de stock se publicaron con la iteración 6 |
| AN-2 | Bandeja de alertas | 5 | Hecho | AlertasIntegracionTest, alertas.spec, marco.spec, cp-09-alertas.e2e | |
| AN-3 | Resumen por correo | 5 | Hecho | ResumenTest, ResumenIntegracionTest, CorreoBrevoTest | Correo real entregado el 2026-12-23 desde la PC; falta comprobar el primero desde Render |
| AN-4 | Configuración | 5 y 6 | Hecho | AlertasIntegracionTest, StockIntegracionTest, configurar.spec, cp-09-alertas.e2e | El interruptor de stock se publicó con la iteración 6 |
| AN-5 | Alertas por rol | 5 | Hecho | AlertasIntegracionTest, alertas.spec, marco.spec, cp-09-alertas.e2e | |
| RD-1 | Dashboard | 7 | Hecho | EvolucionTest, DashboardIntegracionTest, dashboard.spec, cu-29-dashboard.e2e | |
| RD-2 | Evolución de costos y márgenes (plan avanzado) | 7 | Hecho | PeriodoTest, ReportesIntegracionTest, reportes.spec, cu-30-reportes.e2e | |
| RD-3 | Compras por proveedor (plan avanzado) | 7 | Hecho | ComprasDeProveedorTest, PeriodoTest, ReportesIntegracionTest, reportes.spec, cu-30-reportes.e2e | |
| RD-4 | Exportación (plan avanzado) | 7 | Hecho | ReportesIntegracionTest, reportes-excel.spec, reportes.spec, cu-30-reportes.e2e | |
