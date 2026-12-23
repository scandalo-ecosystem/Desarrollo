# Propuesta: usuarios-del-negocio

## Why

Hoy un negocio tiene una sola persona: quien lo creó. SG-6 pide que el Dueño sume a su equipo con un rol, y el equipo lo reclamó en el issue 23 de `scandalo-web`. Sin esto, los roles Encargado y Cocinero no se pueden usar. Iteración 6, cambio 1 de 7. Cubre CU-05 y SG-6.

## What Changes

- **Pantalla «Configuración del negocio»**, pestaña «Usuarios» (Figma 15): quiénes trabajan en el negocio, su rol, las invitaciones pendientes y «Qué puede hacer cada rol». Se abre desde «Mi perfil», tocando el negocio.
- **Invitar por correo** como Encargado o Cocinero. Vence a los 7 días; se puede reenviar o cancelar.
- **Aceptar desde el enlace**, ingresando o creando la cuenta con ese correo.
- **Cambiar el rol y quitar el acceso.** Siempre queda al menos un Dueño.
- **Solo el Dueño y solo en el plan avanzado**, hasta 5 personas.

**Puntos a confirmar (la especificación no los fija o se contradice):**
1. **Las invitaciones pendientes ocupan lugar** en el límite de 5, como en Figma («4 de 5» con tres personas y una invitación). Si vencen o se cancelan, lo liberan.
2. **Solo acepta quien entra con el correo invitado.** Si el enlace se reenvía a otra persona, no le sirve.
3. **Se puede nombrar Dueño a alguien que ya está en el negocio**, desde el selector de rol, con una confirmación. SG-6 invita solo como Encargado o Cocinero, pero SG-7 y Figma piden poder asignar otro Dueño. Puede haber más de uno.
4. **Quitar el acceso vale en el momento**, no en el próximo ingreso como dice CU-05: el backend ya controla la membresía en cada solicitud, y es más seguro.
5. **Correos de verificación.** Quien se registra con contraseña necesita el correo de verificación, y el de Supabase solo llega al equipo del proyecto. Opciones:
   - **A (recomendada):** pasar esos correos a Brevo, como pide Arquitectura (2.2). El usuario genera una clave SMTP y la pega en Supabase. Es gratis.
   - **B:** dejarlo para después. Mientras tanto, solo pueden aceptar quienes entren con Google o ya tengan cuenta.

**Queda afuera:** las pestañas «Datos del negocio» y «Plan», y eliminar el negocio (cambio 2); qué pasa con los usuarios si el negocio baja al plan básico (cambio 2).

## Capabilities

### New Capabilities
- `seguridad/usuarios`: personas del negocio, invitaciones, roles y accesos.

### Modified Capabilities
Ninguna.

## Impact

- **backend:** migración V16 (una sola invitación pendiente por correo y negocio), rutas de usuarios e invitaciones, y correo de invitación por Brevo con el diseño del resumen diario.
- **web:** configuración del negocio y pantalla para aceptar.
- **Privacidad:** Brevo recibe el correo de la persona invitada, el nombre del negocio y el de quien invita. Va a la Política de Privacidad (issue 22).
- **Versión publicada:** la puerta «Acceso de desarrolladores» sigue activa. Una persona invitada que no esté en esa lista no puede entrar hasta que se la agregue.
