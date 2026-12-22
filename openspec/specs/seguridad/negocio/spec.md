# seguridad/negocio Specification

## Purpose

TBD - created by archiving change alta-del-negocio. Update Purpose after archive.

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
