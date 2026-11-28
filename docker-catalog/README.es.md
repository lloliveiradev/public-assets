## 🐳 Sobre el Proyecto

Docker Catalog es un catálogo de entornos locales con Docker Compose. Cada carpeta levanta un servicio completo, listo para desarrollo: bases de datos, colas, identidad, observabilidad e incluso las APIs de AWS corriendo en tu propia máquina.

Nació de una necesidad del día a día: en lugar de reescribir un `compose.yaml` en cada proyecto, basta con entrar en la carpeta del servicio y ejecutar `docker compose up -d`. Los entornos son desechables, arrancan con valores por defecto sin configuración y se pueden personalizar con un archivo `.env`.

> Herramienta de uso personal, abierta en GitHub. Las credenciales son de desarrollo y el catálogo está pensado para una máquina local, nunca para producción.

## 🚀 Visión General de la Arquitectura

- **Una carpeta, un entorno**: cada stack es un `compose.yaml` con un `.env.example` al lado, y funciona por sí solo.
- **Valores por defecto en el propio Compose**: los valores por defecto de las variables están en el archivo, así que `docker compose up` funciona sin copiar nada.
- **Perfiles para los extras**: las interfaces de administración y los servicios opcionales (pgAdmin, phpMyAdmin, Redis Insight) solo arrancan cuando se piden, con `--profile`.
- **Imágenes fijadas cuando importa**: la versión se fija cuando una tag flotante rompería clientes o cambiaría el comportamiento.
- **Imagen propia solo cuando falta una oficial**: PostGIS para Postgres 19 y AWS Emulator tienen `Dockerfile`, y Compose construye la imagen en el primer arranque.

- ✅ CI en GitHub Actions: valida todos los archivos Compose, revisa el formato y busca secretos con gitleaks
- ✅ Dependabot actualiza las imágenes de los Compose y las Actions cada semana
- ✅ Hooks de Git (lefthook) con Prettier, gitleaks y Conventional Commits
- ✅ Especificación y plan escritos antes de cada stack más compleja

## 🛠️ Principales Recursos

### 🗄️ Bases de datos
- ✅ PostgreSQL 19, con variantes para pgvector y PostGIS y `uuidv7()` nativo
- ✅ MariaDB, MongoDB, SQL Server, Redis y ClickHouse
- ✅ Interfaces de administración opcionales por perfil

### 📨 Mensajería y workflows
- ✅ Kafka en modo KRaft, con registro de schemas
- ✅ RabbitMQ, NATS JetStream y Temporal
- ✅ n8n, con un servidor MCP de Kubernetes opcional

### 📈 Observabilidad
- ✅ Stack completa con Prometheus, Grafana, Loki, Promtail, cAdvisor, node-exporter y Jaeger
- ✅ OpenTelemetry Collector y Jaeger para tracing

### 🔐 Identidad, secretos y calidad
- ✅ Keycloak, Infisical y SonarQube

### ☁️ AWS local
- ✅ AWS Emulator: las APIs de AWS, S3 incluido, sin cuenta y sin costo
- ✅ Script que apunta la AWS CLI y los SDKs al emulador y quita las credenciales reales de la terminal
- ✅ MinIO como almacenamiento compatible con S3

### 🧩 Aplicaciones y herramientas
- ✅ WordPress, Moodle, Mautic, Portainer y ChartMuseum
