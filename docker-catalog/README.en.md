## 🐳 About the Project

Docker Catalog is a catalog of local environments built with Docker Compose. Each folder starts a complete service, ready for development: databases, queues, identity, observability and even the AWS APIs running on your own machine.

It came from an everyday need: instead of rewriting a `compose.yaml` for every project, you go into the service's folder and run `docker compose up -d`. The environments are disposable, start with sensible defaults and no setup, and can be customized with an `.env` file.

> A personal tool, open on GitHub. The credentials are development ones and the catalog is meant for a local machine, never for production.

## 🚀 Architecture Overview

- **One folder, one environment**: each stack is a `compose.yaml` with an `.env.example` next to it, and runs on its own.
- **Defaults in the Compose file**: variable defaults live in the file, so `docker compose up` works without copying anything.
- **Profiles for extras**: admin UIs and optional services (pgAdmin, phpMyAdmin, Redis Insight) start only when asked for, with `--profile`.
- **Pinned images where it matters**: a version is pinned when a floating tag would break clients or change behavior.
- **A custom image only when no official one exists**: PostGIS for Postgres 19 and AWS Emulator carry a `Dockerfile`, and Compose builds the image on the first start.

- ✅ CI on GitHub Actions: validates every Compose file, checks formatting and scans for secrets with gitleaks
- ✅ Dependabot updates the Compose images and the Actions every week
- ✅ Git hooks (lefthook) with Prettier, gitleaks and Conventional Commits
- ✅ A spec and a plan written before each of the more complex stacks

## 🛠️ Key Features

### 🗄️ Databases
- ✅ PostgreSQL 19, with pgvector and PostGIS variants and built-in `uuidv7()`
- ✅ MariaDB, MongoDB, SQL Server, Redis and ClickHouse
- ✅ Optional admin UIs behind profiles

### 📨 Messaging and workflows
- ✅ Kafka in KRaft mode, with a schema registry
- ✅ RabbitMQ, NATS JetStream and Temporal
- ✅ n8n, with an optional Kubernetes MCP server

### 📈 Observability
- ✅ A full stack with Prometheus, Grafana, Loki, Promtail, cAdvisor, node-exporter and Jaeger
- ✅ OpenTelemetry Collector and Jaeger for tracing

### 🔐 Identity, secrets and quality
- ✅ Keycloak, Infisical and SonarQube

### ☁️ Local AWS
- ✅ AWS Emulator: the AWS APIs, S3 included, with no account and no charges
- ✅ A script that points the AWS CLI and SDKs at the emulator and removes real credentials from the shell
- ✅ MinIO as S3-compatible storage

### 🧩 Applications and tools
- ✅ WordPress, Moodle, Mautic, Portainer and ChartMuseum
