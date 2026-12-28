# Diseño: exportar-excel

Con las opciones recomendadas, aprobadas por el usuario el 2026-12-28.

## Context

`ServicioReportes` ya calcula los tres reportes y valida rol, plan y período. La web ya descarga archivos en «Datos del negocio» y en el perfil.

## Goals / Non-Goals

**Goals:** que la planilla coincida con la pantalla, se abra sin avisos y permita hacer cuentas.
**Non-Goals:** guardar los archivos generados, o darles gráficos o fórmulas.

## Decisions

- **Mismo servicio, otra salida.** El Excel usa los datos que ya calcula `ServicioReportes`; no hay cuentas nuevas que puedan dar distinto.
- **Ruta documentada:** `?formato=xlsx` sobre la ruta existente. Sin `formato` responde lo mismo que hoy; otro valor responde 400.
- **Biblioteca `fastexcel` 0.20.4** (`org.dhatim`): pesa 130 KB y tiene una sola dependencia. Apache POI, la más conocida, trae varias bibliotecas más y usa más memoria, que en el plan gratuito de Render es poca.
- **Números de verdad.** Importes, cantidades, porcentajes y fechas van como tales, con su formato, para poder sumar y filtrar. La variación del margen va en puntos. Lo que en pantalla es «—» va vacío.
- **Los nombres van siempre como texto.** Un insumo llamado «=1+1» no se ejecuta como fórmula.
- **Hoja «Resumen»:** negocio, reporte, período y moneda arriba; después, los títulos y las filas en el orden de la pantalla. En compras cierra con el total.
- **Hoja «Detalle»:** platos, con fecha, costo y margen; insumos, con fecha, precio y unidad; compras, con proveedor, insumo, cantidad, unidad, monto y variación, más «IVA y otros conceptos». Se lee con una consulta para todos, no una por fila.
- **El buscador no recorta la descarga:** baja siempre el reporte completo.
- **Sin datos en el período:** la pestaña «Reportes» no ofrece el botón. Desde el recuadro baja una planilla que dice «No hay datos en este período».
- **El nombre lo pone el backend** en `Content-Disposition`, que se expone por CORS para que la web lo use.
- **Nombre del archivo:** reporte y fechas, por ejemplo `compras-proveedor_2026-12-01_2026-12-28.xlsx`.

## Risks / Trade-offs

- [Planilla grande con un año de datos] → Se mide con 200 platos, 200 insumos y un año: menos de 2 segundos en la PC.
- [Biblioteca nueva] → Sin vulnerabilidades conocidas en OSV al 2026-12-28; Dependabot la sigue.
- [Que un programa no abra el archivo] → Las pruebas lo leen con otra biblioteca y se abre en una planilla antes de terminar.
