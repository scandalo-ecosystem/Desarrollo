# Propuesta: controles-en-un-viaje

## Why

En la versión publicada, cualquier pedido con sesión tarda cerca de 0,9 s, hasta el contador de alertas, y el dashboard 1,6 s con pocos datos (medido el 2026-12-28). El límite de RNF-01 es 2 s. Los pedidos que no tocan la base tardan 0,2 s.

El backend está en Virginia y la base en São Paulo, así que cada consulta suma un viaje largo. Antes de buscar los datos, cada pedido hace tres consultas de control, una detrás de otra: que la cuenta no esté eliminada, que el correo esté en la lista de desarrolladores y que la persona pertenezca al negocio, con su rol y plan. A veces se suma una cuarta, la de la aceptación de los documentos legales. Es la causa más probable; la primera tarea lo confirma. Iteración 8, cambio 1. Cubre RNF-01.

## What Changes

Los mismos controles se hacen en una sola consulta. No se quita ni se afloja ninguno: siguen en cada pedido, contra la base, con los mismos mensajes y códigos.

**Descartado: guardar el resultado en memoria unos minutos.** Sería más rápido, pero una persona a la que le quitaron el acceso seguiría entrando durante ese rato. Está decidido que el corte vale en el momento (`usuarios-del-negocio`, 2026-12-23).

**Queda afuera:** mudar el servidor o la base de región, y los planes pagos.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities
- `seguridad/sesion`: los controles de cada solicitud se resuelven con una sola consulta.

## Impact

- **backend:** módulos `comun` y `sg`. Sin migraciones ni cambios en la API.
- **web y ocr:** sin cambios.
