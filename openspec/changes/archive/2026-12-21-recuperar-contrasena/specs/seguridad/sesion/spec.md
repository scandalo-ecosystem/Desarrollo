## ADDED Requirements

### Requirement: Recuperación de contraseña (SG-4)
El sistema SHALL enviar al correo registrado un enlace para definir una contraseña nueva, válido por una hora. La respuesta al pedido SHALL ser la misma exista o no una cuenta con ese correo. La contraseña nueva SHALL cumplir la misma regla del registro (SG-1.1).

#### Scenario: Pedir el enlace
- **WHEN** una persona escribe en «Recuperá tu contraseña» el correo de su cuenta y toca «Enviar enlace»
- **THEN** Supabase Auth le envía el enlace y la pantalla muestra «Si hay una cuenta con ese correo, te enviamos un enlace. Vale por una hora.»

#### Scenario: Correo sin cuenta
- **WHEN** se pide el enlace para un correo que no tiene cuenta
- **THEN** la pantalla muestra el mismo mensaje y la API responde igual que con un correo registrado

#### Scenario: Definir la contraseña nueva
- **WHEN** la persona abre el enlace dentro de la hora, escribe una contraseña que cumple la regla y toca «Guardar contraseña»
- **THEN** la contraseña cambia, la sesión de recuperación se cierra y vuelve a «Ingresá a tu cuenta» con «Tu contraseña quedó cambiada. Ya podés ingresar.»

#### Scenario: Contraseña que no cumple la regla
- **WHEN** la contraseña nueva no tiene números
- **THEN** la pantalla muestra lo que falta, igual que en el registro, y no la guarda

#### Scenario: Enlace vencido o usado
- **WHEN** la persona abre un enlace de más de una hora o que ya usó
- **THEN** ve «El enlace venció o ya se usó. Pedí uno nuevo.» con el enlace para pedir otro

### Requirement: El cambio de contraseña desbloquea el ingreso
Cambiar la contraseña por recuperación SHALL reiniciar los intentos fallidos y el bloqueo de ese correo (Manual 12: «Esperar 15 minutos o recuperar la contraseña»).

#### Scenario: Cuenta bloqueada que recupera la contraseña
- **WHEN** una cuenta bloqueada por 5 intentos fallidos define una contraseña nueva por recuperación
- **THEN** puede ingresar en seguida con la contraseña nueva, sin esperar los 15 minutos
