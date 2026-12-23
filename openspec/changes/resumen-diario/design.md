# Diseño: resumen-diario

## Context

`NEGOCIOS.resumen_diario` y `USUARIOS.recibe_resumen` existen desde V1, verdaderos por defecto. `MonitorMemoria` ya activa `@Scheduled`. El backend gratuito de Render se suspende sin tráfico y tiene cerrados los puertos SMTP 25, 465 y 587. `ALERTAS.created_at` se renueva cuando una alerta abierta pasa a crítica, así que sirve para saber si es nueva.

## Goals / Non-Goals

**Goals:** un correo por persona y por día como máximo, que salga aunque el servidor estuviera dormido y que una falla de Brevo no pierda alertas.
**Non-Goals:** elegir la hora, reportes, SMTP de Supabase y dominio propio.

## Decisions

- **La decisión de enviar está en el backend.** Cada 5 minutos mira si ya son las 08:00 en `America/Argentina/Buenos_Aires` y a quién le falta el resumen de hoy. Quien lo despierta solo pide `GET /estado`, que es público: no hace falta guardar ninguna clave en Supabase, y si la llamada falla, el correo sale con la primera visita del día. Descartado: un endpoint «enviar resumen», que habría que proteger con otra clave.
- **Despertar (opción A):** `pg_cron` y `pg_net` en Supabase, a las 08:00 y 08:10 (11:00 y 11:10 UTC). Se configura en el panel, no con Flyway: las extensiones no están en el PostgreSQL de las pruebas. Queda en `docs/SERVICIOS.md`.
- **V15:** `usuarios.resumen_enviado_at timestamptz`, sin valor inicial. Si está vacío, cuentan las últimas 24 horas.
- **Una persona por transacción:** toma la fila con `for update skip locked`, junta sus alertas, envía y guarda la fecha. Si Brevo falla no se guarda y se reintenta en la pasada siguiente. Sin novedades también se guarda la fecha: lo que ocurra más tarde va mañana. La fecha guardada es la del corte de la consulta, para no saltear una alerta creada durante el envío.
- **Riesgo de duplicado:** si Brevo acepta y la base no llega a guardar, se repetiría. Se prefiere repetir antes que perder. La documentación de Brevo muestra un `IdempotencyKey` pero no garantiza su efecto: se manda y no se depende de él. Probado el 2026-12-23: dos envíos el mismo día con la misma clave se entregaron los dos, así que no evita repetidos.
- **Filtro:** `CRITICAL`, sin resolver, de negocios con `resumen_diario`, donde la persona es Dueño o Encargado, y de los tipos que ve su rol (`TipoAlerta.visibles`).
- **Envío:** interfaz `CanalCorreo` con `CorreoBrevo` (`POST /v3/smtp/email`, `RestClient`), que sirve para los pedidos de la iteración 6 (Diseño, adaptador de mensajería, R4). Un correo por solicitud: nadie ve las direcciones de los demás. HTML y texto simple, con los datos escapados. Asunto: «Tenés 3 alertas críticas nuevas».
- **Configuración:** `BREVO_API_KEY`, `CORREO_REMITENTE` y `WEB_URL`. Sin clave no se envía ni se marca nada: así quedan las PC de desarrollo y las pruebas.
- **Límite:** tope de 250 correos por día, para dejar margen a otros usos de los 300; los demás se reintentan al día siguiente y queda en el registro. El registro no lleva direcciones.
- **Web:** `GET` y `PUT /alertas/configuracion` suman `resumen`. En «Configurar alertas»: «Resumen diario por correo», «Todos los días, 08:00».

## Risks / Trade-offs

- [Brevo bloquea direcciones IP desconocidas y las de Render cambian] → Se comprueba con la cuenta creada; si el bloqueo está prendido, se le pide el OK al usuario antes de apagarlo y se le explica qué expone.
- [Cuenta de Brevo en revisión, o correos en spam] → Se prueba con la dirección del usuario antes de publicar. Si no llega, se consulta con opciones.
- [El servidor tarda cerca de un minuto en despertar] → Segunda llamada a las 08:10.
- [La documentación de ayuda de Brevo no se pudo leer completa] → El cambio de remitente y la activación de la cuenta se confirman en la primera prueba real.
