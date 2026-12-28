# Textos legales de Scandalo

**Son los borradores para cuando Scandalo se abra a clientes. No están publicados ni aprobados.** La versión de prueba usa textos propios, más cortos, en `scandalo-web/src/app/legal/`. Se armaron el 2026-12-28 a partir de `docs/especificacion/04-responsabilidad-legal.md` y de lo que la aplicación hace hoy. Antes de publicarlos los aprueba el equipo y los revisa un abogado, como pide ese documento. Responden al issue `scandalo-web` 22.

- [Términos y Condiciones](terminos-y-condiciones.md)
- [Política de Privacidad](politica-de-privacidad.md)

## Lo que tiene que completar el equipo

En los textos aparece entre corchetes y en negrita.

| Dato | Dónde |
|---|---|
| Nombre de la sociedad, CUIT y domicilio | Los dos |
| Correo de contacto. Va a figurar en público: conviene uno del proyecto y no uno personal | Los dos |
| Duración y límites de la prueba gratuita | Términos, 4 |
| Cómo se paga, en qué moneda y qué pasa si no se paga | Términos, 5 |
| Con cuánta anticipación se avisa un aumento | Términos, 5 |
| Tope de responsabilidad, si el abogado lo aconseja | Términos, 9 |
| Fecha de entrada en vigencia | Los dos |

## Compromisos que no estaban en la documentación

Los agregó el borrador porque estos textos suelen llevarlos. El equipo decide si se quedan:

- Solo para mayores de 18 años (Términos, 1).
- Aviso y posibilidad de corregir antes de suspender una cuenta (Términos, 7).
- Aviso de 30 días si Scandalo cierra (Términos, 11).
- Avisar por correo y volver a pedir la aceptación si cambian los textos (los dos).
- Avisar a los afectados si hay un problema de seguridad (Privacidad, 6).

## Qué preguntarle al abogado

1. **DeepSeek (China):** el texto de las facturas lleva razón social, CUIT y domicilio del proveedor, que no aceptó nada. La Responsabilidad legal ya dejó este punto para revisar.
2. **Una sola casilla:** hoy el usuario acepta los dos documentos juntos, y ahí va incluida la transferencia de datos a otros países. ¿Alcanza o tiene que ser una casilla aparte?
3. **Arrepentimiento y baja:** si la página pública tiene que mostrar los botones de arrepentimiento y de baja, y cómo se devuelve lo pagado. Hoy no están.
4. **Leyendas obligatorias** de la Agencia de Acceso a la Información Pública: confirmar el texto vigente.
5. **Responsabilidad de los socios** en una sociedad de hecho.
6. **Conservación:** si hay que guardar algo por obligación legal cuando un cliente se va, porque hoy se borra todo.

## Qué falta en la aplicación para poder publicarlos

1. **Cargar los textos en la web.** Hoy las dos páginas dicen «El texto de este documento se publica antes del lanzamiento de Scandalo.»
2. **Pedir la aceptación de nuevo.** Las cuentas que ya existen aceptaron páginas sin texto.
3. **Guardar qué versión aceptó cada persona.** Hoy se guarda solo la fecha (`USUARIOS.consentimiento_at`). Es un cambio en la base y necesita aprobación.
4. **Pasar a DeepSeek.** La política nombra a DeepSeek, y hoy las lecturas de prueba usan un modelo gratuito de otro servicio.
5. **Pasar la lectura a un servidor.** Hoy corre en la computadora de un integrante, y la política dice que es en Render.
6. **Sacar el acceso de desarrolladores.** Guarda durante 90 días el correo y el navegador de quien entra, y la política no lo menciona.
7. **Activar las copias de seguridad diarias.** Los textos prometen 7 días de copias, y eso depende del plan pago de la base.
8. **Revisar en Brevo** si los correos registran quién los abre. Si queda activado, hay que decirlo.
