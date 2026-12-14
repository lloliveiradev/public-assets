---
title: Pré-agregação
date: 2026-12-12
tags: [data-warehouse, data-modeling, data-normalization, data-pre-aggregation, clickhouse, data-engineering]
links:
    linkedin: https://www.linkedin.com/posts/leo-oliveira-lldev_datawarehouse-clickhouse-engenhariadedados-share-7537256007656341504-jiu4/
---

Estudando data warehouse na pós, li a lógica clássica: no modelo de fatos e dimensões, aceita-se redundância e valores pré-calculados para não pagar joins caros na hora da análise.

Me identifiquei na hora porque é a mesma lógica das views materializadas que uso no ClickHouse: pré-agregar na escrita para que as consultas leiam apenas uma fração das linhas no dia a dia.

Uma ideia de décadas, com um motor novo muito potente. Muita otimização moderna é fundamento antigo bem aplicado.

Normalizar ou pré-agregar: onde vocês traçam a linha?

![Diagrama ilustrativo comparando esquema estrela (fato e dimensões) com a redução de linhas lidas em tabela pré-agregada de 50.000.000 para 10.000](./pre-agg-pt.png)
