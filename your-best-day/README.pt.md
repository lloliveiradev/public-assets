## 🎁 Sobre o Projeto

O Your Best Day cria páginas personalizadas para datas especiais: aniversários, pedidos, homenagens, convites e o Dia das Mães. Cada página reúne fotos, vídeos, música e uma mensagem, e chega à pessoa homenageada por um link ou um QR Code.

A ideia é transformar uma mensagem comum em uma experiência: a pessoa aponta a câmera, a página abre, a música começa e as memórias vão aparecendo. As páginas são montadas a partir de templates, com seções que se combinam e paletas de cores próprias, e são vendidas em níveis de personalização.

> Projeto de produto feito em parceria, ainda em desenvolvimento e rodando em ambiente local. O código está em um repositório privado.

## 🚀 Visão Geral da Arquitetura

- **API (NestJS)**: celebrações e templates, com Firestore para os dados e Firebase Storage para as mídias.
- **Site (Next.js)**: renderiza cada página em `/p/<slug>`, com páginas geradas de forma estática e revalidadas periodicamente.
- **Contratos (Zod)**: um pacote por contexto define o formato dos dados, e a API e o site importam dele, sem redefinir tipos.
- **Ferramentas de seed**: linhas de comando que cadastram templates e celebrações pela API.

- ✅ Monorepo com pnpm e Turborepo
- ✅ DDD com contextos delimitados (celebrações e templates)
- ✅ Arquitetura em camadas: `presentation → application → domain ← infra`
- ✅ Repositórios com adaptador para Firestore e outro em memória, testados pelo mesmo contrato
- ✅ Erros tratados com `Result`, sem exceções atravessando as camadas
- ✅ Testes com Jest e Vitest, hooks de Git com Prettier, gitleaks e Conventional Commits

## 🛠️ Principais Recursos

### 📄 Páginas
- ✅ Seções de capa, galeria, mensagem, música, linha do tempo, qualidades e assinatura
- ✅ Seções que se aninham: o player de música pode ficar dentro da capa, por exemplo
- ✅ Variações visuais por seção, com valores padrão

### 🎨 Templates e paletas
- ✅ Catálogo de templates, cada um com as combinações de seções que permite
- ✅ Paleta de cores escolhida por página: rosa, bordô, lavanda ou sálvia

### ✨ Interações
- ✅ Cada seção declara o que acontece em um evento, como apertar o play e rolar até a próxima seção
- ✅ Apresentação guiada que percorre a página sozinha, com pausa

### 🖼️ Mídias
- ✅ Upload de fotos e vídeos por URLs assinadas do Firebase Storage
- ✅ Escrita protegida por chave de API; leitura pública

## 🧭 Próximos Passos

O projeto continua em evolução, em frentes com especificação própria:

- 🔜 Publicação da API e do site
- 🔜 Login com Firebase Auth e papéis de acesso
- 🔜 Painel administrativo para montar as páginas
- 🔜 Landing page de vendas e checkout
- 🔜 Paletas de cores personalizadas, cadastradas como dados
- 🔜 Observabilidade com OpenTelemetry
- 🔜 Otimização das imagens em workflows do Temporal
