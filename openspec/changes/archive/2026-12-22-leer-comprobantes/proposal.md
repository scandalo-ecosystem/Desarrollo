# Propuesta: leer-comprobantes

## Why

Los comprobantes ya se suben, pero quedan «En proceso». Este cambio los lee solo: saca el texto, lo interpreta con IA y deja los datos listos para revisar. Es el segundo de la iteración 3 (Ingesta de documentos). Cubre CU-09, ID-2, RNF-02, RNF-06 y CP-04.

## What Changes

- **Servicio OCR** (`scandalo-ocr`): toma las tareas de la cola de a una, baja el archivo y saca el texto: `pdfminer.six` si el PDF tiene texto, docTR si es una foto o un escaneo.
- **IA (DeepSeek), solo con texto:** dice si es una factura o un remito y devuelve proveedor, CUIT, número, fecha, ítems y total.
- **Controles** de cuentas, fechas y CUIT. Lo que no cierra queda marcado como dudoso.
- **Resultado:** el comprobante pasa a «Por revisar» con sus datos, o a «Con error» con el motivo, después de 3 intentos.
- **Lista de Facturas:** muestra el motivo del error y permite **descartar**.

**Puntos a confirmar (la especificación no los fija o se contradice):**
1. **Precio con o sin IVA.** No está documentado. Propongo tomar el precio unitario **tal como figura en el renglón**: en una factura A es sin IVA, que el local recupera; en una B o C es el precio final, que es lo que le cuesta. El IVA y las percepciones se leen aparte, para que el control del total no avise en todas las facturas A.
2. **Una sola llamada a la IA.** Tecnología habla de tres agentes y Costos presupuesta una llamada por factura. Propongo una llamada que valida e identifica, y que el «monitor» sean controles en el código: suman mejor que una IA y no cuestan.
3. **«Descartar» borra** el comprobante y su archivo, con confirmación. La tabla no tiene un estado «Descartado» y ese comprobante nunca afectó costos ni stock. No se puede con los que están «En proceso», «Confirmado» o «Anulado».
4. **Contenido del envase.** «HARINA 000 X 25 KG», 1 unidad a $24.500, se guarda como 25 kg a $980, igual que en Figma 07.
5. **El aviso de la campanita** entra con las alertas (iteración 5). Por ahora el estado cambia solo en la lista.
6. **IA simulada hasta tener la clave.** Las pruebas usan respuestas guardadas. La lectura real necesita la cuenta de DeepSeek con saldo, que se pide al final de este cambio.

**Queda afuera:** corregir los datos, vincular insumos y confirmar (cambio 3), carga a mano desde un error (cambio 4) y lectura de la carta (iteración 4).

## Capabilities

### New Capabilities
- `ingesta/lectura`: lectura en segundo plano de los comprobantes, con reintentos, controles y descarte.

### Modified Capabilities
Ninguna.

## Impact

- **ocr:** consumidor, extractores, adaptador de IA, controles y escritor; docTR, pdfminer.six y psycopg; imagen Docker de 2 GB para la PC.
- **backend:** despertar al servicio, motivo del error y `DELETE /comprobantes/{id}`. Migración V8 con los permisos del rol del servicio OCR.
- **web:** motivo y «Descartar» en la lista.
- **Servicios:** variables nuevas, cargadas por el usuario. Sin planes pagos, salvo el saldo de DeepSeek.
