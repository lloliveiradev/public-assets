---
title: Princípio de Substituição de Liskov
date: 2026-11-15
tags: [design, arquitetura, software, orientado-a-objetos, liskov]
links:
    linkedin: https://www.linkedin.com/posts/leo-oliveira-lldev_arquiteturadesoftware-designpatterns-engenhariadesoftware-share-7526776574558556160-xNQk/
---

Na faculdade de Relações Internacionais eu passei anos estudando tratados: quem assina um acordo assume obrigações, e quem entra no lugar de alguém precisa honrar o que foi combinado.

Foi exatamente isso que me veio à cabeça estudando o princípio de substituição de Liskov: se uma classe ocupa o lugar de outra, ela precisa cumprir o mesmo contrato, sem surpresas.

O exemplo clássico é o quadrado que herda de retângulo. Parece óbvio no mundo real, mas no código você pede uma largura e recebe outra, porque o quadrado "corrige" sozinho. O contrato foi quebrado.

A lição que fica: o modelo do mundo real nem sempre é o melhor modelo de software.

Já viu uma herança "óbvia" que deu problema?

![Diagrama UML com AreaCalculator usando a interface Shape, implementada por Rectangle e Square](./liskov-pt.png)