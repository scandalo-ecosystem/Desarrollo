# Propuesta: alta-del-negocio

## Why

Con la cuenta y la sesión listas, falta el espacio de trabajo: todo en Scandalo pertenece a un negocio, y cada solicitud tiene que llegar con un negocio activo que el backend valide contra la membresía del usuario. Este cambio crea el negocio en el primer ingreso y arma la estructura de la web (menú lateral y negocio activo) que usan todas las iteraciones siguientes. Iteración 1 (Seguridad y cuentas). Cubre CU-04, SG-2 y los casos CP-12.1 y CP-12.2.

## What Changes

- Pantalla **Contanos de tu negocio** (`/alta-negocio`) según la Figura 2 del Manual y la pantalla 02 de Figma: «Paso 2 de 2 · Datos del negocio», nombre (obligatorio), rubro en botones (Restaurante, Bar, Cafetería, Rotisería, Food truck, Viandas, Otro), CUIT opcional con «Se valida con el dígito verificador.», moneda (Pesos argentinos por defecto), plan Básico o Avanzado con lo que incluye cada uno, «Crear negocio» y la nota «Quien crea el negocio queda como su Dueño. El pago de la suscripción se gestiona fuera de la aplicación.»
- `POST /negocios`: valida los datos, crea el negocio y la membresía con rol **DUENO** en una sola transacción (SG-2).
- `GET /me/negocios`: negocios del usuario con su rol y su plan (Arquitectura, tabla de la API).
- **Negocio activo:** la web lo manda en la cabecera `X-Negocio-Id`; el backend lo valida contra `USUARIO_NEGOCIOS` y lo pone a disposición de los servicios junto con el rol y el plan. Negocio ajeno como activo → **403** (CP-12.2). `GET /negocios/{id}` de un negocio ajeno → **404**, sin revelar que existe (CP-12.1).
- **Estructura de la web:** marco con el menú lateral de la Figura 4 (logo, negocios del usuario con el activo marcado, «Administración» con las secciones y, al pie, nombre, rol y el botón para cerrar sesión). En el celular, barra inferior con Inicio, Facturas, Menú y Alertas (Manual, sección 4).
- Después de ingresar: sin negocios → `/alta-negocio`; con negocios → el Dashboard del primero. `/inicio` provisoria desaparece.

**Aprobados por el usuario el 2026-12-21 (la especificación no los fija):**
1. **Mensajes de error:** nombre vacío «Escribí el nombre del negocio.»; CUIT inválido «El CUIT no es válido. Revisá los 11 números.»; nombre de más de 120 caracteres «El nombre puede tener hasta 120 caracteres.»
2. **Monedas para elegir:** Pesos argentinos (ARS) y Dólares estadounidenses (USD). La columna admite cualquier código de 3 letras; si se suma otra moneda después, no hace falta migración.
3. **Secciones que todavía no existen** (Insumos, Proveedores, Menú, Facturas, Reportes y alertas): aparecen en el menú como en Figma y abren una página con «Esta sección todavía no está disponible.», que cada iteración reemplaza. Alternativa: mostrarlas recién cuando se construyan.
4. **Dashboard provisorio:** título «Dashboard», «Resumen financiero de {negocio}» y «Todavía no hay datos para mostrar.» La iteración 7 lo reemplaza.
5. **CUIT de ejemplo:** el de Figma (30-71234567-9) no pasa el dígito verificador (el correcto es 30-71234567-1). El campo queda vacío, con el ejemplo válido como texto de ayuda dentro del campo.
6. **Rol al pie del menú:** «Dueño», «Encargado» o «Cocinero». Figma dice «Administrador», que no es un rol de Scandalo.

**Queda afuera:** cambiar de negocio desde el menú y la elección al ingresar (cambio 4, SG-5), bloqueo de funciones por plan (cambio 4, SG-8), configuración del negocio y usuarios (iteración 6), dashboard real (iteración 7), CP-12.3 (acceso con la clave pública, se prueba contra Supabase al desplegar).

## Capabilities

### New Capabilities
- `seguridad/negocio`: alta del negocio, negocios del usuario y negocio activo con aislamiento entre negocios.

### Modified Capabilities
- `seguridad/sesion`: después de ingresar, la persona va al alta del negocio o al Dashboard en lugar de `/inicio`.

## Impact

- **backend:** `sg` (dominio `Cuit`, `Rubro`, `Moneda`; servicio, repositorio y controlador de negocios), `comun/negocio` (resolución y validación del negocio activo). Sin migración: `NEGOCIOS` y `USUARIO_NEGOCIOS` existen desde V1.
- **web:** pantalla de alta, servicio de negocios, cabecera `X-Negocio-Id` en el interceptor, marco con menú lateral y barra inferior, Dashboard provisorio, guardas de ruta.
- **Pruebas:** JUnit (dígito verificador, servicio, aislamiento con PostgreSQL en contenedor), Vitest y Playwright del alta.
