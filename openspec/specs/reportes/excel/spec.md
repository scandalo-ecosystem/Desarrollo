# reportes/excel Specification

## Purpose

Descarga de los reportes del plan avanzado como planillas de Excel, para seguir trabajando los números fuera de Scandalo.

## Requirements

### Requirement: RD-4 Descargar un reporte en Excel
El sistema SHALL permitir al Dueño y al Encargado de un negocio con plan avanzado descargar cada reporte como archivo .xlsx, para cualquiera de los períodos disponibles, con los mismos valores que muestra la pantalla.

#### Scenario: Mismos valores que en pantalla
- **WHEN** en pantalla un plato pasó de $ 5.836,80 a $ 7.296 en el período y se descarga ese reporte
- **THEN** la hoja «Resumen» tiene esos dos importes como números y la variación de 25%

#### Scenario: Reporte completo
- **WHEN** se descarga con un texto escrito en el buscador
- **THEN** la planilla trae todas las filas

#### Scenario: Sin datos
- **WHEN** se descarga desde «Reportes en Excel» un reporte sin datos en el período
- **THEN** la planilla se abre y dice «No hay datos en este período»

#### Scenario: Formato o período inválido
- **WHEN** se pide otro formato u otro período
- **THEN** responde 400

### Requirement: RD-4 Detalle en la planilla
La planilla SHALL incluir una hoja «Detalle»: cada cambio de costo y margen por plato, cada cambio de precio por insumo o cada insumo comprado por proveedor, según el reporte.

#### Scenario: Cambios de precio
- **WHEN** un insumo tenía un precio al comenzar el período y cambió dos veces
- **THEN** el detalle tiene tres filas de ese insumo, con su fecha y su precio

#### Scenario: Compras
- **WHEN** se suman los montos del detalle de un proveedor, con «IVA y otros conceptos»
- **THEN** el resultado es su monto en el resumen

### Requirement: RD-4 Contenido seguro
El sistema SHALL escribir los textos cargados por los usuarios como texto y nunca como fórmula.

#### Scenario: Nombre con forma de fórmula
- **WHEN** un insumo se llama «=1+1»
- **THEN** la celda muestra «=1+1»

### Requirement: CP-11 Quién puede descargar
El sistema SHALL rechazar con 403 la descarga a un Cocinero o a un negocio con plan básico, y SHALL incluir solo datos del negocio activo.

#### Scenario: Plan básico
- **WHEN** el Dueño de un negocio con plan básico pide la descarga
- **THEN** responde 403, y en la web el recuadro se ve con la etiqueta «Plan avanzado»

#### Scenario: Cocinero
- **WHEN** un Cocinero pide la descarga
- **THEN** responde 403

#### Scenario: CP-12 Otro negocio
- **WHEN** existe otro negocio con platos, insumos y compras
- **THEN** la planilla no incluye ninguno de sus datos
