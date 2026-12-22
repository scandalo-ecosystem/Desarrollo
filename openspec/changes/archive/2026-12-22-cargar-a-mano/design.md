# Diseño: cargar-a-mano

## Context

`ServicioRevision` ya valida, guarda y confirma, y `RevisarPage` ya edita todos los campos. `COMPROBANTES` admite `origen = MANUAL`, sin tarea ni archivo (V2). Columnas en [Esquema de datos](../../../docs/especificacion/07b-esquema-de-datos.md).

## Goals / Non-Goals

**Goals:** una sola pantalla y una sola lógica para comprobantes leídos y cargados a mano.
**Non-Goals:** reintentar la lectura y adjuntar archivos.

## Decisions

- **API:** `GET /comprobantes/nuevo` devuelve la misma forma que una revisión, vacía y con los insumos para elegir. `POST /comprobantes/manuales` crea el borrador y devuelve su `id`. `POST /comprobantes/manuales/confirmar` crea y confirma. El cuerpo es el mismo de la revisión.
- **Una transacción:** crear y confirmar van juntos. Si falla la confirmación, no queda un borrador que el usuario no pidió.
- **Doble envío:** el botón se desactiva mientras guarda. Si se pierde la respuesta de una confirmación y se repite, el control de repetidos la frena (ID-3.1).
- **«Con error»:** `GET`, `PUT` y `confirmar` aceptan ese estado además de «Por revisar». Al guardar, el comprobante pasa a «Por revisar» con `origen = MANUAL`, así RNF-03 mide solo lo que leyó el sistema. La columna «Origen» de la lista sigue mostrando «PDF» o «Imagen», porque el archivo existe. La tarea conserva su error para diagnóstico, pero la lista muestra el motivo solo en estado «Con error».
- **El servicio OCR no lo pisa:** una tarea con error definitivo no vuelve a la cola.
- **Web:** `/facturas/nueva?tipo=REMITO` usa `RevisarPage` sin el panel de imagen y con el título «Cargar factura» o «Cargar remito». Empieza con un ítem vacío. Después del primer borrador, la dirección pasa a `/facturas/:id/revisar`, para que otro guardado no cree un duplicado.
- **Textos:** sin archivo no se habla de «datos leídos» ni de «lectura». «Crear proveedor» está siempre a mano.
- **Descripción del ítem:** es el nombre del insumo elegido. Al elegirlo se propone su unidad. Un renglón en blanco no se guarda ni impide confirmar.

## Risks / Trade-offs

- [El aviso de diferencia aparece en casi todas las facturas A cargadas a mano] → Aclara que puede ser el IVA. Un campo de impuestos obligaría a agregar una columna.
- [Se guarda el borrador, se pierde la respuesta y se repite] → Quedan dos borradores; ninguno cambia precios y se puede descartar uno.
