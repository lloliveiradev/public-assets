---
title: Idempotência
date: 2026-12-02
tags: [idempotencia, concorrencia, go, sql, backend]
links:
    linkedin: https://www.linkedin.com/posts/leo-oliveira-lldev_backend-concorraeancia-idempotaeancia-share-7533628959176073216-uAbX/
---

Idempotência parece resolvida quando você testa um pedido depois do outro. O problema é quando os dois chegam juntos.

No meu projeto Iris Gate, a primeira versão consultava a chave antes de processar e gravava a resposta depois. Uma auditoria no projeto mostrou a fresta: duas requisições simultâneas passavam as duas pela consulta, e dali podiam nascer dois pagamentos.

O clássico "verifica e depois age".

A correção inverteu a ordem: a chave é reservada antes de qualquer processamento, com uma inserção que só um dos concorrentes consegue fazer (`ON CONFLICT DO NOTHING`). Quem perde recebe um 409 avisando que o pedido está em andamento, ou a resposta já pronta se ele terminou.

A lição para mim: sob concorrência, quem decide é o banco, não o `if`.

Onde vocês já encontraram um "verifica e depois age" escondido?

![Fluxograma comparando duas requisições simultâneas com a mesma chave usando INSERT ON CONFLICT DO NOTHING](./idempotency-pt.png)
