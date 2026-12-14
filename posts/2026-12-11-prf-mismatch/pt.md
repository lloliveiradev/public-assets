---
title: PRF Mismatch
date: 2026-12-11
tags: [prf, mismatch, data, analytics, ibge, etl]
links:
    linkedin: https://www.linkedin.com/posts/leo-oliveira-lldev_dados-etl-qualidadededados-share-7536810667186614272-fBjF/
---

No meu projeto Mercury, analisando os dados de acidentes da PRF, o município vem pelo nome, sem o código do IBGE.

Casando nome mais UF, deu certo em 277.187 de 278.103 linhas: 99,67%. Dá vontade de comemorar e seguir em frente.

Só que os 0,33% restantes são 916 acidentes concentrados em 11 nomes. A maioria é município que existe, mas está escrito de outro jeito ou com nome antigo. Um deles responde sozinho por 376 linhas.

Ou seja: não é ruído espalhado. São lugares específicos que sumiriam do mapa, sempre os mesmos.

Duas regras saíram daí: nunca casar só pelo nome (há homônimos entre estados) e manter uma tabela de apelidos, com o percentual sem correspondência vigiado como métrica de qualidade.

Você já olhou para um "só 0,3%" que escondia um problema?

![Painel mostrando 99,67% de linhas casadas (277.187 de 278.103) e os 916 acidentes sem correspondência concentrados em municípios como Santo Antônio do Leverger, Muquém de São Francisco e Açu](./prf-mismatch-pt.png)
