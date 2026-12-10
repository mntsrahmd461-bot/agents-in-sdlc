---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y utilízalo para explorar la funcionalidad de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El servidor MCP de Playwright permite que Copilot CLI controle un navegador y observe la funcionalidad real. En esta lección configurarás o inspeccionarás el servidor y lo utilizarás para validar el filtrado.

## Configurar Playwright MCP

Revisa la configuración MCP del proyecto y confirma que Playwright está disponible. Si es necesario, utiliza el proceso de configuración del taller para añadir el servidor. No instales ni ejecutes versiones distintas a las que define el proyecto.

## Probar la funcionalidad

1. Inicia la aplicación en el entorno de trabajo actual.
2. Pide a Copilot que abra el sitio con Playwright MCP.
3. Comprueba que el filtrado por categoría y editor funciona.
4. Prueba combinaciones no válidas, sin coincidencias y con varias categorías.
5. Captura los fallos con pasos reproducibles.

Usa una indicación como:

```plaintext
Use Playwright MCP to open the app and test the filtering feature. Exercise category and publisher filters, multiple selections, and the no-results state. Report concrete observations and do not modify the app unless I ask.
```

## Revisar los resultados

Distingue los problemas de la aplicación de las limitaciones temporales del navegador o del servidor. Repite las comprobaciones afectadas después de corregir el código y confirma que el servidor probado pertenece a esta rama.
