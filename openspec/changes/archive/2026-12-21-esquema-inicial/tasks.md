# Tareas: esquema-inicial

## 1. Pruebas (backend)

- [x] 1.1 Escribir las pruebas de integración del esquema con Testcontainers (fallan): las 20 tablas, RLS activo sin políticas, valores por defecto, CHECK, cascadas, comprobante confirmado repetido, rol del backend y consulta como `anon` sin datos (CP-12.3).

## 2. Migraciones (backend)

- [x] 2.1 Configurar Flyway con el historial en el esquema `flyway`.
- [x] 2.2 V1: identidad, acceso y notificaciones (NEGOCIOS, USUARIOS, USUARIO_NEGOCIOS, INVITACIONES, INTENTOS_INGRESO, ALERTAS).
- [x] 2.3 V2: compras, proveedores y lectura (TAREAS_OCR, PROVEEDORES, INGREDIENTES, PROVEEDORES_INGREDIENTES, COMPROBANTES, COMPROBANTE_ITEMS, HISTORIAL_PRECIOS).
- [x] 2.4 V3: costeo, inventario y pedidos (PLATOS, PLATO_ITEMS, HISTORIAL_COSTOS_PLATO, PEDIDOS_PROVEEDOR, PEDIDO_ITEMS, VENTAS, MOVIMIENTOS_STOCK y la clave de COMPROBANTES.pedido_id).
- [x] 2.5 V4: RLS sin políticas en las 20 tablas y rol `scandalo_backend`.

## 3. Verificación

- [x] 3.1 `./mvnw verify` en verde en local y en el CI.
- [x] 3.2 La aplicación arranca en local con las migraciones aplicadas y `/estado` responde.
- [x] 3.3 `openspec validate esquema-inicial --strict` sin errores y `docs/ESTADO.md` al día.
