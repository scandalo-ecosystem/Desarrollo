# Propuesta: ingreso-con-google

## Why

La especificación pide poder registrarse e ingresar con una cuenta de Google (SG-1, SG-3), y las pantallas de Figma muestran «Continuar con Google» en el registro y en el ingreso. Es el último cambio de la iteración 1 (Seguridad y cuentas). Cubre CU-01 S-2 y E-3, CU-02 S-1, SG-1.2, SG-1.4 y la prueba CP-02.

## What Changes

- **«Continuar con Google»** en `/registro` y en `/ingresar`, con el separador «o con tu correo» y la nota «Si te registrás con Google, Scandalo toma solo tu nombre, tu correo y tu foto de perfil.» (Figma 01 y 03).
- **Vuelta de Google** en `/ingreso-google`: termina el ingreso y sigue el mismo camino que con correo (alta, dashboard o elegir negocio).
- **Aceptación de los documentos legales** en el primer ingreso con Google (CP-02.1), antes del alta del negocio.
- **Error o permiso denegado:** “No pudimos ingresar con Google. Intentá nuevamente.” (SG-1.4).
- **Foto de perfil** en «Mi perfil» y en el menú; sin foto, las iniciales.
- **Corrección:** si falta la fila del usuario y no consta la aceptación, el backend deja de anotar la fecha del día como consentimiento y la pide.

**Aprobados por el usuario el 2026-12-22 (la especificación no los fija):**
1. **La aceptación se pide después de volver de Google**, siempre en una pantalla propia, aunque la persona haya tildado la casilla en el registro. Así también queda cubierto quien entra por primera vez desde «Ingresá a tu cuenta». Textos: «Un paso más», «Vas a usar Scandalo con {correo}.», la misma casilla del registro y los botones «Continuar» y «Cancelar».
2. **Si toca «Cancelar»**, la cuenta recién creada se borra de Supabase y vuelve al ingreso: no se guardan datos de quien no aceptó. Si cierra la ventana sin elegir, la cuenta queda en Supabase sin aceptar y se le vuelve a pedir la próxima vez.
3. **Mismo correo con las dos formas:** quien ya tiene cuenta con correo e ingresa con Google entra a **la misma cuenta**, con sus negocios, y conserva su contraseña. Se suma la foto si no tenía; el nombre no cambia.
4. **«Mi perfil» de quien solo usa Google:** la etiqueta dice «Ingresa con Google» y la sección Contraseña muestra «Ingresás con Google, así que tu cuenta de Scandalo no tiene contraseña.» en lugar del formulario. Con las dos formas: «Ingresa con Google o con correo y contraseña».
5. **Google Cloud:** proyecto `scandalo-dev`, sin costo y en modo de prueba. Solo pueden entrar los correos que se carguen como usuarios de prueba. Abrirlo a cualquier persona es un paso previo a la puesta en producción.

**Queda afuera:** cambiar la foto desde Scandalo, vincular o desvincular Google desde el perfil, y agregar una contraseña a una cuenta de Google.

## Capabilities

### New Capabilities
- Ninguna.

### Modified Capabilities
- `seguridad/registro`: registro con Google y aceptación de los documentos.
- `seguridad/sesion`: ingreso con Google.
- `seguridad/perfil`: foto y forma de ingreso.

## Impact

- **backend:** `sg` (usuario, consentimiento y perfil). Sin migración: `USUARIOS.foto_url` y `consentimiento_at` ya existen.
- **web:** registro, ingreso, dos pantallas nuevas, perfil y menú. La URL y la clave publicable de Supabase, que son públicas, pasan a `environment`.
- **Servicios:** proyecto y cliente OAuth en Google Cloud, proveedor Google y direcciones de regreso en Supabase. El secreto de Google lo pega el usuario.
