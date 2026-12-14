---
title: Largura de Banda e Latência
date: 2026-12-10
tags: [bandwidth, latencia, cloud-computing, redes, performance]
links:
    linkedin: https://www.linkedin.com/posts/leo-oliveira-lldev_cloudcomputing-redes-performance-share-7536529751205703681-6XZy/
---

Duas cidades a 200 km, limite de 100 km/h. Um carro leva 2 horas.

Se a estrada ganhar mais uma faixa, quanto tempo leva? As mesmas 2 horas.

Essa analogia apareceu na aula de infraestrutura em nuvem e é a melhor forma que já vi de separar duas coisas que a gente mistura: largura de banda (quantos carros passam juntos) e latência (quanto demora a travessia).

Aumentar o plano de rede ajuda quando há fila de carros. Quando o problema são as muitas idas e voltas de uma requisição, a saída é viajar menos: menos chamadas, dado mais perto, resposta em cache.

Qual foi a vez em que vocês pagaram por mais faixa e o problema era a distância? 🚗

![Comparação ilustrando uma estrada de 1 faixa e 3 faixas entre duas cidades a 200 km: mais banda permite 3 carros juntos, mas a latência continua 2h](./bandwidth-latency-pt.png)
