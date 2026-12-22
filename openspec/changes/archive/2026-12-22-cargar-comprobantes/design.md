# Diseño: cargar-comprobantes

## Context

`COMPROBANTES` y `TAREAS_OCR` existen desde V2 (07b). El bucket privado `comprobantes` admite JPG, PNG y PDF de hasta 10 MB. API en Arquitectura 3.2; cola en Diseño 2.3.

## Goals / Non-Goals

**Goals:** guardar cada archivo una sola vez, dentro de su negocio, y dejar su tarea lista para el servicio OCR.
**Non-Goals:** despertar al servicio OCR y leer el archivo (cambio 2).

## Decisions

- **Camino del archivo:** web → backend → Storage. El navegador no recibe permisos sobre el bucket. El backend no carga el archivo en memoria: lo deja en disco temporal y lo transmite, para entrar en 512 MB.
- **Ruta:** `{negocio_id}/{uuid}.{extensión}`. No se guarda el nombre original, que puede tener datos personales.
- **Tipo de archivo:** se decide por los primeros bytes y no por el nombre ni por lo que declara el navegador. 10 MB son 10 × 1024 × 1024 bytes, igual que el bucket.
- **Orden:** 1) validar todo; 2) subir los archivos; 3) crear tareas y comprobantes en una transacción. Si falla 2 o 3, se borran los archivos ya subidos. Si también falla ese borrado, se registra la ruta en el log.
- **Datos iniciales:** el comprobante nace con `estado = EN_PROCESO`, `origen = OCR`, el tipo y el proveedor elegidos y la misma `ruta_archivo` que su tarea. PDF o imagen sale de la extensión.
- **Ver original:** el backend comprueba el negocio y devuelve un enlace firmado de Storage que vence a los 60 segundos.
- **API:** `POST /comprobantes` (multipart: `archivos`, `tipo`, `proveedorId`; 202 con los identificadores), `GET /comprobantes?buscar=&estado=&pagina=` (de a 8, los más nuevos primero) y `GET /comprobantes/{id}/archivo`. `GET /proveedores/activos` completa el desplegable de proveedores. Todas exigen Encargado.
- **Aviso de avance:** la web muestra el porcentaje subido (Angular con `withXhr`: con `fetch` no se puede medir) y vuelve a pedir la lista cada 5 segundos mientras haya alguno «En proceso» y la pestaña esté a la vista.
- **Cámara:** `<input type="file" accept="image/*" capture="environment">` en el celular; sin permisos ni bibliotecas. «Elegir archivo» pide solo JPG, PNG y PDF, con lo que el iPhone convierte sus fotos a JPG.
- **Comprobante sin leer:** la lista muestra «Factura sin número» y la fecha y hora de carga.

## Risks / Trade-offs

- [Subir 10 fotos con mala señal puede fallar entero] → Se ve el avance y los archivos siguen elegidos para reintentar. Lo habitual es una foto por vez.
- [Sin la clave secreta el backend no puede guardar archivos] → Responde con el aviso general y lo registra. La clave ya está prevista en Render y en la PC.
- [En local la base es la de la PC, pero los archivos van al bucket de `scandalo-dev`] → Son archivos de prueba. Las pruebas automáticas no usan Storage real.
