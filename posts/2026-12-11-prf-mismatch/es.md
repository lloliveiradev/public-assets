---
title: PRF Mismatch
---

En mi proyecto Mercury, analizando los datos de accidentes de la PRF, el municipio viene por nombre, sin el código del IBGE.

Cruzando nombre más estado funcionó en 277.187 de 278.103 registros: 99,67%. Dan ganas de celebrar y seguir adelante.

Solo que el 0,33% restante son 916 accidentes concentrados en 11 nombres. La mayoría son municipios que existen, pero escritos de otra forma o con un nombre antiguo. Uno de ellos responde por sí solo por 376 registros.

Es decir: no es ruido disperso. Son lugares específicos que desaparecerían del mapa, siempre los mismos.

De ahí salieron dos reglas: nunca cruzar solo por el nombre (hay homónimos entre estados) y mantener una tabla de alias, vigilando el porcentaje sin coincidencia como métrica de calidad.

¿Alguna vez miraron un "solo 0,3%" que escondía un problema?

![Panel mostrando 99,67% de registros cruzados (277.187 de 278.103) y los 916 accidentes sin coincidencia concentrados en municipios como Santo Antônio do Leverger, Muquém de São Francisco y Açu](./prf-mismatch-es.png)
