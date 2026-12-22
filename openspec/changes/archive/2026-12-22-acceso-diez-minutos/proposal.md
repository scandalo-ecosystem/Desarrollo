# Propuesta: acceso-diez-minutos

## Why

El correo de la versión de prueba se pedía una sola vez por navegador y no vencía. El usuario pidió el 2026-12-22 que se vuelva a pedir si pasan 10 minutos. No forma parte del producto.

## What Changes

- Después de 10 minutos sin usar la aplicación, la puerta vuelve a pedir el correo al abrirla o al cambiar de pantalla. Cada uso renueva el plazo, así no interrumpe a quien está trabajando.
- La sesión de Scandalo no se cierra: con el correo autorizado se sigue donde corresponde sin ingresar de nuevo.

**Queda afuera:** el control en el servidor no cambia; sigue en cada solicitud.

## Capabilities

### New Capabilities
Ninguna.

### Modified Capabilities
- `seguridad/acceso-desarrolladores`: el paso por la puerta vence.

## Impact

- **web:** `acceso/servicio-acceso.ts`. Sin cambios en el backend.
