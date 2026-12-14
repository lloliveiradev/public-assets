---
title: Lei de Benford
date: 2026-12-08
tags: [benford, estatistica, dados, analytics, big-data]
links:
    linkedin: https://www.linkedin.com/posts/leo-oliveira-lldev_bigdata-dados-estataedstica-share-7535810337078407169-0sbb/
---

Pegue um monte de números do mundo real e olhe só o primeiro dígito de cada um. Qual você acha que aparece mais?

Eu chutaria empate: uns 11% para cada um, do 1 ao 9. Errado ❌.

Estudando Big Data na pós, conheci a Lei de Benford: em muitos conjuntos de números que surgem naturalmente, o 1 abre o número em cerca de 30% das vezes, o 2 em 17,6%, e a frequência vai caindo até menos de 5% no 9.

E o que isso tem de útil? Quem inventa número costuma distribuir "certinho" demais. Por isso a lei serve de pista em auditoria e detecção de fraude.

Mas é pista, e não prova. Ela não vale para qualquer coleção (CEP e número de documento, por exemplo, são atribuídos), e fugir da curva só diz onde olhar com mais calma.

Já testaram nos dados de vocês? 👀

![Gráfico da Lei de Benford mostrando a frequência esperada do primeiro dígito de ~30% no 1 até <5% no 9, comparada ao palpite de 11%](./benford-pt.png)
