# Diseño: acceso-diez-minutos

## Decisions

- `scandalo.acceso` guarda la hora del último uso en lugar de una marca fija, y la comparten todas las pestañas. La renuevan cada cambio de pantalla, cada clic y cada tecla, solo si todavía no venció.
- Se controla al cambiar de pantalla y no con un reloj, para no perder un formulario a medio completar.
- Quien ya había pasado antes de este cambio escribe el correo una vez más.
