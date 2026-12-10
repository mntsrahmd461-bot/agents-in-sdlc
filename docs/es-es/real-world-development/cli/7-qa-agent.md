---
title: "Lección 7 - Crear y utilizar un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Un agente personalizado puede concentrar un rol especializado, sus herramientas y sus estándares. En esta lección crearás un agente de control de calidad que revise los requisitos, la cobertura y el comportamiento en el navegador.

## Crear el perfil

Define un agente con responsabilidad clara:

- revisar los requisitos de la incidencia;
- comprobar las pruebas automatizadas;
- utilizar Playwright MCP para observar el comportamiento;
- informar de fallos visibles y omisiones;
- evitar modificar código salvo que se solicite.

Concede solamente las herramientas necesarias para completar esa tarea.

## Ejecutar el agente

Adjunta la incidencia de filtrado y solicita una revisión del trabajo actual:

```plaintext
Review the filtering implementation as a QA agent. Check the issue requirements, tests, lint and type-check results, and browser behavior. Report missing coverage or regressions with reproducible steps.
```

## Actuar sobre el informe

Una comprobación omitida no cuenta como superada. Corrige los defectos reales, añade pruebas solo si cubren una necesidad y repite las comprobaciones. Conserva en el informe los pasos de reproducción y la evidencia de las herramientas.
