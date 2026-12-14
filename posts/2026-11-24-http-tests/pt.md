---
title: HTTP Tests - AI Skills
date: 2026-11-24
tags: [api, tests, ai, agentes, github, npm, skills, http]
links:
    linkedin: https://www.linkedin.com/posts/leo-oliveira-lldev_apis-codereview-backend-share-7530679363676303362-UFw2/
---

Quando eu fazia code review de rotas de API, tinha uma pergunta que se repetia: "isso que foi implementado é exatamente o que eu pedi na tarefa?"

Ler o código ajuda, mas não responde tudo. Eu queria bater em cada rota, testar cada parâmetro, cada filtro, cada ordenação, antes de aprovar o PR. E de forma rápida.

A solução veio de uma lembrança antiga: anos atrás, em cursos que eu fiz em outras plataformas, os professores testavam a API com arquivos `.http`, direto no editor. Simples, versionável, fácil de ler. Trouxe esse hábito para o meu fluxo de revisão.

O próximo passo foi óbvio: eu estava desenvolvendo com IA, e cada agente precisava aprender como eu queria esses testes. Em vez de explicar toda vez, criei a skill **tests-http**: ela descobre a estrutura do projeto e gera ou atualiza os arquivos `.http` com a cobertura das rotas. Hoje atende NestJS e Django REST Framework.

[GitHub](https://github.com/llodev/skills/tree/main/skills/tests-http)

O que ficou de lição: a melhor ferramenta nasce de uma dor que você sente toda semana. 

Qual tarefa repetitiva do seu dia você ainda faz no braço?

![Exemplo de arquivo .http testando filtros, busca e ordenação em uma rota de listagem](./http-tests-pt.png)
