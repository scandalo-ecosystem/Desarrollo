# Propuesta: prueba-tecnica-ocr

**Iteración 0 (Fundaciones).** Prueba técnica de docTR en CPU con comprobantes de muestra, para medir memoria y tiempo antes de construir Ingesta de documentos (iteración 3). Comprueba los supuestos O-02 (1 CPU y 2 GB alcanzan), I-09 (el OCR entra en 512 MB y 0,1 CPU durante el desarrollo) y R-03 (90% listo en menos de 60 s). Ataca el riesgo R1. No cubre RF ni CU.

## Why

docTR es la pieza más pesada del sistema y la que decide la instancia de Render. Si no entra en los límites supuestos, hay que saberlo ahora, con opciones, y no en la iteración 3.

## What Changes

- **Muestras:** un generador de una factura A y un remito **ficticios** (datos inventados, CUIT no válidos) en PNG, PDF y «foto de celular» simulada (fondo, perspectiva, giro, sombra, desenfoque y ruido). Se suben al repositorio.
- **Fotos reales de licencia libre**, solo en la máquina (carpeta `muestras-locales/`, ignorada por git): una factura de 1954 en dominio público y un ticket de café CC BY-SA 4.0, de Wikimedia Commons. No llevan datos personales de clientes y no se suben.
- **Medición:** script que carga docTR una vez y lee cada imagen, con tiempo y memoria residente máxima; imagen Docker propia (no la del servicio) para correrlo con los límites de Render: 2 GB y 1 CPU (O-02) y 512 MB y 0,1 CPU (I-09).
- **Resultado** en `docs/ESTADO.md` y `docs/DECISIONES-DESARROLLO.md`; si un supuesto no se cumple, consulta al usuario con opciones.

## Capabilities

### New Capabilities

Ninguna (`skip_specs: true`).

### Modified Capabilities

Ninguna.

## Impact

- `scandalo-ocr`: carpeta `pruebas-tecnicas/` nueva y `.gitignore`. No cambia el servicio ni sus dependencias.
