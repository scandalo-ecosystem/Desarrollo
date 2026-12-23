# platos/importar-carta Specification

## Purpose

Alta de los platos de la carta a partir de una foto o un PDF del menú, con revisión del Dueño antes de crearlos.

## Requirements

### Requirement: PC-6 Subir la carta
El sistema SHALL permitir al Dueño subir una foto o un PDF de la carta (JPG, PNG o PDF de hasta 10 MB), de a un archivo, y SHALL ponerlo en la cola de lectura. SHALL estar en los dos planes.

#### Scenario: Desde el Menú
- **WHEN** el Dueño toca «Importar desde imagen» y sube una foto de la carta
- **THEN** se crea la tarea de lectura y la pantalla avisa que la está leyendo
- **AND** puede seguir usando la aplicación; el Menú le avisa cuando está para revisar

#### Scenario: Desde la carga de comprobantes
- **WHEN** el Dueño elige «Menú» como tipo en Facturas y sube el archivo
- **THEN** se importa como carta y no aparece en la lista de comprobantes

#### Scenario: Archivo no admitido
- **WHEN** el archivo no es JPG, PNG o PDF, o supera los 10 MB
- **THEN** el sistema muestra «El archivo debe ser JPG, PNG o PDF de hasta 10 MB.» y no crea ninguna tarea

#### Scenario: Ya hay una carta en curso
- **WHEN** se sube otra carta sin haber confirmado ni descartado la anterior
- **THEN** el sistema responde 409 y ofrece ir a la que está en curso

#### Scenario: Encargado o Cocinero
- **WHEN** un Encargado o un Cocinero intenta importar la carta
- **THEN** el sistema responde 403 y la pantalla no le ofrece la opción

### Requirement: PC-6 Lectura de la carta
El sistema SHALL extraer de la carta el nombre y el precio de cada plato y sugerir su categoría según los títulos, enviando a la IA solo texto. SHALL marcar lo dudoso y no crear ningún plato por su cuenta.

#### Scenario: Carta leída
- **WHEN** termina la lectura de una carta con «Postres» y «Flan casero $ 4.500»
- **THEN** la revisión muestra «Flan casero», Postres, $ 4.500
- **AND** todavía no existe ningún plato nuevo

#### Scenario: Plato con dos precios
- **WHEN** la carta ofrece la muzzarella chica a $ 9.000 y la grande a $ 14.000
- **THEN** la revisión muestra dos platos, cada uno con su tamaño en el nombre

#### Scenario: Precio dudoso
- **WHEN** un plato no tiene precio legible o su precio no figura en el texto leído
- **THEN** queda marcado para revisar

#### Scenario: No es una carta
- **WHEN** el archivo no tiene platos
- **THEN** la pantalla dice que no encontró platos y permite subir otro archivo

#### Scenario: No se pudo leer
- **WHEN** la lectura falla en los 3 intentos
- **THEN** la pantalla dice «No pudimos leerlo» y permite subir otro archivo o cargar los platos a mano

### Requirement: PC-6 Revisar y crear los platos
El sistema SHALL permitir al Dueño corregir, quitar y agregar platos antes de confirmar. Al confirmar SHALL crear todos los platos de la lista, activos, con su precio de carta y sin receta, o ninguno.

#### Scenario: Confirmar
- **WHEN** el Dueño confirma 24 platos
- **THEN** los 24 aparecen en el Menú con su precio y «Sin receta»
- **AND** se borran la tarea y el archivo

#### Scenario: Plato que ya existe
- **WHEN** la carta trae «MILANESA NAPOLITANA» y el negocio ya tiene «Milanesa napolitana»
- **THEN** figura como «Ya lo tenés», no se crea y su precio no cambia

#### Scenario: Plato sin precio
- **WHEN** el Dueño confirma un plato con el precio vacío
- **THEN** se crea y figura «Sin precio»

#### Scenario: Dato inválido
- **WHEN** un plato no tiene nombre, repite el de otro o tiene un precio que no es mayor que cero
- **THEN** se marca cuál hay que corregir y no se crea ninguno

#### Scenario: Confirmar dos veces
- **WHEN** la misma carta se confirma por segunda vez
- **THEN** el sistema responde 404 y no crea platos repetidos

#### Scenario: Descartar
- **WHEN** el Dueño descarta la carta y lo confirma
- **THEN** no se crea ningún plato y se borran la tarea y el archivo

#### Scenario: Salir sin confirmar
- **WHEN** sale de la revisión con cambios sin confirmar
- **THEN** el sistema pregunta antes; la carta leída sigue disponible en el Menú

#### Scenario: Carta de otro negocio (CP-12)
- **WHEN** se confirma o descarta una carta de otro negocio
- **THEN** el sistema responde 404
