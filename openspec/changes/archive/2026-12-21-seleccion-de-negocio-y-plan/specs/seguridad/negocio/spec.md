## ADDED Requirements

### Requirement: Selección de negocio (SG-5)
Si el usuario pertenece a más de un negocio, el sistema SHALL mostrar al ingresar la lista para elegir con cuál trabajar, y SHALL permitir cambiarlo después desde el menú lateral o, en el celular, desde el selector de la barra superior. Todas las operaciones posteriores SHALL filtrarse por el negocio elegido y por el rol que el usuario tiene en él.

#### Scenario: CP-01.7 Usuario con dos negocios
- **WHEN** un usuario que pertenece a «Donato Resto» y «Donato Delivery» ingresa con su correo y contraseña
- **THEN** ve «Elegí el negocio» con los dos negocios, su rol y su plan, y al elegir «Donato Delivery» llega al Dashboard de «Donato Delivery»

#### Scenario: Un solo negocio
- **WHEN** un usuario con un solo negocio ingresa
- **THEN** llega directo al Dashboard de ese negocio, sin la lista

#### Scenario: Cambiar desde el menú
- **WHEN** el usuario trabaja en «Donato Resto» y toca «Donato Delivery» en el menú lateral
- **THEN** el menú marca «Donato Delivery», el rol del pie es el que tiene en ese negocio y el Dashboard muestra «Resumen financiero de Donato Delivery»

#### Scenario: Recargar la página
- **WHEN** el usuario trabaja en «Donato Delivery» y recarga la página
- **THEN** sigue en «Donato Delivery», sin ver la lista para elegir

### Requirement: Agregar otro negocio
Un usuario con negocios SHALL poder crear otro desde «Agregar negocio», con el mismo formulario y las mismas validaciones del alta (SG-2); queda como su Dueño y pasa a trabajar en él.

#### Scenario: Segundo local
- **WHEN** el Dueño de «Donato Resto» toca «Agregar negocio» y crea «Donato Delivery»
- **THEN** llega al Dashboard de «Donato Delivery» y el menú lista los dos negocios

### Requirement: Plan del negocio (SG-8)
El sistema SHALL habilitar las funciones del plan avanzado solo para negocios con ese plan. En un negocio con plan básico, la web SHALL mostrarlas bloqueadas con la etiqueta «Plan avanzado» y el aviso «Esta función es del plan avanzado. El Dueño puede cambiar el plan del negocio.», y la API SHALL responder 403 con el mismo texto.

#### Scenario: Función avanzada en plan básico
- **WHEN** un servicio exige el plan avanzado y el negocio activo tiene plan básico
- **THEN** el sistema responde 403 con «Esta función es del plan avanzado. El Dueño puede cambiar el plan del negocio.»

#### Scenario: Función avanzada en plan avanzado
- **WHEN** un servicio exige el plan avanzado y el negocio activo tiene plan avanzado
- **THEN** la operación sigue

#### Scenario: Aviso en la web
- **WHEN** una pantalla de un negocio con plan básico muestra una función del plan avanzado
- **THEN** se ve bloqueada, con la etiqueta «Plan avanzado» y el aviso del plan

### Requirement: Permisos por rol
El sistema SHALL verificar en el backend, en cada operación, el rol que el usuario tiene en el negocio activo, con el orden Dueño ⊃ Encargado ⊃ Cocinero. Un rol insuficiente SHALL recibir 403 con «Tu rol no permite hacer esto.».

#### Scenario: Rol suficiente
- **WHEN** una operación pide al menos Encargado y el usuario es Dueño o Encargado
- **THEN** la operación sigue

#### Scenario: Rol insuficiente
- **WHEN** una operación pide al menos Encargado y el usuario es Cocinero
- **THEN** el sistema responde 403 con «Tu rol no permite hacer esto.»
