---
title: Ley de Benford
---

Toma un montón de números del mundo real y mira solo el primer dígito de cada uno. ¿Cuál crees que aparece más?

Yo habría apostado a un empate: alrededor del 11% para cada uno, del 1 al 9. Error ❌.

Estudiando Big Data en el posgrado conocí la Ley de Benford: en muchos conjuntos de números que surgen de forma natural, el 1 abre el número cerca del 30% de las veces, el 2 en un 17,6%, y la frecuencia va bajando hasta menos del 5% en el 9.

¿Y para qué sirve esto? Quien inventa números suele distribuirlos demasiado "parejos". Por eso la ley sirve como pista en auditorías y detección de fraude.

Pero es una pista, no una prueba. No aplica a cualquier colección (códigos postales y números de documento, por ejemplo, son asignados), y salirse de la curva solo indica dónde mirar con más calma.

¿Ya la probaron con sus datos? 👀

![Gráfico de la Ley de Benford que muestra la frecuencia esperada del primer dígito desde ~30% en el 1 hasta <5% en el 9, comparada con la apuesta del 11%](./benford-es.png)
