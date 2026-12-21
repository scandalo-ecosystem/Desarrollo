# Diseño: prueba-tecnica-ocr

## Modelos

`ocr_predictor("fast_base", "crnn_mobilenet_v3_small", assume_straight_pages=False)`: detector FAST y reconocedor liviano, pensados para CPU; `assume_straight_pages=False` porque las fotos llegan giradas. Si la calidad no alcanza, en la iteración 3 se prueba `db_resnet50` + `crnn_vgg16_bn` (más memoria).

## Por qué muestras generadas

El lote real P-04 lo arma el equipo, con datos tachados, y no está todavía. Las reglas prohíben usar comprobantes reales de terceros en pruebas. Una factura ficticia con efecto de foto da una medición de memoria y tiempo representativa (la imagen tiene el tamaño de una foto de celular, unos 12 MP), aunque no reemplaza al lote real para medir calidad.

## Cómo se mide

Docker con `--memory` y `--cpus` iguales a la instancia. Memoria: `ru_maxrss` del proceso. Tiempo: por comprobante, con los modelos ya cargados. Con 0,1 CPU se mide una sola imagen, porque es lento.
