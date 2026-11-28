## 🐳 Sobre o Projeto

O Docker Catalog é um catálogo de ambientes locais com Docker Compose. Cada pasta sobe um serviço completo, pronto para desenvolvimento: bancos de dados, filas, identidade, observabilidade e até as APIs da AWS rodando na própria máquina.

Nasceu da necessidade do dia a dia: em vez de reescrever um `compose.yaml` a cada projeto, basta entrar na pasta do serviço e rodar `docker compose up -d`. Os ambientes são descartáveis, sobem com valores padrão sem configuração e podem ser personalizados com um arquivo `.env`.

> Projeto de uso pessoal, aberto no GitHub. As credenciais são de desenvolvimento e o catálogo foi feito para rodar em máquina local, nunca em produção.

## 🚀 Visão Geral da Arquitetura

- **Uma pasta, um ambiente**: cada stack é um `compose.yaml` com um `.env.example` ao lado, e roda sozinha.
- **Padrões no próprio Compose**: os valores padrão das variáveis ficam no arquivo, então `docker compose up` funciona sem copiar nada.
- **Perfis para extras**: interfaces de administração e serviços opcionais (pgAdmin, phpMyAdmin, Redis Insight) só sobem quando pedidos, com `--profile`.
- **Imagens fixadas quando importa**: a versão é travada quando uma tag flutuante quebraria clientes ou mudaria comportamento.
- **Imagem própria só quando falta uma oficial**: o PostGIS para Postgres 19 e o AWS Emulator têm `Dockerfile`, e o Compose constrói a imagem na primeira subida.

- ✅ CI no GitHub Actions: valida todos os arquivos Compose, confere a formatação e procura segredos com o gitleaks
- ✅ Dependabot atualiza as imagens dos Compose e as Actions toda semana
- ✅ Hooks de Git (lefthook) com Prettier, gitleaks e Conventional Commits
- ✅ Especificação e plano escritos antes de cada stack mais complexa

## 🛠️ Principais Recursos

### 🗄️ Bancos de dados
- ✅ PostgreSQL 19, com variantes para pgvector e PostGIS e `uuidv7()` nativo
- ✅ MariaDB, MongoDB, SQL Server, Redis e ClickHouse
- ✅ Interfaces de administração opcionais por perfil

### 📨 Mensageria e workflows
- ✅ Kafka em modo KRaft, com registro de schemas
- ✅ RabbitMQ, NATS JetStream e Temporal
- ✅ n8n, com um servidor MCP de Kubernetes opcional

### 📈 Observabilidade
- ✅ Stack completa com Prometheus, Grafana, Loki, Promtail, cAdvisor, node-exporter e Jaeger
- ✅ OpenTelemetry Collector e Jaeger para tracing

### 🔐 Identidade, segredos e qualidade
- ✅ Keycloak, Infisical e SonarQube

### ☁️ AWS local
- ✅ AWS Emulator: as APIs da AWS, S3 incluído, sem conta e sem custo
- ✅ Script que aponta a AWS CLI e os SDKs para o emulador e tira as credenciais reais do terminal
- ✅ MinIO como armazenamento compatível com S3

### 🧩 Aplicações e ferramentas
- ✅ WordPress, Moodle, Mautic, Portainer e ChartMuseum
