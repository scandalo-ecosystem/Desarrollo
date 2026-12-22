# ingesta/carga Specification

## Purpose

Entrada de facturas y remitos: subida de fotos y archivos, y lista de comprobantes con su estado y su archivo original.

## Requirements

### Requirement: ID-1 Carga de comprobantes
El sistema SHALL permitir al Dueño y al Encargado subir facturas y remitos como foto o como archivo JPG, PNG o PDF, de hasta 10 MB cada uno y hasta 10 archivos por carga. El proveedor SHALL ser opcional.

#### Scenario: CP-03.1 Foto de 10 MB
- **WHEN** el Encargado sube una foto JPG de 10 MB como factura
- **THEN** el archivo queda guardado, se crea su tarea de lectura pendiente y el comprobante aparece «En proceso»

#### Scenario: CP-03.2 Archivo de más de 10 MB
- **WHEN** se elige un PDF de 10,1 MB
- **THEN** el sistema muestra «El archivo debe ser JPG, PNG o PDF de hasta 10 MB.» y no crea ninguna tarea

#### Scenario: CP-03.3 Formato no admitido
- **WHEN** se elige un archivo .docx, también si se le cambió la extensión a .pdf
- **THEN** el sistema muestra «El archivo debe ser JPG, PNG o PDF de hasta 10 MB.» y no crea ninguna tarea

#### Scenario: CP-03.4 Diez archivos
- **WHEN** se suben diez archivos válidos
- **THEN** se crean diez comprobantes «En proceso» y diez tareas de lectura

#### Scenario: CP-03.5 Once archivos
- **WHEN** se intentan subir once archivos válidos
- **THEN** el sistema rechaza la carga, muestra «Podés subir hasta 10 archivos por vez.» y no crea ninguna tarea

#### Scenario: Revisar antes de subir
- **WHEN** el usuario elige archivos y todavía no tocó «Subir»
- **THEN** los ve en una lista, puede quitar cualquiera y no se guardó nada

#### Scenario: Proveedor conocido
- **WHEN** el usuario elige un proveedor activo de su negocio antes de subir
- **THEN** los comprobantes quedan con ese proveedor

#### Scenario: Seguir usando la aplicación
- **WHEN** la carga termina
- **THEN** el usuario puede ir a otra sección, y el comprobante sigue «En proceso» hasta que se lea

### Requirement: ID-1 Carga completa o ninguna
El sistema SHALL guardar todos los archivos de una carga o ninguno.

#### Scenario: Sin conexión
- **WHEN** se corta la conexión durante la subida
- **THEN** el sistema muestra «No pudimos subir los archivos. Revisá tu conexión y volvé a intentar.» y los archivos siguen elegidos

#### Scenario: Falla el almacenamiento
- **WHEN** uno de los archivos no se puede guardar
- **THEN** no queda ningún comprobante ni tarea de esa carga, y se borran los archivos que ya se habían guardado

### Requirement: ID-5 Lista de comprobantes
El sistema SHALL listar los comprobantes del negocio, los más nuevos primero, con su tipo y número, proveedor, CUIT, fecha, total, estado (En proceso, Por revisar, Confirmado, Con error, Anulado) y origen (PDF, Imagen o A mano).

#### Scenario: Comprobante sin leer
- **WHEN** el comprobante está «En proceso»
- **THEN** la lista muestra «Factura sin número» o «Remito sin número» con la fecha y hora de carga, y «—» en los datos que faltan

#### Scenario: Pestañas por estado
- **WHEN** el usuario elige «Por revisar»
- **THEN** ve solo los comprobantes en ese estado

#### Scenario: Buscador
- **WHEN** el usuario escribe parte del número o de la razón social del proveedor
- **THEN** ve los que coinciden, sin distinguir mayúsculas ni acentos

#### Scenario: El estado cambia solo
- **WHEN** un comprobante «En proceso» cambia de estado mientras la lista está a la vista
- **THEN** la lista muestra el estado nuevo sin recargar la página

#### Scenario: Sin comprobantes
- **WHEN** el negocio todavía no cargó ninguno
- **THEN** la lista lo dice e invita a subir el primero

### Requirement: ID-5 Archivo original
El sistema SHALL permitir ver el archivo original de un comprobante con un enlace temporal, y el archivo no SHALL ser público.

#### Scenario: Ver original
- **WHEN** el usuario toca «Ver original»
- **THEN** se abre el archivo que subió, con un enlace que vence a los 60 segundos

### Requirement: ID-1 Permisos de la carga
El sistema SHALL verificar el rol y el negocio en cada solicitud. La carga y la lista SHALL estar en los dos planes.

#### Scenario: Cocinero
- **WHEN** un Cocinero pide la lista o intenta subir un archivo
- **THEN** el sistema responde 403 y la sección Facturas no aparece en su menú

#### Scenario: CP-12.1 Comprobante de otro negocio
- **WHEN** un usuario pide el archivo de un comprobante de otro negocio
- **THEN** el sistema responde 404, sin revelar que existe

#### Scenario: Proveedor de otro negocio
- **WHEN** la carga indica un proveedor de otro negocio
- **THEN** el sistema responde 404 y no guarda ningún archivo
