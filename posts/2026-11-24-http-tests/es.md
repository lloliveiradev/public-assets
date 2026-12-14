---
title: HTTP Tests - AI Skills
---

Cuando hacía code review de rutas de API, había una pregunta que se repetía: "¿esto que se implementó es exactamente lo que pedí en la tarea?"

Leer el código ayuda, pero no responde todo. Quería probar cada ruta, cada parámetro, cada filtro y cada ordenación antes de aprobar el PR. Y de forma rápida.

La solución vino de un recuerdo antiguo: hace años, en cursos que hice en otras plataformas, los profesores probaban la API con archivos `.http`, directo en el editor. Simple, versionable, fácil de leer. Traje ese hábito a mi flujo de revisión.

El siguiente paso fue obvio: estaba desarrollando con IA, y cada agente necesitaba aprender cómo quería esas pruebas. En vez de explicarlo cada vez, creé la skill **tests-http**: descubre la estructura del proyecto y genera o actualiza los archivos `.http` con la cobertura de las rutas. Hoy soporta NestJS y Django REST Framework.

[GitHub](https://github.com/llodev/skills/tree/main/skills/tests-http)

Lo que quedó de lección: la mejor herramienta nace de un dolor que sientes cada semana.

¿Qué tarea repetitiva de tu día todavía haces a mano?

![Ejemplo de archivo .http probando filtros, búsqueda y ordenación en una ruta de listado](./http-tests-es.png)
