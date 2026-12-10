---
title: "Lección 2 - Añadir valoraciones por estrellas: una mejora rápida"
description: "Utiliza Copilot CLI para realizar un pequeño cambio en las tarjetas de los juegos, revisarlo en un navegador reenviado y combinarlo como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, puedes realizar tu primer cambio en el proyecto. Lo mantendrás pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página de inicio todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación específica de Copilot en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño en el proyecto;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para confirmar el cambio en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas, que ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de la página de inicio solo muestran el título, la categoría, el editor y la descripción. Como ejercicio inicial, pedirás al agente que muestre la valoración existente en cada tarjeta: un cambio pequeño y autocontenido, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI utiliza el repositorio y la rama de Git que tengas activos en la terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas te permiten volver a la misma discusión más tarde, mientras que los archivos y la rama permanecen como estado Git normal en el disco.

Dentro de una conversación verás tres elementos: tus indicaciones y las respuestas del agente, la actividad de las herramientas del agente mientras explora y edita archivos, y los cambios que puedes inspeccionar con `/diff`.

## Iniciar una conversación y solicitar el cambio

1. Vuelve al Codespace.
2. Si la terminal no está abierta, usa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot con:

   ```bash
   copilot --yolo
   ```

Pide al agente que muestre la valoración existente en las tarjetas del listado. Solicita pruebas y la ejecución de las comprobaciones relevantes.

```plaintext
Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
```

## Revisar el resultado

Usa `/diff` para revisar las modificaciones antes de abrir una solicitud de incorporación de cambios. Comprueba que `starRating` se muestra solo cuando tiene un valor y que se informa cuando es `null`. Ejecuta las pruebas y revisa los fallos antes de continuar.

## Resumen y próximos pasos

Has iniciado tu primera conversación con Copilot CLI, solicitado un cambio pequeño, revisado las diferencias y comprobado la funcionalidad en un navegador reenviado. A continuación puedes abrir y fusionar tu primera solicitud de incorporación de cambios.
