---
title: Idempotencia
---

La idempotencia parece resuelta cuando pruebas una petición después de otra. El problema es cuando las dos llegan juntas.

En mi proyecto Iris Gate, la primera versión consultaba la clave antes de procesar y guardaba la respuesta después. Una auditoría del proyecto mostró la brecha: dos peticiones simultáneas pasaban ambas por la consulta, y de ahí podían nacer dos pagos.

El clásico "verificar y luego actuar".

La corrección invirtió el orden: la clave se reserva antes de cualquier procesamiento, con una inserción que solo uno de los competidores logra hacer (`ON CONFLICT DO NOTHING`). El que pierde recibe un 409 avisando que la petición está en curso, o la respuesta ya lista si terminó.

La lección para mí: bajo concurrencia, quien decide es la base de datos, no el `if`.

¿Dónde se han encontrado con un "verificar y luego actuar" escondido?

![Diagrama de flujo comparando dos peticiones simultáneas con la misma clave usando INSERT ON CONFLICT DO NOTHING](./idempotency-es.png)
