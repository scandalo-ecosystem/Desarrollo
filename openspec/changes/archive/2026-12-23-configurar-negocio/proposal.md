# Propuesta: configurar-negocio

## Why

El alta promete que los datos del negocio «los podés cambiar después en la configuración», y todavía no se puede. Tampoco hay forma de cambiar de plan ni de eliminar un negocio, y sin eso el único Dueño no puede dar de baja su cuenta (SG-7). Iteración 6, cambio 2 de 7. Cubre SG-2, SG-7 y SG-8.

## What Changes

En «Configuración del negocio» (Figma 15), solo para el Dueño y en los dos planes:

- **Pestaña «Datos del negocio»:** cambiar nombre, rubro, CUIT y moneda, con las validaciones del alta.
- **Pestaña «Plan»:** ver el plan vigente y pasar de uno a otro.
- **Eliminar el negocio**, al pie de los datos: descarga previa de la información y borrado definitivo.

**Puntos a confirmar (la especificación no los fija):**

1. **Al pasar al básico con más personas en el negocio.** El básico admite un solo usuario.
   - **A (recomendada):** la confirmación nombra a quienes pierden el acceso y, al aceptar, queda solo quien hizo el cambio; las invitaciones pendientes se cancelan. Lo que cargaron se conserva. Si vuelve al avanzado, los invita otra vez.
   - **B:** los accesos quedan en pausa y vuelven solos con el plan avanzado. Es más cómodo, pero suma un estado que hay que controlar en cada solicitud y explicar en cada pantalla.
2. **El cambio de plan vale en el momento y no controla el pago**, que se gestiona fuera de la aplicación (Manual 11.3). Cualquier Dueño puede pasar al avanzado desde la pantalla.
3. **Cambiar la moneda no convierte los montos:** 1.850 pesos pasarían a leerse como 1.850 dólares. Se permite, con una confirmación que lo explica.
4. **Eliminar es inmediato, completo y no se puede deshacer:** borra datos, fotos y comprobantes, y los demás usuarios pierden el acceso. Para confirmar hay que escribir el nombre del negocio.
5. **Descarga antes de eliminar.** Responsabilidad legal (punto «Baja y revocación») pide poder bajar la información antes de que se borre.
   - **A (recomendada):** un archivo ZIP con planillas CSV, que abre Excel: insumos y sus precios, proveedores, platos y recetas, y comprobantes con sus renglones. Sin las fotos.
   - **B:** esperar a los reportes en Excel de la iteración 7. Hasta entonces se eliminaría sin copia.

**Queda afuera:** cobrar la suscripción; los datos de stock, pedidos y reportes en modo consulta para el plan básico, que se resuelven en el cambio que crea cada función.

## Capabilities

### New Capabilities
Ninguna.

### Modified Capabilities
- `seguridad/negocio`: datos editables, cambio de plan, descarga y eliminación.

## Impact

- **backend:** rutas para guardar los datos, cambiar el plan, descargar y eliminar. Sin migraciones.
- **web:** dos pestañas nuevas; `/negocio/usuarios` se conserva.
- **ocr:** sin cambios. Si se elimina un negocio durante una lectura, el lector descarta el resultado; se comprueba con una prueba.
