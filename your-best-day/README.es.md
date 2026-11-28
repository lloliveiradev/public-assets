## 🎁 Sobre el Proyecto

Your Best Day crea páginas personalizadas para fechas especiales: cumpleaños, pedidos de mano, homenajes, invitaciones y el Día de la Madre. Cada página reúne fotos, videos, música y un mensaje, y llega a la persona homenajeada por un enlace o un código QR.

La idea es convertir un mensaje común en una experiencia: la persona apunta la cámara, la página se abre, empieza la música y van apareciendo los recuerdos. Las páginas se arman a partir de plantillas, con secciones que se combinan y paletas de colores propias, y se venden en niveles de personalización.

> Proyecto de producto hecho en sociedad, todavía en desarrollo y funcionando en entorno local. El código está en un repositorio privado.

## 🚀 Visión General de la Arquitectura

- **API (NestJS)**: celebraciones y plantillas, con Firestore para los datos y Firebase Storage para los medios.
- **Sitio (Next.js)**: renderiza cada página en `/p/<slug>`, generada de forma estática y revalidada periódicamente.
- **Contratos (Zod)**: un paquete por contexto define la forma de los datos, y la API y el sitio lo importan, sin redefinir tipos.
- **Herramientas de seed**: líneas de comando que registran plantillas y celebraciones a través de la API.

- ✅ Monorepo con pnpm y Turborepo
- ✅ DDD con contextos delimitados (celebraciones y plantillas)
- ✅ Arquitectura en capas: `presentation → application → domain ← infra`
- ✅ Repositorios con un adaptador para Firestore y otro en memoria, probados por el mismo contrato
- ✅ Errores tratados con `Result`, sin excepciones que crucen las capas
- ✅ Tests con Jest y Vitest, hooks de Git con Prettier, gitleaks y Conventional Commits

## 🛠️ Principales Recursos

### 📄 Páginas
- ✅ Secciones de portada, galería, mensaje, música, línea de tiempo, cualidades y firma
- ✅ Secciones anidadas: el reproductor de música puede ir dentro de la portada, por ejemplo
- ✅ Variantes visuales por sección, con valores por defecto

### 🎨 Plantillas y paletas
- ✅ Catálogo de plantillas, cada una con las combinaciones de secciones que permite
- ✅ Paleta de colores elegida por página: rosa, burdeos, lavanda o salvia

### ✨ Interacciones
- ✅ Cada sección declara qué pasa ante un evento, como pulsar play y desplazarse a la siguiente sección
- ✅ Presentación guiada que recorre la página sola, con pausa

### 🖼️ Medios
- ✅ Subida de fotos y videos mediante URLs firmadas de Firebase Storage
- ✅ Escritura protegida por clave de API; lectura pública

## 🧭 Próximos Pasos

El proyecto sigue evolucionando, en frentes con especificación propia:

- 🔜 Publicación de la API y del sitio
- 🔜 Inicio de sesión con Firebase Auth y roles de acceso
- 🔜 Panel de administración para armar las páginas
- 🔜 Landing page de ventas y checkout
- 🔜 Paletas de colores personalizadas, guardadas como datos
- 🔜 Observabilidad con OpenTelemetry
- 🔜 Optimización de imágenes en workflows de Temporal
