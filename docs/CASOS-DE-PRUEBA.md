# Casos de prueba y su automatización

Los 53 casos de CP-01 a CP-12 (`docs/especificacion/08-arquitectura.md`, sección 5.2) y las pruebas automáticas que los cubren. Se actualiza cuando cambia una prueba de esta lista. Relevado el 2026-12-28.

- **Java** (`…Test`): `scandalo-backend`. Las de integración usan un PostgreSQL de verdad en un contenedor.
- **Pantallas** (`.spec` y `.e2e`): `scandalo-web`, con Vitest y Playwright. La API se simula.
- **Python** (`test_…`): `scandalo-ocr`. La IA y docTR se simulan.
- **Colección de Postman:** `scandalo-backend/postman`, con un token por rol. Se corre con `node postman/correr.mjs`.

| Caso | Situación | Pruebas |
|---|---|---|
| CP-01.1 | Correo y clave correctos; cuenta verificada con un negocio. | `ServicioSesionTest`, `cp-01-ingreso.e2e` |
| CP-01.2 | Clave incorrecta (primer intento). | `ServicioSesionTest`, `cp-01-ingreso.e2e` |
| CP-01.3 | Cuatro intentos fallidos y después la clave correcta. | `ServicioSesionTest`, `cp-01-ingreso.e2e` |
| CP-01.4 | Quinto intento fallido seguido. | `ServicioSesionTest`, `cp-01-ingreso.e2e` |
| CP-01.5 | Clave correcta 15 minutos después del bloqueo. | `ServicioSesionTest` |
| CP-01.6 | Cuenta sin verificar. | `ServicioSesionTest`, `cp-01-ingreso.e2e` |
| CP-01.7 | Usuario con dos negocios. | `cp-01-7-elegir-negocio.e2e` |
| CP-02.1 | Cuenta de Google nueva; acepta los permisos. | `ConsentimientoIntegracionTest`, `cp-02-google.e2e` |
| CP-02.2 | El usuario no concede los permisos. | `cp-02-google.e2e` |
| CP-02.3 | Falla la conexión durante el ingreso. | `cp-02-google.e2e` |
| CP-03.1 | Una foto JPG de 10 MB. | `ComprobantesIntegracionTest`, colección de Postman |
| CP-03.2 | Un PDF de 10,1 MB. | `ComprobantesIntegracionTest`, `facturas.spec` |
| CP-03.3 | Un archivo .docx. | `ComprobantesIntegracionTest`, colección de Postman |
| CP-03.4 | Diez archivos válidos. | `ComprobantesIntegracionTest`, `cp-03-cargar-comprobantes.e2e` |
| CP-03.5 | Once archivos válidos. | `ComprobantesIntegracionTest`, `cp-03-cargar-comprobantes.e2e` |
| CP-04.1 | Factura en PDF con texto. | `test_extractores`, `test_cola` |
| CP-04.2 | Foto de una factura tomada con el celular. | `test_extractores` |
| CP-04.3 | Foto de una carta de restaurante subida como comprobante. | `test_cola`, `ComprobantesIntegracionTest` |
| CP-04.4 | Servicio de IA no disponible. | `test_cola`, `RevisionIntegracionTest`, `cu-11-cargar-a-mano.e2e` |
| CP-05.1 | Factura MM-002154 de Mayorista Central ($32.150): harina, aceite, arroz y sal, cada ítem vinculado. | `RevisionIntegracionTest`, `StockIntegracionTest`, `RecalculoIntegracionTest`, `cp-05-revisar.e2e` |
| CP-05.2 | Otra factura MM-002154 del mismo proveedor. | `RevisionIntegracionTest`, `revisar.spec` |
| CP-05.3 | Total del comprobante distinto de la suma de los ítems. | `RevisionIntegracionTest`, `cp-05-revisar.e2e` |
| CP-05.4 | Un ítem sin vincular a ningún ingrediente. | `RevisionIntegracionTest`, `cp-05-revisar.e2e` |
| CP-06.1 | Anular la factura confirmada en CP-05.1. | `ConsultaIntegracionTest`, `StockIntegracionTest`, `cp-06-anular.e2e` |
| CP-07.1 | Margen objetivo 0% y 95%. | `PlatosIntegracionTest` |
| CP-07.2 | Margen objetivo −1% y 95,01%. | `PlatosIntegracionTest`, `cu-21-platos.e2e` |
| CP-07.3 | Merma 0% y 99%. | `PlatosIntegracionTest` |
| CP-07.4 | Merma 100%. | `PlatosIntegracionTest`, `cu-21-platos.e2e` |
| CP-07.5 | Cantidad bruta 0 y 0,001. | `PlatosIntegracionTest` |
| CP-07.6 | Rendimiento 0 porciones. | `PlatosIntegracionTest` |
| CP-08.1 | Milanesa napolitana: nueve ingredientes, rendimiento 1. | `EscandalloTest`, `PlatosIntegracionTest` |
| CP-08.2 | Margen objetivo 65%. | `EscandalloTest` |
| CP-08.3 | Precio de carta $12.500. | `MargenTest`, `PlatosIntegracionTest` |
| CP-08.4 | Precio de carta $13.500. | `MargenTest`, `PlatosIntegracionTest` |
| CP-08.5 | 200 g de carne en la receta; el ingrediente está en kg a $8.400. | `EscandalloTest`, colección de Postman |
| CP-08.6 | 0,250 kg de papas con 20% de merma. | `EscandalloTest` |
| CP-09.1 | El costo de un ingrediente sube 4,99% (umbral 5%). | `AlertaNuevaTest` |
| CP-09.2 | Sube 5,00%. | `AlertaNuevaTest` |
| CP-09.3 | Sube 15,00%. | `AlertaNuevaTest` |
| CP-09.4 | Margen real 64,9% con objetivo 65%. | `AlertaNuevaTest` |
| CP-09.5 | Margen real 55,0% (10 puntos por debajo). | `AlertaNuevaTest` |
| CP-09.6 | Margen real 54,9%. | `AlertaNuevaTest` |
| CP-10.1 | Mozzarella con stock actual 4 kg, mínimo 10 kg y deseado 16 kg; último precio $6.330. | `PedidosIntegracionTest`, `pedido.spec` |
| CP-10.2 | Enviar por WhatsApp. | `PedidosIntegracionTest`, `cp-10-pedidos.e2e` |
| CP-10.3 | Proveedor sin teléfono. | `PedidosIntegracionTest`, `pedido.spec` |
| CP-10.4 | Falla el envío por correo. | `PedidosIntegracionTest`, `cp-10-pedidos.e2e` |
| CP-11.1 | El Cocinero abre la receta de un plato. | `PlatosIntegracionTest`, `cu-21-platos.e2e` |
| CP-11.2 | El Cocinero pide el plato directamente a la API. | `PlatosIntegracionTest`, colección de Postman |
| CP-11.3 | Un negocio en plan básico entra a Proveedores para armar un pedido. | `PedidosIntegracionTest`, `cp-10-pedidos.e2e`, colección de Postman |
| CP-11.4 | Se genera una alerta de margen. | `AlertasIntegracionTest`, `cp-09-alertas.e2e` |
| CP-12.1 | Un usuario del negocio A pide un comprobante del negocio B por su identificador. | `AislamientoEntreNegociosTest`, `RevisionIntegracionTest`, colección de Postman |
| CP-12.2 | Un usuario indica como negocio activo uno al que no pertenece. | `ControlesIntegracionTest`, `AislamientoEntreNegociosTest`, colección de Postman |
| CP-12.3 | Consulta directa a una tabla con la clave pública de Supabase. | `EsquemaIntegracionTest` |

## Lo que estas pruebas no alcanzan a comprobar

- **CP-04.1 y CP-04.2:** el tiempo (menos de 60 segundos) y la precisión con comprobantes reales. Se miden con el lote P-04.
- **CP-02:** la ventana de Google, que se prueba a mano.
- **CP-10.2:** que WhatsApp abra en un teléfono físico.
