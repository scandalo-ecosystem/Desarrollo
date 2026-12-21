# Diseño: esquema-inicial

Columnas, tipos y restricciones: `docs/especificacion/07b-esquema-de-datos.md`. Criterios: Diseño 4.1 y 4.7. Acá va lo que la especificación no define.

## Obligatoriedad (NOT NULL)

Regla general: obligatorias las claves, las claves foráneas a la cabecera (`negocio_id`, `plato_id`, `pedido_id`, `comprobante_id` de los renglones), los nombres, las enumeraciones, los booleanos (con valor por defecto) y las fechas de registro. Opcionales las que la especificación dice opcionales o «nulas hasta…». Casos que salen de los requisitos:

| Columna | Decisión | Fuente |
|---|---|---|
| NEGOCIOS.cuit_rut | Opcional | SG-2 |
| NEGOCIOS.tipo_rubro, moneda_defecto, plan | Obligatorias; moneda `ARS` por defecto | SG-2 |
| USUARIOS.foto_url | Opcional (solo con Google) | SG-1.2 |
| USUARIOS.consentimiento_at | Obligatoria | SG-1 (aceptación expresa) |
| PROVEEDORES.cuit | Obligatoria | PP-1 (solo rubro y observaciones son opcionales) |
| PROVEEDORES.telefono_whatsapp, email_pedidos | Opcionales | PP-4.1 (proveedor sin teléfono o sin correo) |
| INGREDIENTES.stock_minimo, stock_deseado_optimo | Opcionales | IN-4 y Manual 7.1 (solo plan avanzado) |
| INGREDIENTES.costo_unitario_actual, stock_actual | Obligatorias, 0 por defecto, no negativas | IN-1, IN-4 |
| PLATOS.costo_base_calculado, precio_venta_sugerido | Obligatorias, 0 por defecto (las calcula el sistema) | PC-3 |
| COMPROBANTES.proveedor_id, numero_comprobante, fecha_emision, monto_total | Opcionales mientras se lee; obligatorias si el estado es CONFIRMADO (CHECK) | ID-1.2, ID-3 |
| COMPROBANTES.ruta_archivo, tarea_ocr_id | Opcionales | ID-4 (carga manual sin archivo) |
| ALERTAS.usuario_id | Opcional | 07b (nulo = todos los roles habilitados) |
| PEDIDOS_PROVEEDOR.canal_envio | Opcional; obligatorio si el estado no es BORRADOR (CHECK) | 07b |
| MOVIMIENTOS_STOCK | Exactamente un origen: comprobante, venta o motivo (CHECK) | 07b («un origen») |

## Otras decisiones

- **Claves:** `uuid` con `gen_random_uuid()`, salvo USUARIOS.id, que viene de Supabase Auth.
- **Esquema:** las tablas se crean calificadas con `public.`; Flyway guarda su historial en el esquema `flyway`.
- **Rol del backend:** `scandalo_backend NOLOGIN BYPASSRLS`, con permisos de lectura y escritura en las tablas de `public`. En Supabase, el usuario le da ingreso y contraseña desde el editor SQL (`docs/SERVICIOS.md`).
- **INVITACIONES.vence_at:** 7 días por defecto. **TAREAS_OCR.intentos:** entre 0 y 3.
- **Reglas que quedan en los servicios:** al menos un Dueño por negocio, hasta 5 usuarios por local, unidad convertible a la del ingrediente y renglones que suman el total.

## Riesgos

- **`BYPASSRLS` en Supabase:** si el rol de administración del proyecto no puede crear roles con ese atributo, se detiene el despliegue y se consulta. Se comprueba en `despliegue-desarrollo`.
