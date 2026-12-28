# Lote de comprobantes para medir la lectura

Guía para el equipo (P-04). Con este lote se comprueba si el sistema lee bien el 90% de los campos (RNF-03) y si el 90% de los comprobantes queda listo en menos de 60 segundos (RNF-02).

## Qué hay que juntar

- **50 comprobantes o más, de 5 proveedores distintos o más.**
- Mezclados: facturas A, facturas B y remitos; en foto de celular y en PDF.
- JPG, PNG o PDF de hasta 10 MB. De un comprobante de varias hojas, un solo PDF de hasta 5 páginas.
- Las fotos, como las sacaría un cocinero. Las borrosas también sirven: se marcan como no legibles y no bajan la nota.

## Antes de pasarlos

1. Pedile permiso al local que te los da.
2. **Tachá los datos personales** en el archivo: nombre, DNI, domicilio, teléfono, correo y firma de personas, y los datos del local que compra. No taches el proveedor, los productos ni los importes: es lo que se mide. Si el proveedor es una persona y no una empresa, tachá también su nombre y su CUIT.
3. **En los PDF, tapar no alcanza:** el texto puede seguir debajo. Intentá seleccionarlo y copiarlo. Si se copia, no uses ese PDF: mandá una captura en PNG.
4. Poneles nombres simples, sin datos de nadie: `001.jpg`, `002.pdf`.
5. No los subas a GitHub ni los mandes por un grupo.

## Cómo se cargan las respuestas correctas

Todo va en la carpeta `scandalo-ocr/lote`, que git ignora. Los comandos se corren desde `scandalo-ocr`.

1. Copiá los archivos en `lote`.
2. Creá las planillas: `uv run python -m scandalo_ocr.medicion lote --plantilla`
3. Completá con Excel `comprobantes.csv` (una fila por archivo) y `renglones.csv` (una fila por producto; repetí el nombre del archivo en cada una).
4. Controlalas: `uv run python -m scandalo_ocr.medicion lote --revisar`. Si algo está mal, dice la fila.

**Copiá lo que dice el papel, mirando el papel y no lo que leyó Scandalo.** Lo que no figura o está tachado va vacío.

| Columna | Qué va |
|---|---|
| `legible` | `sí` o `no`: si una persona puede leerlo sin adivinar |
| `tipo` | `FACTURA` (también tickets), `REMITO` u `OTRO` si no es un comprobante |
| `cuit` | El del proveedor, con guiones: sin guiones Excel lo cambia |
| `numero` | Con el punto de venta: `0003-00012345` |
| `fecha` | Día/mes/año: `05/12/2026` |
| `impuestos` | Suma de IVA y percepciones del pie; vacío si no los discrimina |
| `cantidad` y `unidad` | Las de la columna. `unidad` es `kg`, `g`, `l`, `ml` o `unidad`; si el papel no la dice, `unidad` |
| `contenido` y `unidad_contenido` | Lo que trae cada envase: en «Harina x 25 kg», `25` y `kg`. Si no lo dice, vacío |
| `precio_unitario` y `subtotal` | Como figuran. Si hay una sola columna de importes, es el subtotal |

Los números van como en el papel: `24.500,00`. El punto separa miles, así que `12.500` es doce mil quinientos, y doce kilos y medio se escribe `12,5`.

## Cómo se mide

Hace falta saldo en DeepSeek y su clave en `.env.secretos`, que la carga el usuario. El modelo gratuito no puede recibir comprobantes reales, y el programa se niega a usarlo con ellos.

```powershell
docker compose run --rm -v ./lote:/lote lector python -m scandalo_ocr.medicion /lote
```

- Usa el mismo lector que la versión publicada y no toca la base.
- En pantalla muestra porcentajes, sin datos de los comprobantes. El detalle, campo por campo, queda en `lote/resultados.csv`.
- Lee de a uno. El tiempo suma los 3 segundos que puede esperar en la cola, pero no la subida desde el celular ni la espera detrás de otros archivos.

## Cómo se cuenta

- Un campo cuenta si está en el papel o si el lector lo completó: inventar un dato es un error.
- Se compara lo que el usuario ve en la revisión: 4 bolsas de 25 kg son 100 kg.
- No importan mayúsculas, acentos, puntos, espacios ni los ceros a la izquierda del número. Una letra o un número distinto sí.
- Un renglón que falta o que sobra suma un error por cada uno de sus datos. Un comprobante legible que no se pudo leer tiene todos los campos mal.
- También dice cuántos errores quedaron marcados para revisar: los que no se marcan son los peligrosos.

Al terminar, borrá la carpeta `lote`: los resultados que se guardan son los porcentajes, en `docs/ESTADO.md`.
