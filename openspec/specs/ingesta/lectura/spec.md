# ingesta/lectura Specification

## Purpose

Lectura automática de facturas y remitos en segundo plano: del archivo a los datos listos para revisar.

## Requirements

### Requirement: ID-2 Lectura en segundo plano
El sistema SHALL leer cada comprobante cargado sin intervención del usuario: con pdfminer.six si es un PDF con texto y con docTR si es una imagen o un PDF escaneado. SHALL identificar proveedor, CUIT, número, fecha, ítems (descripción, cantidad, unidad y precio unitario) y total, y dejar el comprobante «Por revisar».

#### Scenario: CP-04.1 PDF con texto
- **WHEN** se carga una factura en PDF con texto
- **THEN** se lee con pdfminer.six y queda «Por revisar» en menos de 60 segundos

#### Scenario: CP-04.2 Foto de celular
- **WHEN** se carga la foto de una factura
- **THEN** se lee con docTR y queda «Por revisar»

#### Scenario: PDF escaneado
- **WHEN** el PDF no tiene texto
- **THEN** sus páginas se leen con docTR

#### Scenario: Contenido del envase
- **WHEN** un renglón dice «HARINA 000 X 25 KG», cantidad 1 e importe 24.500
- **THEN** el ítem queda con 25 kg, $ 980 por kg y subtotal $ 24.500

#### Scenario: Proveedor conocido
- **WHEN** el CUIT leído es el de un proveedor activo del negocio y el usuario no eligió ninguno
- **THEN** el comprobante queda con ese proveedor

#### Scenario: Remito sin precios
- **WHEN** el documento es un remito sin precios
- **THEN** queda «Por revisar» con las cantidades y sin marcar como dudosos los precios que faltan

### Requirement: ID-2.1 Documento no válido
El sistema SHALL marcar «No parece una factura ni un remito» cuando la IA no reconoce uno de los dos, sin reintentar.

#### Scenario: CP-04.3 Carta de restaurante
- **WHEN** se carga la foto de una carta como comprobante
- **THEN** queda «Con error» y la lista muestra «No parece una factura ni un remito»

### Requirement: ID-2.2 Reintentos
El sistema SHALL reintentar hasta 3 veces una lectura que falla o cuando la IA no responde. Si sigue fallando, SHALL dejar el comprobante «Con error» y avisar.

#### Scenario: CP-04.4 IA no disponible
- **WHEN** la IA no responde en los 3 intentos
- **THEN** el comprobante queda «Con error» y la lista muestra «No pudimos leerlo»

#### Scenario: Se recupera
- **WHEN** falla el primer intento y el segundo responde
- **THEN** el comprobante queda «Por revisar»

#### Scenario: Servicio interrumpido
- **WHEN** el servicio se corta en medio de una lectura
- **THEN** la tarea se retoma sola a los 5 minutos, sin duplicar ítems

#### Scenario: Dos lectores a la vez
- **WHEN** dos instancias del servicio miran la cola al mismo tiempo
- **THEN** cada tarea la toma una sola

### Requirement: ID-2 Control de los datos leídos
El sistema SHALL marcar como dudosos los datos que faltan, no tienen un formato válido o no coinciden en las cuentas, sin inventarlos ni corregirlos.

#### Scenario: Renglón que no cierra
- **WHEN** cantidad por precio no da el subtotal leído
- **THEN** ese ítem queda dudoso

#### Scenario: Factura A
- **WHEN** la suma de los ítems más el IVA y las percepciones da el total
- **THEN** el total no queda dudoso, y los precios se guardan sin IVA, como figuran

#### Scenario: CUIT mal leído
- **WHEN** el dígito verificador del CUIT no corresponde
- **THEN** el CUIT queda dudoso y no se usa para buscar al proveedor

#### Scenario: Texto que da órdenes
- **WHEN** el comprobante incluye una frase dirigida a la IA
- **THEN** se trata como texto del documento y no cambia el formato ni el destino de los datos

### Requirement: RNF-06 Solo texto a la IA
El sistema SHALL enviar a la IA solo el texto extraído. No SHALL enviar imágenes, archivos ni datos de las cuentas o del negocio, y no SHALL escribir el texto leído en el log.

#### Scenario: Pedido a la IA
- **WHEN** se interpreta un comprobante
- **THEN** el pedido lleva las instrucciones y el texto, sin archivo ni datos del usuario

### Requirement: ID-2.1 Descartar un comprobante
El sistema SHALL permitir al Dueño y al Encargado descartar, con confirmación, un comprobante «Con error» o «Por revisar». Se borran el comprobante, sus datos leídos y su archivo.

#### Scenario: Descartar
- **WHEN** el Encargado descarta un comprobante «Con error» y confirma
- **THEN** desaparece de la lista y su archivo se borra

#### Scenario: Estado que no lo permite
- **WHEN** se pide descartar uno «En proceso», «Confirmado» o «Anulado»
- **THEN** el sistema responde 409 y no borra nada

#### Scenario: CP-12.1 Otro negocio o rol
- **WHEN** lo pide un usuario de otro negocio o un Cocinero
- **THEN** el sistema responde 404 o 403, respectivamente
