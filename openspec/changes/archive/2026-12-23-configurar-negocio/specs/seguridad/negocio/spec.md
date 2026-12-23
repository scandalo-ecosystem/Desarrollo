## ADDED Requirements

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
