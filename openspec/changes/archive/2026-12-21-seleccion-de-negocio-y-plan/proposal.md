# Propuesta: seleccion-de-negocio-y-plan

## Why

Una misma cuenta puede trabajar en varios negocios, con un rol en cada uno (supuesto D-08: «un dueño con dos locales usa una sola cuenta»). Falta elegir con cuál trabajar al ingresar y cambiar después, y falta el mecanismo que habilita o bloquea las funciones del plan avanzado y las de cada rol, que usan todas las iteraciones siguientes. Iteración 1 (Seguridad y cuentas). Cubre SG-5, SG-8, CU-02 (pasos 3 y 4, S-2) y CP-01.7.

## What Changes

- **Elegir el negocio al ingresar (SG-5, CU-02 S-2, CP-01.7):** con más de un negocio, después de ingresar aparece la lista para elegir; con uno solo, se abre su Dashboard como hasta ahora.
- **Cambiar de negocio:** desde el menú lateral, tocando otro negocio de la lista, y en el celular desde el selector de la barra superior (Manual 3.5). Al cambiar, se vuelve al Dashboard del negocio elegido y todo lo que se ve es de ese negocio.
- **Agregar otro negocio:** «Agregar negocio» al pie de la lista de negocios abre el mismo formulario del alta. Hoy una cuenta no tiene forma de sumar un segundo local.
- **Plan y rol en el backend (SG-8, SG-5):** `NegocioActivo` suma `exigirPlanAvanzado()` y `exigirRol(rol mínimo)`, con Dueño ⊃ Encargado ⊃ Cocinero. Los servicios de las iteraciones siguientes los llaman antes de operar y responden 403 (CP-11.3).
- **Plan en la web (SG-8):** componente reutilizable con la etiqueta «Plan avanzado» y el aviso de función bloqueada para un negocio con plan básico (Manual 2.2). Lo usan las pantallas de pedidos, stock y reportes; acá se construye y se prueba.

**Aprobados por el usuario el 2026-12-21 (la especificación no los fija):**
1. **Pantalla para elegir:** título «Elegí el negocio» y «Trabajás en más de un negocio. Elegí con cuál empezar; después podés cambiar desde el menú.», con cada negocio, tu rol y su plan.
2. **Agregar negocio:** el enlace «Agregar negocio» en el menú y en la pantalla para elegir; el formulario es el del alta sin «Paso 2 de 2», con el título «Agregá un negocio». Alternativa: no sumarlo y que un segundo negocio llegue solo por invitación (iteración 6).
3. **Aviso del plan:** «Esta función es del plan avanzado. El Dueño puede cambiar el plan del negocio.» (Manual 12: «Función del plan avanzado»). La API responde 403 con el mismo texto.
4. **Aviso de rol:** «Tu rol no permite hacer esto.» La API responde 403. La web oculta lo que el rol no permite, así que este texto se ve solo si alguien llama a la API directamente.
5. **Al recargar la página** se mantiene el negocio con el que se estaba trabajando; la lista para elegir aparece solo al ingresar.

**Queda afuera:** ver y cambiar el plan en la configuración del negocio, y el paso a solo consulta de los datos de stock, pedidos y reportes al bajar de plan (iteración 6, Manual 11); funciones concretas que se bloquean (pedidos, stock y reportes, en sus iteraciones).

## Capabilities

### New Capabilities
- Ninguna.

### Modified Capabilities
- `seguridad/negocio`: elección y cambio de negocio, agregar otro negocio, control de plan y de rol.

## Impact

- **backend:** `comun/negocio/NegocioActivo` (plan y rol con sus mensajes); `comun/dominio/Rol` con el orden de alcance. Sin endpoints ni migraciones nuevas.
- **web:** pantalla `/elegir-negocio`, cambio de negocio en el menú y en el selector del celular, «Agregar negocio», destino después de ingresar, componente de plan avanzado.
- **Pruebas:** JUnit del control de plan y rol, Vitest y Playwright de CP-01.7 y del cambio de negocio.
