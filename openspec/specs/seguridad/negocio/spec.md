# seguridad/negocio Specification

## Purpose

Crear el negocio con su Dueño, elegir y cambiar el negocio con el que se trabaja, y garantizar que cada solicitud opere solo sobre un negocio del usuario, con el rol y el plan que tiene en él.

## Requirements

### Requirement: Alta del negocio (SG-2)
En el primer ingreso, el sistema SHALL pedir los datos del negocio: nombre (obligatorio, hasta 120 caracteres), rubro (restaurante, bar, cafetería, rotisería, food truck, viandas u otro), CUIT (opcional, validado con su dígito verificador), moneda (pesos argentinos por defecto) y plan (básico o avanzado). Quien lo crea SHALL quedar con el rol Dueño, en la misma transacción que crea el negocio.

#### Scenario: Alta con los datos completos
- **WHEN** un usuario sin negocios envía nombre «Donato Resto», rubro Restaurante, CUIT 30-71234567-1, moneda ARS y plan Avanzado
- **THEN** el sistema crea el negocio, registra al usuario como DUENO y lo lleva al Dashboard de «Donato Resto»

#### Scenario: CUIT opcional
- **WHEN** el usuario deja el CUIT vacío
- **THEN** el negocio se crea sin CUIT

#### Scenario: CUIT con dígito verificador incorrecto
- **WHEN** el usuario envía el CUIT 30-71234567-9 (el ejemplo de Figma, cuyo dígito correcto es 1)
- **THEN** el sistema responde 400 con «El CUIT no es válido. Revisá los 11 números.» y no crea el negocio

#### Scenario: Nombre vacío
- **WHEN** el usuario envía el formulario sin nombre
- **THEN** la web muestra «Escribí el nombre del negocio.» y el backend rechaza la solicitud con 400 si llega

#### Scenario: Primer ingreso sin negocios
- **WHEN** un usuario sin negocios ingresa
- **THEN** la web lo lleva a «Contanos de tu negocio» y no le deja abrir otras pantallas hasta crear uno

### Requirement: Negocios del usuario
El sistema SHALL devolver en `GET /me/negocios` los negocios a los que pertenece el usuario autenticado, con su rol y el plan de cada uno, y ninguno más.

#### Scenario: Lista con rol y plan
- **WHEN** el Dueño de «Donato Resto» pide sus negocios
- **THEN** recibe «Donato Resto» con rol DUENO y su plan, y no recibe negocios de otros usuarios

### Requirement: Negocio activo y aislamiento entre negocios (RNF-05)
Toda solicitud que opere sobre datos de un negocio SHALL indicar el negocio activo, y el sistema SHALL validarlo contra la membresía del usuario autenticado antes de operar. El rol y el plan que usan los servicios SHALL salir de esa membresía, nunca de un dato enviado por la web sin validar.

#### Scenario: CP-12.1 Recurso de otro negocio
- **WHEN** un usuario del negocio A pide `GET /negocios/{id}` con el identificador del negocio B
- **THEN** el sistema responde 404, igual que si el negocio no existiera

#### Scenario: CP-12.2 Negocio activo ajeno
- **WHEN** un usuario indica en `X-Negocio-Id` un negocio al que no pertenece
- **THEN** el sistema responde 403

#### Scenario: Sin negocio activo
- **WHEN** una solicitud que necesita negocio activo llega sin `X-Negocio-Id` o con un valor que no es un identificador
- **THEN** el sistema responde 400

### Requirement: Menú lateral
Con un negocio activo, la web SHALL mostrar el menú lateral: logo, negocios del usuario con el activo marcado, la sección «Administración» con Insumos, Proveedores, Menú, Facturas y Reportes y alertas, y al pie el nombre del usuario, su rol en el negocio activo y el botón para cerrar sesión (SG-9). En pantallas angostas SHALL pasar a una barra inferior con Inicio, Facturas, Menú y Alertas.

#### Scenario: Menú del Dueño
- **WHEN** el Dueño de «Donato Resto» abre el Dashboard
- **THEN** ve «Donato Resto» marcado en el menú, su nombre y «Dueño» al pie

#### Scenario: Celular
- **WHEN** la pantalla mide 360 píxeles de ancho
- **THEN** el menú lateral no se muestra y aparece la barra inferior con Inicio, Facturas, Menú y Alertas

### Requirement: Selección de negocio (SG-5)
Si el usuario pertenece a más de un negocio, el sistema SHALL mostrar al ingresar la lista para elegir con cuál trabajar, y SHALL permitir cambiarlo después desde el menú lateral o, en el celular, desde el selector de la barra superior. Todas las operaciones posteriores SHALL filtrarse por el negocio elegido y por el rol que el usuario tiene en él.

#### Scenario: CP-01.7 Usuario con dos negocios
- **WHEN** un usuario que pertenece a «Donato Resto» y «Donato Delivery» ingresa con su correo y contraseña
- **THEN** ve «Elegí el negocio» con los dos negocios, su rol y su plan, y al elegir «Donato Delivery» llega al Dashboard de «Donato Delivery»

#### Scenario: Un solo negocio
- **WHEN** un usuario con un solo negocio ingresa
- **THEN** llega directo al Dashboard de ese negocio, sin la lista

#### Scenario: Cambiar desde el menú
- **WHEN** el usuario trabaja en «Donato Resto» y toca «Donato Delivery» en el menú lateral
- **THEN** el menú marca «Donato Delivery», el rol del pie es el que tiene en ese negocio y el Dashboard muestra «Resumen financiero de Donato Delivery»

#### Scenario: Recargar la página
- **WHEN** el usuario trabaja en «Donato Delivery» y recarga la página
- **THEN** sigue en «Donato Delivery», sin ver la lista para elegir

### Requirement: Agregar otro negocio
Un usuario con negocios SHALL poder crear otro desde «Agregar negocio», con el mismo formulario y las mismas validaciones del alta (SG-2); queda como su Dueño y pasa a trabajar en él.

#### Scenario: Segundo local
- **WHEN** el Dueño de «Donato Resto» toca «Agregar negocio» y crea «Donato Delivery»
- **THEN** llega al Dashboard de «Donato Delivery» y el menú lista los dos negocios

### Requirement: Plan del negocio (SG-8)
El sistema SHALL habilitar las funciones del plan avanzado solo para negocios con ese plan. En un negocio con plan básico, la web SHALL mostrarlas bloqueadas con la etiqueta «Plan avanzado» y el aviso «Esta función es del plan avanzado. El Dueño puede cambiar el plan del negocio.», y la API SHALL responder 403 con el mismo texto.

#### Scenario: Función avanzada en plan básico
- **WHEN** un servicio exige el plan avanzado y el negocio activo tiene plan básico
- **THEN** el sistema responde 403 con «Esta función es del plan avanzado. El Dueño puede cambiar el plan del negocio.»

#### Scenario: Función avanzada en plan avanzado
- **WHEN** un servicio exige el plan avanzado y el negocio activo tiene plan avanzado
- **THEN** la operación sigue

#### Scenario: Aviso en la web
- **WHEN** una pantalla de un negocio con plan básico muestra una función del plan avanzado
- **THEN** se ve bloqueada, con la etiqueta «Plan avanzado» y el aviso del plan

### Requirement: Permisos por rol
El sistema SHALL verificar en el backend, en cada operación, el rol que el usuario tiene en el negocio activo, con el orden Dueño ⊃ Encargado ⊃ Cocinero. Un rol insuficiente SHALL recibir 403 con «Tu rol no permite hacer esto.».

#### Scenario: Rol suficiente
- **WHEN** una operación pide al menos Encargado y el usuario es Dueño o Encargado
- **THEN** la operación sigue

#### Scenario: Rol insuficiente
- **WHEN** una operación pide al menos Encargado y el usuario es Cocinero
- **THEN** el sistema responde 403 con «Tu rol no permite hacer esto.»

### Requirement: Salida del alta de negocio (SG-2)
El sistema SHALL mostrar el formulario de alta centrado, sin el panel de presentación, y con una forma de salir sin crear el negocio.

#### Scenario: Primer negocio
- **WHEN** quien todavía no tiene negocios toca «Cerrar sesión»
- **THEN** vuelve al ingreso

#### Scenario: Otro negocio
- **WHEN** quien ya tiene un negocio toca «Volver»
- **THEN** vuelve a la pantalla anterior o, si no hay, al Dashboard

### Requirement: AN-2 Aviso de alertas sin leer en el menú
La web SHALL indicar en el menú lateral y en el celular cuántas alertas sin leer hay en el negocio activo, y SHALL ocultar esa sección al Cocinero.

#### Scenario: Con alertas sin leer
- **WHEN** hay 4 alertas sin leer
- **THEN** «Reportes y alertas» muestra un 4, y en el celular lo muestran «Alertas» y la campana de arriba

#### Scenario: Todas leídas
- **WHEN** no quedan alertas sin leer
- **THEN** no se ve ningún número

#### Scenario: Cambio de negocio
- **WHEN** se elige otro negocio
- **THEN** el número es el de ese negocio

#### Scenario: Cocinero
- **WHEN** ingresa un Cocinero
- **THEN** no ve la sección de alertas ni la campana

### Requirement: Datos del negocio (SG-2)
El Dueño SHALL poder cambiar el nombre, el rubro, el CUIT y la moneda del negocio, con las validaciones del alta. Cambiar la moneda SHALL pedir una confirmación que avise que los montos no se convierten.

#### Scenario: Cambio de nombre
- **WHEN** el Dueño cambia «Donato Resto» por «Donato Centro» y guarda
- **THEN** el menú y la configuración muestran «Donato Centro»

#### Scenario: CUIT con dígito verificador incorrecto
- **WHEN** guarda el CUIT 30-71234567-9
- **THEN** ve «El CUIT no es válido. Revisá los 11 números.» y no se guarda nada

#### Scenario: Cambio de moneda
- **WHEN** pasa de pesos a dólares y confirma
- **THEN** los montos conservan su número y se muestran en dólares

#### Scenario: Encargado
- **WHEN** un Encargado intenta cambiar los datos por la API
- **THEN** recibe 403 con «Tu rol no permite hacer esto.»

#### Scenario: Otro negocio (CP-12)
- **WHEN** el Dueño del negocio A intenta cambiar, descargar o eliminar el negocio B
- **THEN** recibe 404

### Requirement: Cambio de plan (SG-8)
El Dueño SHALL ver el plan vigente, su precio y lo que incluye, y SHALL poder cambiarlo con una confirmación. El cambio SHALL valer desde la solicitud siguiente. Al pasar al básico, el negocio SHALL quedar con un solo usuario, quien hizo el cambio, y SHALL conservar todos los datos.

#### Scenario: Pasar al avanzado
- **WHEN** el Dueño de un negocio con plan básico elige el avanzado y confirma
- **THEN** «Usuarios» deja de estar bloqueada

#### Scenario: Pasar al básico con otras personas
- **WHEN** el negocio tiene a Laura Gómez y una invitación pendiente, y el Dueño elige el básico
- **THEN** la confirmación nombra a Laura y la invitación; al aceptar, Laura pierde el acceso, la invitación se cancela y lo que cargó Laura se conserva

#### Scenario: Cambiaron las personas mientras confirmaba
- **WHEN** alguien aceptó una invitación después de que se mostró la confirmación
- **THEN** el plan no cambia y se muestra la lista actualizada

#### Scenario: CP-11.3 Función avanzada después del cambio
- **WHEN** el negocio ya pasó al básico y se pide una función del plan avanzado
- **THEN** aparece bloqueada con el aviso del plan y la API responde 403

### Requirement: Descargar la información del negocio (SG-7)
El Dueño SHALL poder descargar, antes de eliminar el negocio, sus insumos con el historial de precios, proveedores, platos con sus recetas y comprobantes con sus renglones, en planillas que abre Excel.

#### Scenario: Descarga
- **WHEN** el Dueño toca «Descargar la información»
- **THEN** recibe un ZIP con las planillas, solo con datos de ese negocio

#### Scenario: Texto que parece una fórmula
- **WHEN** un insumo se llama «=1+1»
- **THEN** la planilla lo muestra como texto

### Requirement: Eliminar el negocio (SG-7)
El Dueño SHALL poder eliminar el negocio escribiendo su nombre para confirmar. El sistema SHALL borrar todos sus datos y archivos, sin posibilidad de recuperarlos, y SHALL conservar las cuentas de las personas y sus otros negocios. Si una parte falla, SHALL NOT quedar eliminado a medias en la base.

#### Scenario: Eliminación confirmada
- **WHEN** el Dueño de «Donato Resto» y «Donato Delivery» escribe «Donato Delivery» y confirma
- **THEN** ese negocio desaparece con sus datos y archivos, y sigue trabajando en «Donato Resto»

#### Scenario: Nombre distinto
- **WHEN** escribe otro nombre
- **THEN** el botón queda deshabilitado y la API rechaza la solicitud con 400

#### Scenario: Era su único negocio
- **WHEN** elimina el único negocio que tenía
- **THEN** llega a «Contanos de tu negocio» y, desde «Mi perfil», ya puede eliminar su cuenta

#### Scenario: Falla el borrado de archivos
- **WHEN** Storage no responde
- **THEN** el negocio y sus datos siguen, y se pide intentar de nuevo en unos minutos

#### Scenario: Comprobante en lectura
- **WHEN** se elimina el negocio mientras el lector procesa uno de sus comprobantes
- **THEN** el resultado se descarta y el lector sigue con la tarea siguiente
