---
title: Principio de Sustitución de Liskov
---

En la carrera de Relaciones Internacionales pasé años estudiando tratados: quien firma un acuerdo asume obligaciones, y quien ocupa el lugar de otro tiene que honrar lo pactado.

Eso fue exactamente lo que me vino a la cabeza al estudiar el principio de sustitución de Liskov: si una clase ocupa el lugar de otra, tiene que cumplir el mismo contrato, sin sorpresas.

El ejemplo clásico es el cuadrado que hereda del rectángulo. Parece obvio en el mundo real, pero en el código pides un ancho y recibes otro, porque el cuadrado se "corrige" solo. Se rompió el contrato.

La lección que queda: el modelo del mundo real no siempre es el mejor modelo de software.

¿Ya viste una herencia "obvia" que diera problemas?

![Diagrama UML con AreaCalculator usando la interfaz Shape, implementada por Rectangle y Square](./liskov-es.png)
