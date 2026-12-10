---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es esencial al trabajar con IA generativa. Cuando una tarea debe realizarse de una forma concreta o Copilot necesita información de fondo, ese contexto debe estar disponible. Los [archivos de instrucciones][instruction-files] permiten indicar no solo qué quieres que haga Copilot, sino cómo debe hacerlo.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación;
- añadirás un nuevo estándar aplicable a todo el repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de las modalidades de VS Code y CLI, no ejecutarás aquí una comparación antes/después. El agente en la nube trabaja de forma asincrónica en incidencias de GitHub. Verás el efecto de tus instrucciones cuando revises las solicitudes de incorporación de cambios que produzca.
