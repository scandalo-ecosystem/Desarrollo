# Propuesta: resumen-diario

## Why

Una alerta crítica solo se ve si alguien entra a Scandalo. AN-3 pide un correo por día con las críticas nuevas. Iteración 5, cambio 4 de 4. Cubre AN-3 y completa el resumen de AN-4 (CU-26, CU-28).

## What Changes

- **Correo diario desde las 08:00** (hora argentina), con las alertas críticas nuevas y un botón a «Reportes y alertas».
- **Quién lo recibe:** Dueño y Encargados. El Encargado, sin las de margen (AN-5).
- **Dos formas de apagarlo:** el Dueño, para todo el negocio, con un interruptor nuevo en «Configurar alertas»; cada persona, el suyo, en «Mi perfil» (ya existe).

**Puntos a confirmar (la especificación no los fija):**
1. **Quién despierta al servidor.** El backend gratuito se duerme a los 15 minutos sin uso. Opciones:
   - **A (recomendada):** una tarea programada en Supabase que lo llama a las 08:00. Es gratis y no suma cuentas ni claves.
   - **B:** un servicio externo de tareas programadas. Suma otra cuenta.
   - **C:** nada: el correo sale cuando alguien abre Scandalo ese día.
2. **Un correo por persona**, aunque tenga varios negocios, separado por negocio. Así lo dice «Mi perfil».
3. **Sin novedades, no hay correo.** Entran las críticas sin resolver desde el resumen anterior.
4. **Una columna nueva,** `resumen_enviado_at` en `USUARIOS`, para no mandar dos veces el mismo día. No figura en el diccionario de datos.
5. **El correo no lleva precios:** solo nombre del negocio, título de cada alerta y el botón. Brevo recibe eso, el nombre y la dirección.
6. **Sin dominio propio por ahora.** Brevo no puede verificar un Gmail y cambia la dirección del remitente por una suya. El correo llega a nombre de «Scandalo», pero puede caer en spam. Se arregla comprando un dominio, que es un gasto y queda para más adelante.

**Queda afuera:** correos de verificación de cuenta por Brevo (consulta abierta; sirve la misma cuenta) y pedidos por correo (iteración 6).

## Capabilities

### New Capabilities
- `alertas/resumen`: correo diario con las alertas críticas nuevas.

### Modified Capabilities
- `alertas/configuracion`: interruptor del resumen para todo el negocio.

## Impact

- **backend:** migración V15, tarea programada y envío por la API web de Brevo, porque Render bloquea SMTP en el plan gratuito.
- **web:** un interruptor en «Configurar alertas».
- **Servicios:** cuenta gratuita de Brevo (300 correos por día) y su clave en Render, que carga el usuario; tarea programada en Supabase.
- **Privacidad:** Legal (4.2) nombra al proveedor de correo solo por los pedidos. El equipo tiene que sumar el resumen a la Política de Privacidad (issue 22 de `scandalo-web`).
- **Al publicar:** los compañeros con cuenta y alertas críticas empiezan a recibir el correo, porque viene activo por defecto (AN-3, AN-4).
