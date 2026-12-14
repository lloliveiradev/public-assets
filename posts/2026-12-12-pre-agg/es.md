---
title: Preagregación
---

Estudiando data warehouse en el posgrado, leí la lógica clásica: en el modelo de hechos y dimensiones se acepta la redundancia y los valores precalculados para no pagar joins caros al momento del análisis.

Me identifiqué al instante porque es la misma lógica de las vistas materializadas que uso en ClickHouse: preagregar al escribir para que las consultas lean solo una fracción de las filas en el día a día.

Una idea de décadas, con un motor nuevo muy potente. Mucha optimización moderna es fundamento antiguo bien aplicado.

¿Normalizar o preagregar: dónde trazan la línea?

![Diagrama ilustrativo comparando un esquema en estrella (hecho y dimensiones) con la reducción de filas leídas en una tabla preagregada de 50.000.000 a 10.000](./pre-agg-es.png)
